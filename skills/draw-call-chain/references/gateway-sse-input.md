# 1. Gateway 收到 POST /api/threads/{thread_id}/runs/stream

部署背景

- Worker 和 SSE 请求侧在同一个 Gateway 事件循环线程。Agent 组装在线程池执行，线程池在 Gateway 进程内。
- Redis Stream 按 run_id 交接 SSE 事件。PostgreSQL 的这条链路涉及 `runs`、`run_events`、`threads_meta`、`checkpoints`。

```text
@router.post("/{thread_id}/runs/stream")
async def stream_run(thread_id, body, request, idempotency_key):

    1. 取 RedisStreamBridge 和 RunManager，按当前用户和 thread 限定幂等键范围

    2. record = await start_run(...) → start_run_reporting_reuse(...)
       2.1 读取 config.yaml 和 app.state，组装 RunContext
       2.2 取组装 LangGraph 图的函数 assemble_lead_agent
       2.3 普通消息规范化为 graph_input，恢复中断时用 Command(resume=...)
       2.4 组装运行配置
       2.5 async with goal_thread_lock(thread_id): 串行化同一 thread 的准入
           2.5.1 run_events 尚无该 thread 的消息且存在旧 checkpoint 时，读取 checkpoints 并补录到 run_events
           2.5.2–3 生成候选 admission_run_id，尝试在 Redis 登记生产者租约
           2.5.4 record = await admit_run(...)
                 新 run 当场写入 PostgreSQL runs，状态是 pending
                 幂等命中复用原 run_id，直接返回旧 record
           2.5.5 worker = run_after_metadata(record) 创建协程
           2.5.6 record.task = asyncio.create_task(worker) 调度新 run 的 worker，移交生产者租约
                 3.A 和 3.B 在同一事件循环内交错执行
       2.6 退出准入锁，返回 record

    3.A return StreamingResponse(sse_consumer(...), ...)
        Starlette 发送响应头并驱动 sse_consumer
        async for entry in bridge.subscribe(run_id, last_event_id=...):
            读取已保留的事件或等待新事件
            if entry is END_SENTINEL:
                yield format_sse("end", None)
                return
            yield format_sse(entry.event, entry.data, event_id=entry.id or None)
        ASGI 逐帧发送，生成器结束后关闭响应

    3.B Gateway 的事件循环调度到 worker
        3.1 metadata_task = asyncio.create_task(_ensure_thread_metadata(...))
            读取 PostgreSQL threads_meta，需要时补齐
        3.2 abort_task = asyncio.create_task(record.abort_event.wait())
        3.3 等元数据或取消信号，以先完成为准，超时 5 秒
        3.4 await run_agent(...)
            1. 启用事件存储时创建 RunJournal
            2. 等同一会话里的旧 run 收尾，启动检查通过后把 runs 从 pending 更新成 running
            3. await bridge.publish(run_id, "metadata", ...) 写入 Redis Stream
            4. 调用 run_assembly 在线程池构图，把图交回 Worker，绑定 journal 回调
            5. await _stream_once(graph_input, config) 执行图
               async with _checkpoint_thread_lock(thread_id):
                   stream = agent.astream(...)
                   try:
                       async for item in _graph_stream_events(stream, ...):
                           if record.abort_event.is_set(): break
                           await bridge.publish(run_id, event_name, payload)
                   finally:
                       await close_agent_stream(stream)
               图运行期间写 PostgreSQL checkpoints
               模型和工具回调产生的日志由 journal 缓冲，可在运行期间分批写入 run_events
            6. await detect_pending_pause() 检查是否停下来等用户
               while 图没在等用户、run 没被取消且模型没出错:
                   取 Goal 的下一轮输入，没有就 break
                   await _stream_once(continuation_input, ...) 同一个 run_id 继续执行
                   await detect_pending_pause()
               工具审批挂起时，本次 run 记为 waiting_for_input
               用户提交审批后，新请求用 Command(resume=...) 从 checkpoint 恢复
            7. finalizer = asyncio.create_task(finalize(), ...)
               刷新 journal，向 run_events 写入交付记录，提交 runs 的运行结果
               确认状态已保存且仍持有 run → await bridge.publish_end(run_id)
               释放生产者租约和资源
            8. await _drain_run_finalization(finalizer, ...) 等收尾完成
```
