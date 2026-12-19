# OpenSandbox 创建沙箱

假设使用 Linux Docker、bridge 网络、execd 作为 PID 1，未启用 egress forward。容器内启动过程按同版本的 execd 源码展开。

## 1. 调用链

```python
1. POST /v1/sandboxes    用户请求创建沙箱，本例使用 Docker bridge 网络
    1.1 HTTP Middleware → CreateSandboxRequest    处理请求，解析并校验请求体
    1.2 lifecycle.create_sandbox()    进入沙箱生命周期路由
        1.2.1 resolve_sandbox_image_from_request()    校验业务参数，解析沙箱镜像来源
        1.2.2 DockerSandboxService.create_sandbox()    进入 Docker 后端的沙箱创建逻辑
            1. 参数校验    检查镜像、启动命令、超时、资源限制和网络配置
            2. _prepare_creation_context()    生成 sandbox_id、创建时间和过期时间
            3. future = loop.create_future()    用于接收工作线程返回的结果或异常
            4. Thread(target=_run).start()    启动独立工作线程，两侧通过 future 交接
                4.A await future    请求协程挂起，FastAPI 事件循环继续处理其他请求
                # except ValueError as e:    将工作线程回传的参数错误转换为 HTTP 400
                4.B _run()    Docker 工作线程执行同步的容器创建操作
                    4.B.1 _validate_volumes()    检查挂载目录和 Docker Volume，必要时创建托管卷
                    4.B.2 _provision_sandbox()    准备运行环境，创建并启动沙箱容器
                        1. _build_labels_and_env()    构建 Docker 容器标签和环境变量
                        2. _resolve_image_auth() → _ensure_image_available()    解析镜像认证信息，必要时拉取镜像
                        3. _prepare_ossfs_mounts()    准备 OSSFS 挂载并登记引用计数，本例无挂载卷
                        4. allocate_port_bindings()    为容器端口 44772 和 8080 预留宿主机端口
                        5. _create_and_start_container()    创建主容器，注入运行时并启动容器
                            5.1 api.create_host_config() → api.create_container()    构建容器配置并创建主容器，此时尚未启动
                            5.2 _prepare_sandbox_runtime()    在主容器启动前注入 OpenSandbox 运行时
                                5.2.1 _copy_execd_to_container()    获取 execd 归档并复制到主容器
                                    1. _fetch_execd_archive()    获取与目标平台匹配的 execd tar 包
                                        1.1 查平台缓存    缓存命中直接返回，未命中则加锁再次检查，避免并发重复初始化
                                        1.2 containers.create()    使用 execd 镜像创建临时容器
                                        1.3 cleanup.callback(...)    立即向 ExitStack 登记删除回调，防止后续操作失败导致容器泄漏
                                        1.4 start() → reload()    启动临时容器并刷新状态
                                        # except DockerException as exc:    临时容器创建或启动失败返回 503，已登记的清理回调仍会执行
                                        1.5 get_archive() → 写入缓存    提取 execd、启动脚本及辅助程序，供后续沙箱复用
                                        # except DockerException as exc:    必需文件提取失败返回 500，避免启动运行时不完整的沙箱
                                        1.6 退出 ExitStack    无论正常返回还是抛出错误，都执行已登记的清理回调
                                            1.6.1 _remove_execd_cache_container()    清理用于提取运行时文件的临时容器
                                                1. remove(force=True)    强制删除临时容器
                                                # except DockerException as exc:    清理失败仅记录警告，避免覆盖原始错误或破坏正常返回
                                    2. put_archive()    将 execd 归档解压到主容器的 /opt/opensandbox 目录
                                    # except DockerException as exc:    注入失败返回 500，交由外层回滚已创建的主容器
                                5.2.2 _install_bootstrap_script()    将 bootstrap.sh 启动脚本复制到主容器
                                5.2.3 复制辅助程序    注入可用的 bwrap、session-gate 和 launcher
                            5.3 container.start()    启动主容器，不等待 execd 标记就绪
                                5.3.1 bootstrap.sh → execd --init    execd 成为 PID 1，负责子进程管理和信号转发
                                    1. server.Serve(listener)    在独立 goroutine 中监听 44772 端口，提供命令执行和文件操作服务
                                    2. startup() → sleep infinity → MarkReady()    启动用户指定的业务进程并标记就绪
                            # except Exception as exc:    5.1～5.3 失败时通过容器对象或容器 ID 强制删除主容器，清理失败仅记录警告，保留原始错误
                        # except Exception as exc:    端口发布冲突时释放旧预留并重新分配端口，最多尝试 3 次，其他错误直接向上抛出
                        # except Exception:    创建最终失败时回滚已创建的 sidecar、OSSFS 挂载和托管卷，防止资源泄漏
                        # finally:    调用 release_port_bindings() 释放 Server 内存中的端口预留，启动成功后由 Docker 实际持有端口映射
                        6. _schedule_expiration()    若设置过期时间，则注册独立定时器，到期自动回收沙箱
                        7. return CreateSandboxResponse    构造包含沙箱 ID、运行状态、创建时间和过期时间的响应对象
                    4.B.3 loop.call_soon_threadsafe(future.set_result, result)    通知事件循环将创建结果写入 future
                    # except BaseException as exc:    4.B.1～4.B.3 失败时兜底清理本次新建的托管卷，即使清理失败也通过 future.set_exception 回传原始错误
            5. future 完成    请求协程恢复执行，取得创建结果或抛出错误
        1.2.3 schedule_lifecycle_history_create()    启用生命周期历史记录时，安排后台记录创建事件
    1.3 FastAPI 返回响应    成功返回 HTTP 202，失败由对应的错误处理器统一生成响应
```

