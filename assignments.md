# Go 阶段作业、验收标准与复习问题 · Assignments

> 每一级一个「Boss 作业」，必须**逐条通过验收标准**才解锁下一级。
> 复习问题请口头或写下来回答，答不上来就回看对应任务与 [projects.md](./projects.md) 资料。

## A1 · G1 Boss 战：命令行经验值计算器（Go 版 Hello World+）

**作业**：用 Go 写 `goquest` CLI：输入任务难度与数量，计算总经验值并输出等级，包含错误处理与单元测试。

**验收标准**
1. 使用 `go mod init` 管理模块，`cmd/` 与 `internal/` 分包，代码经 `gofmt` 格式化、`go vet ./...` 零告警。
2. 用结构体 + 接口组织计算逻辑，至少一种可替换实现；错误通过 `error` 返回并用 `%w` 包装，不用 `panic` 处理非法输入。
3. 至少 3 个 `go test` 用例覆盖正常与边界输入（0 个任务、未知难度、负数）。
4. `go build` 生成可执行二进制，运行输出预期结果；代码入仓并打 Tag `v0.1`。

**复习问题**
1. 切片与数组的区别？`append` 为什么可能改变原切片内容？如何避免？
2. Go 的接口是隐式实现，它与 Java/C# 的显式 `implements` 在设计上有什么不同？
3. 值接收者与指针接收者如何选择？
4. `errors.Is` / `errors.As` 解决什么问题？什么时候才应该用 `panic`？
5. `go.mod`、`go.sum`、`GOPROXY` 各起什么作用？

**常见误区**：把 nil 切片当空切片直接比较；用 `interface{}` / `any` 绕开类型设计；用 `panic` 代替错误返回；忽略 `gofmt` 与 `go vet`。

---

## A2 · G2 Boss 战：GoQuest REST API 上线前形态

**作业**：把 CLI 升级为分层 REST API，接入 PostgreSQL，提供可复现的 API 契约与迁移脚本。

**验收标准**
1. 采用 `handler` → `service` → `repository` 分层，service 不导入框架请求类型，可通过替换 repository 跑通单测。
2. OpenAPI 契约覆盖 `/tasks`、`/xp`、`/badges` 的方法、状态码、分页与统一错误结构；参数校验返回 400，未找到返回 404。
3. 使用 `pgx` 参数化查询与连接池；「创建任务 + 写 XP 记录」在同一事务内，验证失败时回滚。
4. `http.Server` 配置读写与空闲超时，实现 `signal.Notify` 优雅关闭；`curl` 验证主要接口。
5. 数据库迁移脚本可重复执行；打 Tag `v0.2`。

**复习问题**
1. `net/http` 中 `Handler`、`ServeMux`、`ResponseWriter` 各自职责？中间件本质是什么？
2. 为什么 `database/sql` 的 `QueryRowContext` 必须传 `context`？
3. 连接池的 `MaxOpenConns` / `MaxIdleConns` / `ConnMaxLifetime` 分别控制什么？
4. 什么是 SQL 注入？参数化查询为什么能防住它？
5. 依赖倒置在 Go 里通常如何实现？为什么不建议在 service 里直接用全局变量访问 DB？
6. `POST` 创建资源应返回什么状态码？什么是幂等性？

**常见误区**：胖 handler 里混写 HTTP/SQL/业务；拼接 SQL 字符串；不设任何 HTTP 超时；把 `golang-standards/project-layout` 全目录照搬；忽略 `rows.Close()` 与 `rows.Err()`。

---

## A3 · G3 Boss 战：并发安全 + 缓存 + 异步徽章

**作业**：为 GoQuest 增加并发 XP 计算、Redis 缓存与异步徽章计算，并证明无竞态、无泄漏、可幂等。

**验收标准**
1. `go test -race ./...` 全绿；用 `sync.WaitGroup` 或受控 worker 管理 goroutine 生命周期，无泄漏。
2. `context` 从 HTTP 入口贯穿到 DB、Redis 与外部调用；客户端取消或超时后能及时退出。
3. 共享状态由 `Mutex`/`RWMutex` 或 channel 正确保护，并说明选择理由。
4. Redis 缓存有 Key 命名规范、TTL 与写后失效策略；异步徽章任务带幂等键，重复消费不重复发徽章。
5. 附一份简单压测或并发测试结果与观察结论；打 Tag `v0.3`。

