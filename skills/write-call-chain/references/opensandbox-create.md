# OpenSandbox 创建沙箱

以下示例按 OpenSandbox 提交 `6e6af7f01` 追读。假设使用 Linux Docker、bridge 网络、execd 作为 PID 1，未启用 egress forward。容器内启动过程按同版本的 execd 源码展开。

## 1. 调用链

```text
1. POST /v1/sandboxes                                                            用户请求创建沙箱
    1.1 HTTP 中间件 → CreateSandboxRequest                                       处理请求并解析、校验请求体
    1.2 lifecycle.create_sandbox()                                               进入沙箱生命周期路由
        1.2.1 校验请求，解析镜像                                                 确认创建参数和镜像来源
        1.2.2 DockerSandboxService.create_sandbox()                              交给 Docker 后端创建沙箱
            1.  校验 Docker 参数                                                 换算资源限制，等网络检查完成
            2.  _prepare_creation_context()                                      生成沙箱 ID、创建时间和过期时间
            3.  future = loop.create_future()                                    让请求协程接收工作线程的结果或异常
            4.  Thread(target=_run).start()                                      启动 Docker 工作线程，与请求协程并发执行
                4.1 _validate_volumes()                                          检查挂载目录和 Docker 卷
                4.2 _provision_sandbox()                                         准备运行环境，创建并启动主容器
                    4.2.1 _build_labels_and_env()                                生成容器标签和环境变量
                    4.2.2 _resolve_image_auth() → _ensure_image_available()      解析镜像认证信息，确保镜像可用
                    4.2.3 allocate_port_bindings()                               预留宿主机端口
                    4.2.4 _create_and_start_container()                          创建并启动容器，端口冲突时可换端口重试
                        1.  api.create_container()                               创建主容器，此时尚未启动
                        2.  _prepare_sandbox_runtime()                           在主容器启动前注入运行时
                            2.1 _copy_execd_to_container()                       准备并复制 execd 归档
                                2.1.1 _fetch_execd_archive()                     按目标平台获取 execd 的 tar 包
                                    1.  查平台缓存                               未命中时加锁再查，命中则直接返回
                                    2.  containers.create()                      仍未命中时创建临时容器
                                    3.  start() → reload()                       启动临时容器并刷新状态
                                    4.  get_archive() → finally 尝试 remove()    提取归档，离开时尝试删除临时容器
                                    5.  缓存并返回 execd 的 tar 包               将归档交还复制步骤
                                2.1.2 put_archive()                              把归档写入主容器
                            2.2 _install_bootstrap_script()                      安装启动脚本，复制其余运行时文件
                        3.  container.start()                                    启动主容器，不等待 execd 标记就绪
                            3.1 bootstrap.sh → execd --init                      在主容器内启动 execd
                                3.1.1 server.Serve(listener)                     在 44772 端口提供 HTTP 服务
                                3.1.2 startup() → sleep infinity → MarkReady()   启动业务进程并标记就绪
                    4.2.5 finally release_port_bindings()                        无论成功或失败，都释放端口预留记录
                    4.2.6 _schedule_expiration()                                 若有过期时间，安排 Timer 到期执行 _expire_sandbox()
                    4.2.7 return CreateSandboxResponse                           把沙箱创建结果返回工作线程
                4.3 loop.call_soon_threadsafe(...)                               将结果或异常回调提交给事件循环
            5.  await future                                                     请求协程等待事件循环写入结果或异常后恢复

    1.3 FastAPI 返回响应                                                         根据路由结果生成 HTTP 响应
        1.3.1 成功 → HTTP 202                                                    将创建结果序列化为 JSON
        1.3.2 失败 → 按异常返回对应状态码                                        例如临时容器启动失败返回 HTTP 503
```

## 2. 主流程

