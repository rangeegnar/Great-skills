# Gateway SSE

以 RedisStreamBridge 为例，按主流程提炼调用链。入口作背景，不占编号。2.5.6 调度新 worker，3.A 与 3.B 在同一事件循环交错执行；幂等复用时本次请求只走 3.A。

## 1. 调用树

```python
POST /api/threads/{thread_id}/runs/stream → stream_run()    Gateway 收到流式运行请求

    1.  get_stream_bridge() → get_run_manager()    取得 Redis 流通道和运行管理器，按用户与 thread 限定幂等键
    2.  start_run() → start_run_reporting_reuse()    创建或复用 run，返回 record
        2.1 RunContext    读取 config.yaml 和 app.state，组装运行上下文
        2.2 assemble_lead_agent    取得 LangGraph 图组装函数
        2.3 graph_input    规范化普通输入，恢复中断时改用 Command(resume=...)
        2.4 config    合并 body、app.state、thread_id 等运行配置
        2.5 goal_thread_lock(thread_id)    串行处理同一 thread 的准入请求
            2.5.1 补录历史消息    run_events 为空但 checkpoint 有消息时补录
            2.5.2 admission_run_id    生成本次准入的候选 ID
            2.5.3 start_producer_lease()    尝试登记 Redis 生产者租约
            2.5.4 admit_run()    创建或复用 record，幂等命中只走 3.A，不再启动 worker
            2.5.5 run_after_metadata(record)    只为新 run 创建 worker 协程
            2.5.6 asyncio.create_task(worker)    把 worker 交给 Gateway 事件循环，3.A 与 3.B 通过同一个 Redis Stream 交接
        2.6 return record    start_run 将新建或复用的记录交回 stream_run
    3.A StreamingResponse → sse_consumer() → bridge.subscribe(run_id)    响应侧订阅 run_id 对应的流，把普通事件用 format_sse() 编码后发给客户端，收到 END_SENTINEL 后发送 SSE end 并结束响应
    3.B run_after_metadata(record)    事件循环执行 2.5.6 调度的 worker，仅新建 run 时有这一侧
        3.1 _ensure_thread_metadata()    异步获取线程元数据
        3.2 record.abort_event.wait()    监听取消信号
        3.3 asyncio.wait(...)    以先完成者为准，最多等待 5 秒
        3.4 run_agent()    执行图并管理本次 run 的收尾
            1. RunJournal(...)    维护本次运行日志
            2. pending → running    等待同一会话中正在收尾的旧 run 完成，再切换状态
            3. bridge.publish(run_id, "metadata", ...)    把 run_id 和 thread_id 写入 3.A 订阅的流
            4. 组装 agent    在线程池中组装 agent，绑定 journal 回调
            5. _stream_once() → agent.astream()    执行一轮图，通过 bridge.publish() 逐条发送事件，最后关闭图流
            6. detect_pending_pause()    可继续时在同一个 run 内循环；等待审批则结束本次 run，后续由新请求恢复
            7. asyncio.create_task(finalize())    journal.flush() 刷新日志，持久化状态后由 publish_end() 通知 3.A 结束，然后释放租约
            8. _drain_run_finalization()    等待已调度的收尾任务完成
```

## 2. 主流程

