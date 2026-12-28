# Go 学习任务清单 · Tasks

> `G*` 为**必学**，`E*` 为**选学**（不阻塞升级）。
> 任务 ID 与标题与 [index.html](./index.html) 看板一一对应；勾选进度保存在浏览器本地，**与本 Markdown 不同步**（详见 [README.md](./README.md)）。
> **每项任务具体该读哪份资料、看哪一节：[projects.md 第 7 节「按任务索引」](./projects.md)。**
> 预计耗时按「每周 6 小时」估算，括号内为小时数。

## G1 语法学徒 · Go 基础与工具链（12h）

- [ ] **G1.1 Go 环境、模块与工作区**（2h）— 完成条件：确认 `go version`；配置 `GOPROXY`；在 `goquest` 目录执行 `go mod init`；跑通 `go run` / `go build` / `go test` / `gofmt` / `go vet` 五条命令并说明各自用途。
- [ ] **G1.2 基础语法与复合类型**（4h）— 完成条件：熟练使用变量、常量、控制流、数组、切片、map、结构体；写小程序演示切片共享底层数组与 `append` 扩容的影响，以及 `make` 与字面量初始化的区别。
- [ ] **G1.3 函数、接口与错误处理**（3h）— 完成条件：实现多返回值与命名返回；用隐式接口定义 `Store` 并给出内存与文件两种实现；使用 `fmt.Errorf("%w")` 包装错误并用 `errors.Is` / `errors.As` 判断；说明 `panic`/`recover` 的适用边界。
- [ ] **G1.4 包组织与泛型入门**（2h）— 完成条件：按 `cmd/` 与 `internal/` 组织包，理解导出规则与 `init`；写一个泛型函数（如 `Max[T constraints.Ordered]`）并说明何时不该用泛型。
- [ ] **G1.5 里程碑 v0.1：CLI 经验值计算器**（1h）— 完成条件：命令行输入任务难度与数量，输出经验值与等级；代码提交 Git 并打 Tag `v0.1`。

## G2 接口工匠 · HTTP、框架与分层（18h）

- [ ] **G2.1 net/http 与请求生命周期**（3h）— 完成条件：只用标准库写出 `/health` 与 `/tasks` 两个接口，配置 `ReadTimeout` / `WriteTimeout` / `IdleTimeout`，用 `curl` 验证方法、状态码与 Header，画出请求进入 Handler 的调用链。
- [ ] **G2.2 REST API 契约与路由设计**（3h）— 完成条件：设计 GoQuest 的契约（`/tasks`、`/xp`、`/badges`），明确方法、状态码、分页、统一错误结构、幂等规则，并写出一份 OpenAPI 规范文件。
- [ ] **G2.3 用 Gin 或 chi 构建 HTTP 服务**（4h）— 完成条件：用选定框架实现路由分组、请求绑定与校验、日志/恢复中间件、优雅关闭（`signal.Notify` + `Shutdown`）；对比它与 `net/http` 的差异。
- [ ] **G2.4 分层架构与依赖注入**（4h）— 完成条件：代码拆为 `handler` → `service` → `repository`；`service` 不依赖框架请求对象，通过构造函数注入接口；替换仓储为内存实现后单测通过。
- [ ] **G2.5 数据持久化：database/sql 与 pgx**（3h）— 完成条件：用 `pgx` 连接 PostgreSQL，配置连接池参数；实现参数化查询与事务（创建任务 + 写 XP 记录同事务提交/回滚）；编写可重复执行的迁移脚本。
- [ ] **G2.6 里程碑 v0.2：GoQuest HTTP API 可运行**（1h）— 完成条件：`go build` 产出二进制、接口与数据库联调通过、打 Tag `v0.2`。

## G2 选学

- [ ] **E2.1 [选学] Echo / Fiber 框架对比**（3h）— 完成条件：用另一种框架实现同一个 `/tasks` 接口，写出 300 字对比（中间件模型、性能取舍、生态）。

## G3 并发与数据 · goroutine、context 与缓存异步（18h）