```text
POST /v1/sandboxes
{
    "image": {"uri": "ubuntu:24.04"},
    "entrypoint": ["sleep", "infinity"],
    "timeout": 3600,
    "resourceLimits": {"cpu": "1", "memory": "512Mi"}
}

1. 请求进入 FastAPI
   1.1 HttpMetricsMiddleware 开始计时
       启用 ConcurrencyLimitMiddleware 时，名额已满直接返回 503，否则占用一个名额
   1.2 RequestIdMiddleware 取出或生成 request_id，经过 tracing 和 CORS
       启用 API Key 认证时，AuthMiddleware 检查密钥，缺失或无效时返回 401
   1.3 FastAPI 匹配到 /v1 前缀下的 @router.post("/sandboxes")
       请求体解析为 CreateSandboxRequest，校验失败返回 400

2. 进入 lifecycle.create_sandbox()

   @router.post("/sandboxes", status_code=202)
   async def create_sandbox(request: CreateSandboxRequest, x_request_id):

       2.1 校验 extensions 和续期策略，规范化网络策略
       2.2 request = await resolve_sandbox_image_from_request(request)
           本次直接传了 image，没有 snapshotId，原样返回
       2.3 return await sandbox_service.create_sandbox(request)
           # lifecycle 模块加载时 create_sandbox_service() 按 runtime.type="docker" 选中 DockerSandboxService

           1. 检查 Docker 能否处理请求的生命周期策略和 poolRef，再次解析镜像时仍返回原请求
              校验 entrypoint、metadata、平台、超时和网络策略等
              resource_limits = self._prepare_resource_limits(request) → _resolve_resource_limits(...)
                  mem_limit = 536870912
                  nano_cpus = 1000000000

           2. 校验挂载卷定义
              await asyncio.to_thread(self._validate_network_exists) 在线程池检查网络，等它完成
                  内置 bridge 直接通过
              sandbox_env, egress_env = split_egress_env(request.env)

           3. sandbox_id, created_at, expires_at = self._prepare_creation_context(request)
              3.1 sandbox_id = self.generate_sandbox_id() 生成 UUID
              3.2 created_at = datetime.now(timezone.utc)
              3.3 expires_at = created_at + 3600 秒

           4. loop = asyncio.get_running_loop()
              future = loop.create_future() 让请求协程接收工作线程的结果

           5. Thread(target=_run, daemon=True).start() 启动 Docker 工作线程
              从这里开始 5.A 和 5.B 并发推进，通过 future 交接

              5.A FastAPI 事件循环中的请求协程
                  return await future 等事件循环把结果或异常写进 future

              5.B Docker 工作线程执行 _run()
                  auto_created_volumes = []
                  try:
                      5.1 pvc_inspect_cache, auto_created_volumes = self._validate_volumes(request)
                          本次没传挂载卷，返回 {}, []

                      5.2 result = self._provision_sandbox(sandbox_id, request, ...)
                          1. labels, environment = self._build_labels_and_env(...)
                             把 sandbox_id 和过期时间写入 labels，合并环境变量
                             environment.append("EXECD_INIT=1")
                             environment.append(f"OPENSANDBOX_ID={sandbox_id}")
                             调用方再把 created_at 写入 labels

                          2. image_uri, auth_config = self._resolve_image_auth(request, sandbox_id)
                             self._ensure_image_available("ubuntu:24.04", ...)
                                 if 本地不存在镜像或镜像平台不匹配: self._pull_image(...)
                                 else: 复用本地镜像

                          3. 本次没传 networkPolicy，也没启用 forward，跳过 egress sidecar
                             try:
                                 准备挂载映射，把资源限制和 bridge 网络写进 host_config_kwargs
                                 port_bindings = allocate_port_bindings(["44772", "8080"], ...)
                                     为两个容器端口分别挑宿主机端口，用 socket.bind() 探测
                                     加锁登记到 _RESERVED_HOST_PORTS，避免本进程重复分配
                                 把映射写进 host_config_kwargs 和 labels

                                 for attempt in range(MAX_PORT_PUBLISH_ATTEMPTS): 最多尝试 3 次
                                     try:
                                         created_container = self._create_and_start_container(...)
                                             1. host_config = docker_client.api.create_host_config(...)
                                                try:
                                                    response = docker_client.api.create_container(
                                                        image="ubuntu:24.04",
                                                        entrypoint=["/opt/opensandbox/bootstrap.sh"],
                                                        command=["sleep", "infinity"],
                                                        host_config=host_config, ...
                                                    ) 创建主容器，暂不启动
                                                    container = docker_client.containers.get(response["Id"])
                                                    runtime_platform = self._resolve_platform_for_container(...)

                                                    1.1 self._prepare_sandbox_runtime(container, sandbox_id, runtime_platform)
                                                        self._copy_execd_to_container(container, ...)
                                                            archive = self._fetch_execd_archive(platform)
                                                                cache_key = self._normalize_platform_key(platform)
                                                                if 平台缓存命中: return 缓存的 execd 包
                                                                with self._execd_archive_lock:
                                                                    if 等锁期间其他线程已填好缓存: return 缓存的 execd 包
                                                                    try:
                                                                        确保本地有匹配平台的 execd 镜像
                                                                        temp = docker_client.containers.create(image=self.execd_image, ...)
                                                                        temp.start() 启动提取文件用的临时容器
                                                                        temp.reload() 刷新临时容器状态
                                                                    except DockerException:
                                                                        raise HTTPException(503, ...) 还没进入下面的清理范围

                                                                    try:
                                                                        stream, _ = temp.get_archive("/execd")
                                                                        data = b"".join(stream)
                                                                        从同一临时容器读取并缓存 bootstrap.sh 和可用的辅助程序
                                                                    except DockerException:
                                                                        raise HTTPException(500, ...)
                                                                    finally:
                                                                        尝试 temp.remove(force=True) 删除临时容器

                                                                    self._execd_archive_cache[cache_key] = data
                                                                    return data

                                                            self._ensure_directory(container, "/opt/opensandbox", ...)
                                                            container.put_archive(path="/opt/opensandbox", data=archive)
                                                            将 execd 解压到尚未启动的主容器
                                                        self._install_bootstrap_script(...) 复制缓存的 bootstrap.sh
                                                        再复制可用的 bwrap、session gate 和 launcher

                                                    1.2 container.start() 启动主容器，两边从这里独立推进

                                                        1.2.A 主容器执行 /opt/opensandbox/bootstrap.sh sleep infinity
                                                              exec "$EXECD" --init -- "$@" 由 execd 接替脚本成为 PID 1
                                                              main() → run(...) → runtime.PrepareInitMode(...)
                                                                  启动子进程回收和信号转发，返回 startInitEntrypoint
                                                              runHTTPServer(...) 先监听 :44772
                                                                  serveHTTPUntilShutdown(...) 调度 HTTP 服务
                                                                      1.A goroutine 执行 server.Serve(listener)
                                                                      1.B startup() → startLifecycle(...)
                                                                         startInitEntrypoint(flag.Args()) → launchUserEntrypoint(...)
                                                                             launchEntrypoint(...) 启动 sleep infinity
                                                                             另起 goroutine 等用户进程退出
                                                                         initManager.MarkReady()

                                                        1.2.B Docker 工作线程等 container.start() 返回
                                                              return container 这里不等 execd 的 MarkReady()

                                                except Exception:
                                                    尝试删除已创建的主容器
                                                    if 已是 HTTPException: raise
                                                    将其他异常转成对应的 HTTP 错误并抛出
                                         break 创建成功，结束重试
                                     except Exception:
                                         if 端口冲突且还有重试次数:
                                             释放旧预留，重新分配端口，更新端口映射和 labels
                                             continue
                                         raise
                             except Exception:
                                 清理已准备的 sidecar、挂载和托管卷，继续抛出异常
                             finally:
                                 release_port_bindings(...) 清除 Server 内存中的端口预留
                                 # 启动成功后由 Docker 持有端口映射

                          4. status_info = SandboxStatus(state="Running", reason="CONTAINER_RUNNING", ...)
                             if expires_at is not None:
                                 self._schedule_expiration(sandbox_id, expires_at)
                                     将定时器和过期时间登记到当前 sandbox_id
                                     timer.start() 独立线程等到过期，请求不等它
                                         _expire_sandbox(...) 重新核对过期时间
                                         if 已续期: 按新的过期时间重新定时，return
                                         尝试停止并删除主容器，成功后清理过期记录和关联资源

                          5. return CreateSandboxResponse(id=sandbox_id, status=status_info, expiresAt=expires_at, ...)

                      5.3 loop.call_soon_threadsafe(future.set_result, result) 把成功回调交给事件循环
                  except BaseException as exc:
                      尝试清理创建过程中产生的托管卷
                      loop.call_soon_threadsafe(future.set_exception, exc) 把异常回调交给事件循环

           6. 事件循环执行回调，5.A 的 await future 恢复
              if 拿到结果: return CreateSandboxResponse
              if 收到 ValueError: 转成 HTTP 400
              其余异常继续向上抛

3. FastAPI 处理路由返回的结果
   3.1 if 创建成功: 将 CreateSandboxResponse 序列化为 JSON，返回 HTTP 202
       if 收到 HTTPException: sandbox_http_exception_handler() 保留状态码，统一返回 code 和 message
   3.2 中间件写回 X-Request-ID，按需补上 Date，发送响应后释放占用的并发名额、记录耗时
```