```python
Gateway 收到 POST /api/threads/{thread_id}/runs/stream

@router.post("/{thread_id}/runs/stream")
async def stream_run(thread_id, body: RunCreateRequest, request, idempotency_key):

    1. 取流式输出 bridge(RedisStreamBridge) 和运行管理器 run_mgr(RunManager)
       按当前用户和 thread 限定幂等键范围

    2. record = await start_run(...) → start_run_reporting_reuse(...)
       2.1 读取 config.yaml 和 app.state，组装运行时上下文 run_ctx(RunContext)
       2.2 agent_factory = assemble_lead_agent 取 LangGraph 图组装函数
       2.3 graph_input = 规范化后的普通输入，恢复中断时用 Command(resume=...)
       2.4 用 body、app.state、thread_id 等组装 config
       2.5 async with goal_thread_lock(thread_id): 串行化同一 thread 的准入
           2.5.1 run_events 还没有消息且 checkpoint 有消息时，补录旧消息
           2.5.2 为当前请求生成候选 admission_run_id
           2.5.3 await bridge.start_producer_lease(admission_run_id) 尝试登记 Redis 生产者租约
           2.5.4 record = await admit_run(...) 创建或复用 run record
                 if 幂等命中: return 旧 record，走 3.A 订阅已有流，不再调度新 worker
           2.5.5 worker = run_after_metadata(record) 创建 worker 协程
           2.5.6 record.task = asyncio.create_task(worker) 把协程交给 Gateway 的事件循环
                 3.A 和 3.B 在同一事件循环内交错推进，通过 run_id 对应的 Redis Stream 交接
       2.6 return record

    3.A return StreamingResponse(sse_consumer(...), ...)
        StreamingResponse.__call__ 驱动响应体迭代
            async for chunk in sse_consumer(...):
                await send({"type": "http.response.body", "body": chunk.encode(), "more_body": True})

        sse_consumer(...):
            async for entry in bridge.subscribe(run_id, ...):
                if entry is END_SENTINEL:
                    yield format_sse("end", None) 发出 SSE end
                    return 结束迭代，由 StreamingResponse 发出最后一帧并结束响应
                yield format_sse(entry.event, entry.data, event_id=entry.id or None)

    3.B Gateway 的事件循环运转到 2.5.6 调度的 worker
        3.1 metadata_task = asyncio.create_task(_ensure_thread_metadata(...)) 获取线程元数据
        3.2 abort_task = asyncio.create_task(record.abort_event.wait()) 监听用户取消
        3.3 等 metadata_task 或 abort_task，以先完成的为准，最多等 5 秒
        3.4 await run_agent(...)
            1. journal = RunJournal(...) 维护运行日志
            2. 等同一会话中正在收尾的旧 run 完成，再把新 run 从 pending 转到 running
            3. await bridge.publish(run_id, "metadata", {"run_id": run_id, "thread_id": thread_id})
               把元信息写进该 run 的 Redis Stream
            4. 在线程池组装 agent，运行配置里带上 journal 回调
               模型和工具回调向 journal 提交事件，由 journal 分批写入 run_events

            5. await _stream_once(graph_input, config) 执行一轮图
               async with _checkpoint_thread_lock(thread_id):
                   stream = agent.astream(...) 创建异步流
                   try:
                       async for chunk in _graph_stream_events(stream, ...):
                           if record.abort_event.is_set(): break
                           await bridge.publish(run_id, event_name, payload) 写进 3.A 订阅的流
                   finally:
                       await close_agent_stream(stream) 关闭图的异步流

            6. await detect_pending_pause() 检查图是否停下来等用户，例如工具调用要等审批
               while 图没在等用户、run 没被取消、模型也没出错:
                   取 Goal 的下一轮输入 continuation_input，没有下一轮就 break
                   await _stream_once(continuation_input, ...) 用同一个 run_id 再执行一轮图
                   await detect_pending_pause()

               if 图停在工具审批等需要用户操作的地方:
                   本次 run 记为 waiting_for_input，进入第 7 步收尾并结束 SSE
                   用户提交审批结果后，新请求带 Command(resume=...) 从 checkpoint 接着执行

            7. finalizer = asyncio.create_task(finalize(), ...) 调度收尾
                   await journal.flush() 把剩余日志写入 run_events
                   写入交付记录并持久化 run 状态
                   await bridge.publish_end(run_id) 写入内部 END，让 3.A 结束 SSE
                   释放生产者租约，清理相关资源
            8. await _drain_run_finalization(finalizer, ...) 等收尾完成
               # 内部使用 asyncio.shield，让 worker 收到取消后仍能等已经开始的收尾完成
```