- [ ] **G3.1 goroutine 与并发模型**（4h）— 完成条件：用 `sync.WaitGroup` 管理一组并发任务；用 `go test -race ./...` 检测并修复一处数据竞争；解释 goroutine 与 OS 线程的关系。
- [ ] **G3.2 channel 与 select**（3h）— 完成条件：实现扇出/扇入模式；正确处理 channel 关闭与 `ok` 判断；用 `select` 同时响应业务通道与 `ctx.Done()`。
- [ ] **G3.3 context 与超时传播**（3h）— 完成条件：为 HTTP 入口、数据库查询、外部调用全链路传递 `context`；验证客户端断开或超时后下游能及时取消，不留下泄漏的 goroutine。
- [ ] **G3.4 sync 原语与并发安全数据结构**（3h）— 完成条件：用 `Mutex`/`RWMutex` 保护共享 XP 计数器，用 `sync.Once` 初始化单例资源；说明并发写普通 map 为何 panic，以及 `sync.Pool` 的适用场景。
- [ ] **G3.5 Redis 缓存与异步任务**（3h）— 完成条件：用 `go-redis` 为排行榜/统计加缓存并设 TTL 与写后失效；用 `hibiken/asynq` 或受控后台 worker 异步计算徽章并引入幂等键，重复投递不重复发徽章。
- [ ] **G3.6 里程碑 v0.3：并发安全的 XP 与异步徽章**（2h）— 完成条件：`-race` 全绿，压测下无竞态与泄漏，打 Tag `v0.3`。

## G3 选学

- [ ] **E3.1 [选学] WebSocket 实时推送**（5h）— 完成条件：用 `gorilla/websocket` 推送任务完成事件，处理连接生命周期与心跳。

## G4 可靠性工匠 · 测试、可观测与安全（15h）

- [ ] **G4.1 单元测试与基准测试**（4h）— 完成条件：表驱动测试覆盖 XP 计算与错误处理；`httptest` 覆盖 handler；用接口 mock 测 service；`go test -cover ./...` 与至少一个 `Benchmark*` 可运行。
- [ ] **G4.2 结构化日志与错误处理规范**（3h）— 完成条件：用 `log/slog` 或 `zerolog` 输出 JSON 日志并携带 `request_id`；定义错误分类与 HTTP 状态码映射；确认不打印密码/token。
- [ ] **G4.3 指标与链路追踪**（3h）— 完成条件：用 `prometheus/client_golang` 暴露 `/metrics`，采集请求数、延迟直方图与错误率；接入 OpenTelemetry Go SDK 并说明一次请求如何串联日志/指标/追踪。
- [ ] **G4.4 安全加固与质量门禁**（3h）— 完成条件：通过 `gosec` 与 `golangci-lint` 检查；密钥从环境变量读取；实现登录限流、CORS 白名单与参数校验；CI 上运行 lint + `go vet` + `go test -race`。
- [ ] **G4.5 里程碑 v0.4：可诊断的 GoQuest**（2h）— 完成条件：日志/指标/追踪说明入仓，CI 全绿，打 Tag `v0.4`。

## G4 选学

- [ ] **E4.1 [选学] pprof 性能剖析与逃逸分析**（5h）— 完成条件：用 `go test -bench -cpuprofile`、`go tool pprof` 和 `-gcflags="-m"` 定位一处分配热点并给出优化前后对比。

## G5 服务架构师 · 部署、契约与架构决策（15h）

- [ ] **G5.1 配置、构建与容器化**（3h）— 完成条件：按 12-Factor 读取配置与密钥；编写多阶段 Dockerfile 产出最小静态二进制镜像；`docker build` 成功且镜像体积合理。
- [ ] **G5.2 gRPC 与 protobuf 服务间契约**（3h）— 完成条件：用 `grpc-go` 定义并实现 `BadgeService` 的 proto 契约与客户端调用；写出 gRPC 与 REST 在本场景的选型对比。
- [ ] **G5.3 服务边界与架构决策**（3h）— 完成条件：写 2 篇 ADR（「为何把统计能力独立为 Go 服务」「为何此时不引入消息队列/K8s」），给出 1 万 / 10 万 / 100 万用户下的 QPS、连接数与瓶颈顺序估算。
- [ ] **G5.4 部署、健康检查与回滚**（3h）— 完成条件：Compose 编排 GoQuest + PostgreSQL + Redis + Prometheus，配置 liveness/readiness 与优雅停机；演练一次镜像版本回滚。
- [ ] **G5.5 毕业架构评审与总结**（3h）— 完成条件：输出当前架构图、ADR、演进路线与 13 周复盘；打 Tag `v0.5`。

## G5 选学延伸（完成后按需推进，不阻塞毕业）

- [ ] **E5.1 [选学] Kubernetes 部署与 HPA**（10h）— 完成条件：编写 Deployment / Service / Ingress / ConfigMap / Secret / HPA，说明扩缩容依据与探针配置。
- [ ] **E5.2 [选学] 大型 Go 项目源码拆解**（长期）— 完成条件：从 [projects.md](./projects.md) 选 1 个项目，按「入口 → 请求链路 → 数据层 → 扩展点」输出阅读报告。

---

**合计**：必学 27 项（78h），选学 5 项。完成每项后请同步在 [index.html](./index.html) 勾选以跟踪进度。