## 2. 主流程

```python
POST /v1/sandboxes
{
    "image": {"uri": "ubuntu:24.04"},
    "entrypoint": ["sleep", "infinity"],
    "timeout": 3600,
    "resourceLimits": {"cpu": "1", "memory": "512Mi"}
}

1. POST /v1/sandboxes    用户请求创建沙箱，本例使用 Docker bridge 网络
    1.1 HTTP Middleware → CreateSandboxRequest    处理请求，解析并校验请求体
        1.1.1 HttpMetricsMiddleware → ConcurrencyLimitMiddleware    记录耗时；启用并发限制时，名额已满返回 503
        1.1.2 RequestIdMiddleware → AuthMiddleware    获取请求 ID，经过 tracing 和 CORS；启用认证时拒绝无效密钥
        1.1.3 CreateSandboxRequest    匹配 /v1 下的 POST /sandboxes，解析请求体，校验失败返回 400
    1.2 lifecycle.create_sandbox()    进入沙箱生命周期路由
        validate_extensions() → validate_renew_policy_conflict() → normalize_network_policy_actions()    检查扩展和续期策略，规范化网络策略
        1.2.1 if not (request.template_id or "").strip(): request = await resolve_sandbox_image_from_request(request)    本次直接指定 ubuntu:24.04，无需从快照解析镜像
        1.2.2 response = await sandbox_service.create_sandbox(request)    本例进入 DockerSandboxService.create_sandbox()，成功后回到 1.2.3
            1. 参数校验    检查镜像、启动命令、超时、资源限制和网络配置
                1.1 检查 lifecycle、poolRef，再次解析镜像，校验 entrypoint、metadata、平台、超时和网络策略
                1.2 resource_limits = self._prepare_resource_limits(request)    512Mi 对应 536870912 字节，1 CPU 对应 1000000000 NanoCPUs
                1.3 self._validate_volume_definitions(request)    检查挂载定义，与工作线程中的实际卷检查分开
                1.4 await asyncio.to_thread(self._validate_network_exists)    在线程池检查网络，本例内置 bridge 直接通过
                1.5 sandbox_env, egress_env = split_egress_env(request.env)    分离主容器与 sidecar 的环境变量
                # except ValueError as e:    环境变量无法拆分时返回 HTTP 400，此时工作线程尚未启动
            2. sandbox_id, created_at, expires_at = self._prepare_creation_context(request)    确定容器标签与定时器共用的数据
                2.1 sandbox_id = self.generate_sandbox_id()    为本次创建生成 UUID
                2.2 created_at = datetime.now(timezone.utc)    记录创建时间
                2.3 expires_at = created_at + timedelta(seconds=3600)    按请求的 timeout 计算截止时间
            3. loop = asyncio.get_running_loop(); future = loop.create_future()    请求和工作线程共用这个 future
            4. Thread(target=_run, daemon=True).start()    从这里开始 4.A 与 4.B 并发推进
                4.A return await future    挂起请求协程，事件循环仍可处理其他请求
                # except ValueError as e:    将工作线程回传的参数错误转换为 HTTP 400
                4.B _run()    Docker 工作线程执行同步的容器创建操作
                    auto_created_volumes = []    只跟踪本次新建的托管卷
                    4.B.1 pvc_inspect_cache, auto_created_volumes = self._validate_volumes(request)    本例没有挂载卷，返回 {}, []
                    4.B.2 result = self._provision_sandbox(sandbox_id, request, ...)    在工作线程中准备并启动容器
                        1. labels, environment = self._build_labels_and_env(...)    构造容器标签与环境变量
                            environment.append("EXECD_INIT=1")    让启动脚本进入 init 模式
                            environment.append(f"OPENSANDBOX_ID={sandbox_id}")    将沙箱 ID 交给容器进程
                            labels 记录 sandbox_id、created_at 和 expires_at，供后续查询和恢复定时器
                        2. image_uri, auth_config = self._resolve_image_auth(...) → self._ensure_image_available(...)    确保 ubuntu:24.04 可用
                            if 本地缺少镜像或平台不匹配: self._pull_image(...)    否则复用本地镜像
                        3. ossfs_mount_keys = self._prepare_ossfs_mounts(request.volumes)    本例没有要登记的挂载
                            本例无 networkPolicy，也未启用 forward，不创建 egress sidecar
                            将挂载映射、资源限制和 bridge 网络写入 host_config_kwargs
                        4. port_bindings = allocate_port_bindings(["44772", "8080"], ...)    分别预留两个宿主机端口
                            socket.bind(...)    探测候选端口，加锁登记到 _RESERVED_HOST_PORTS
                            将宿主机端口写入 host_config_kwargs 和 labels
                        for attempt in range(MAX_PORT_PUBLISH_ATTEMPTS):    最多尝试 3 次，仅端口发布冲突时重试
                        5. created_container = self._create_and_start_container(...)    每次尝试创建并启动主容器，成功即退出重试循环
                            5.1 host_config = api.create_host_config(...) → response = api.create_container(...)    先创建主容器，暂不启动
                                image="ubuntu:24.04", entrypoint=["/opt/opensandbox/bootstrap.sh"], command=["sleep", "infinity"]
                                container = docker_client.containers.get(response["Id"])    取得未启动的主容器
                                runtime_platform = self._resolve_platform_for_container(...)    确定要注入的运行时平台
                            5.2 self._prepare_sandbox_runtime(container, sandbox_id, runtime_platform)    在启动前注入运行时
                                5.2.1 self._copy_execd_to_container(container, ...)    准备目标目录和归档
                                    1. archive = self._fetch_execd_archive(platform)    本例展开缓存未命中的路径
                                        1.1 查平台缓存    缓存命中直接返回，未命中则加锁再次检查，避免并发重复初始化
                                            cache_key = self._normalize_platform_key(platform)    不同平台使用不同的归档
                                            if cache_key in self._execd_archive_cache: return 缓存归档    直接回到外层复制步骤，不创建临时容器
                                            with self._execd_archive_lock, ExitStack() as cleanup:    再查一次缓存，仍未命中才执行 1.2～1.5
                                        1.2 temp = docker_client.containers.create(image=self.execd_image, ...)    从匹配平台的 execd 镜像创建临时容器
                                        1.3 cleanup.callback(self._remove_execd_cache_container, temp)    先登记删除回调，再尝试启动
                                        1.4 temp.start() → temp.reload()    启动并刷新临时容器状态
                                        # except DockerException as exc:    临时容器创建或启动失败返回 503，已登记的清理回调仍会执行
                                        1.5 get_archive() → 写入缓存    提取 execd、启动脚本及辅助程序，供后续沙箱复用
                                            stream, _ = temp.get_archive("/execd")    从临时容器读取归档
                                            data = b"".join(stream)    读取启动脚本和可选辅助程序后，按平台缓存归档
                                            return data    返回前先执行 1.6
                                        # except DockerException as exc:    必需文件提取失败返回 500，避免启动运行时不完整的沙箱
                                        1.6 退出 ExitStack    正常返回或异常退出时，执行已登记的清理回调
                                            1.6.1 self._remove_execd_cache_container(temp)    回收临时容器，不触碰主容器
                                                1. temp.remove(force=True)    强制删除提取归档用的容器
                                                # except DockerException as exc:    清理失败仅记录警告，避免覆盖原始错误或破坏正常返回
                                    2. container.put_archive(path="/opt/opensandbox", data=archive)    确保目标目录存在后，将归档解压到主容器
                                    # except DockerException as exc:    注入失败返回 500，交由外层回滚已创建的主容器
                                5.2.2 _install_bootstrap_script()    将 bootstrap.sh 启动脚本复制到主容器
                                5.2.3 复制辅助程序    注入可用的 bwrap、session-gate 和 launcher
                            5.3 container.start()    Docker 返回后工作线程即可继续，不等待容器内的启动流程完成
                                5.3.1 bootstrap.sh → exec "$EXECD" --init -- "$@"    execd 接替启动脚本成为 PID 1
                                    runtime.PrepareInitMode(...)    启动子进程回收和信号转发
                                    runHTTPServer(...) → serveHTTPUntilShutdown(...)    监听 :44772，调度服务与启动回调，二者不互等
                                    1. server.Serve(listener)    在独立 goroutine 中监听 44772 端口，提供命令执行和文件操作服务
                                    2. startup() → sleep infinity → MarkReady()    启动用户指定的业务进程并标记就绪
                                        startInitEntrypoint(...) → launchUserEntrypoint(...) → launchEntrypoint(...)    启动 sleep infinity，另起 goroutine 等待退出
                                        initManager.MarkReady()    标记 execd 就绪，Docker 工作线程不等待这个信号
                            # except Exception as exc:    5.1～5.3 失败时通过容器对象或容器 ID 强制删除主容器，清理失败仅记录警告，保留原始错误
                        # except Exception as exc:    端口发布冲突时释放旧预留并重新分配端口，最多尝试 3 次，其他错误直接向上抛出
                        # except Exception:    创建最终失败时回滚已创建的 sidecar、OSSFS 挂载和托管卷，防止资源泄漏
                        # finally:    调用 release_port_bindings() 释放 Server 内存中的端口预留，启动成功后由 Docker 实际持有端口映射
                        6. if expires_at is not None: self._schedule_expiration(sandbox_id, expires_at)    本例设置了 3600 秒超时
                            timer.start()    登记过期时间并启动独立定时器，创建请求不等待到期
                            _expire_sandbox(...)    到期后复核，已续期则重新定时；否则尝试停止并删除容器，成功后清理关联资源
                        7. return CreateSandboxResponse(id=sandbox_id, status=status_info, expiresAt=expires_at, ...)    返回 Running 状态和过期时间
                    4.B.3 loop.call_soon_threadsafe(future.set_result, result)    通知事件循环将创建结果写入 future
                    # except BaseException as exc:    4.B.1～4.B.3 失败时兜底清理本次新建的托管卷，即使清理失败也通过 future.set_exception 回传原始错误
            5. future 完成    事件循环执行回调，4.A 恢复；成功则返回 result，失败则抛出异常
        1.2.3 schedule_lifecycle_history_create(background_tasks, request, response)    仅成功路径到达这里，按配置安排后台记录，再返回 response
    1.3 FastAPI 返回响应    成功返回 HTTP 202，失败由对应的错误处理器统一生成响应
        if 创建成功: return HTTP 202    把 CreateSandboxResponse 序列化为 JSON
        sandbox_http_exception_handler()    收到 HTTPException 时保留状态码，统一返回 code 和 message
        中间件写回 X-Request-ID，按需补上 Date，释放并发名额并记录耗时
```