**复习问题**
1. goroutine 与 OS 线程的区别？为什么 Go 能轻松开成千上万个 goroutine？
2. 什么是 goroutine 泄漏？列举 2 种常见成因与避免方法。
3. `context.WithTimeout` 与 `http.Client.Timeout` 的关系？为什么调用链每一层都要传 `ctx`？
4. 什么时候用 `Mutex`，什么时候用 channel？
5. `select` 配合 `ctx.Done()` 的作用是什么？
6. 异步任务为什么必须幂等？重试为什么需要退避与上限？

**常见误区**：随手 `go func()` 不管退出；用 channel 硬套所有共享状态；忽略 `-race`；缓存不设 TTL；把「重试」写成无上限死循环。

---

## A4 · G4 Boss 战：可诊断、可门禁的服务

**作业**：补齐测试、结构化日志、指标、追踪与安全检查，让 GoQuest 出问题能被定位、合并前能被自动拦截。

**验收标准**
1. 表驱动单测 + `httptest` + 接口 mock 覆盖 XP 计算、handler 与 service；`go test -cover ./...` 与至少一个 `Benchmark*` 通过。
2. JSON 结构化日志携带 `request_id`，错误使用 `%w` 包装并按类别映射 HTTP 状态码；确认日志不含密码/token。
3. `/metrics` 暴露请求数、延迟直方图与错误率，可被 Prometheus 抓取；附 OTel 链路串联说明。
4. `gosec` 与 `golangci-lint` 无高危问题；密钥来自环境变量；有限流与 CORS 白名单。
5. CI 配置 `lint + go vet + go test -race + go build`；打 Tag `v0.4`。

**复习问题**
1. 表驱动测试适合什么场景？`httptest` 相比启动真实端口的好处是什么？
2. `-race` 检测的原理是什么？为什么 CI 中值得开启？
3. 日志、指标、追踪分别回答什么问题？`request_id` 如何串联它们？
4. RED 指标指哪三个？为什么延迟要看直方图而不是平均值？
5. `gosec` 能发现哪类问题？为什么它不能替代人工安全设计？
6. 基准测试中 `b.ReportAllocs()` 与 `b.ResetTimer()` 的用途？

**常见误区**：只测 happy path；吞掉错误后统一返回 500；打印敏感信息；CI 允许红着合并；把覆盖率数字当质量本身。

---

## A5 · G5 Boss 战：容器化部署与毕业架构评审

**作业**：将 GoQuest 容器化部署，定义 gRPC 契约，并完成一份面向 reviewer 的架构评审文档。

**验收标准**
1. 多阶段 Dockerfile 产出小体积镜像；配置与密钥通过环境变量/Secret 分离，不写死在代码或镜像中。
2. Compose 编排 GoQuest + PostgreSQL + Redis + Prometheus，含健康检查、liveness/readiness 与优雅停机；完成一次镜像版本回滚演练。
3. 定义 proto 契约并用 `grpc-go` 实现 `BadgeService` 调用；给出 REST vs gRPC 的选型对比。
4. 2 篇 ADR 包含背景、备选方案、决策、取舍与放弃理由；给出 1 万 / 10 万 / 100 万用户下的容量估算与瓶颈顺序。
5. 架构图与真实代码一致，附 13 周复盘与下一阶段选学顺序；打 Tag `v0.5`。

**复习问题**
1. 多阶段构建为什么能显著减小镜像？静态二进制与 CGO 有什么关系？
2. liveness 与 readiness 探针的区别？配错会导致什么现象？
3. gRPC 相比 REST 的优势与代价是什么？什么场景不必用 gRPC？
4. 超时、有限重试与退避、熔断、降级分别解决什么问题？
5. 什么信号说明「现在该把统计能力拆为独立服务」？什么情况下拆是过度设计？
6. 如果流量明天涨 10 倍，你会按什么顺序优化？为什么？

**常见误区**：容器里直接 `go run`；容器无健康检查；不设超时让慢依赖拖垮全链路；为了「微服务」拆出不必要的服务；ADR 写成流水账。

---

## 选学模块验收提示

- **E4.1 pprof**：必须给出优化前后 CPU/内存分配对比数据，而不只是贴命令。
- **E5.1 Kubernetes**：必须解释 ConfigMap/Secret 区别与 HPA 扩缩容依据，而不只是把 YAML 跑通。
- **E5.2 源码拆解**：输出「入口 → 请求链路 → 数据层 → 扩展点」四段式报告，不追求逐行读完。
