# Go GitHub 项目与参考资料 · Projects & References

> **核验方式**：2026-12-28 通过 GitHub REST API（规范地址、主语言、Star 数、最近推送、归档状态）与各官方文档 HTTP 请求逐一核验。
> 下表为**核验当日快照**，Star 数与活跃度会变化；项目接口、文档结构与主语言也可能随版本演进，**请以本机 Go 1.27.3 与依赖版本文档为准**。
> 30 个仓库均 `archived: false`（未归档），除特别标注外均活跃维护。

## 0. 阅读大型仓库的方法

1. **先官方文档与最小示例，再源码**；先跑通再读实现。
2. **带着问题读**：「请求从哪进入？」「`context` 在哪一层取消？」「事务边界在哪？」
3. **只读「建议先看」的 1–2 个模块**，单次控制在 1–2 小时；通读大型仓库是效率陷阱。
4. **对照 GoQuest 的同类实现**：读完一个项目的中间件，就回头重构自己的请求日志与超时处理。
5. **注意版本差异**：clone 后切到与依赖版本一致的 tag，不要混读不同大版本 API。

---

## 1. 语言本体、工具链与标准库（G1）

| 项目与链接 | 主语言 / Star / 最近推送 | 适合阶段 | 推荐理由、阅读重点与「先看哪部分」 |
| --- | --- | --- | --- |
| [golang/go](https://github.com/golang/go) | Go · 138.7k · 2026-12-25 | G1–G5 必学 | Go 官方仓库。**先看**：[A Tour of Go](https://go.dev/tour/)、[Effective Go](https://go.dev/doc/effective_go)、[Go by Example](https://gobyexample.com/)；源码仅选读 [`src/net/http`](https://github.com/golang/go/tree/master/src/net/http) 的 `server.go` 入口，理解 `Handler` 与 `ServeMux`。 |
| [spf13/cobra](https://github.com/spf13/cobra) | Go · 45.0k · 2026-12-19 | G1 实践 / G5 工具 | Go CLI 事实标准，适合给 G1.5 的经验值计算器加子命令。**先看**：`command.go` 的 `Execute` 流程与 README 示例。 |
| [spf13/viper](https://github.com/spf13/viper) | Go · 30.6k · 2026-12-21 | G5 选读 | 配置加载库。**先看**：README 的优先级与环境变量绑定；G5 也可仅用标准库 `os.Getenv` + 12-Factor，不必强依赖。 |
| [google/go-cmp](https://github.com/google/go-cmp) | Go · 4.7k · 2026-11-13 | G4 必用 | 深度比较 Go 值，测试结构体/切片时比 `reflect.DeepEqual` 报错更清晰。**先看**：README 的 `cmp.Diff` 示例。 |
| [golangci/golangci-lint](https://github.com/golangci/golangci-lint) | Go · 19.6k · 2026-12-27 | G4 必用 | 聚合多种 Go 静态检查的 lint 运行器。**先看**：`.golangci.yml` 配置示例，先启用少量默认 linter，不要一上来全开。 |
| [securego/gosec](https://github.com/securego/gosec) | Go · 9.1k · 2026-12-23 | G4 必用 | Go 安全静态扫描，能发现硬编码密钥、不安全 TLS、SQL 拼接等。**先看**：README 规则列表与 CLI 用法。 |
| [golang-standards/project-layout](https://github.com/golang-standards/project-layout) | Makefile · 56.8k · 2026-04-28 | G1–G5 布局参考 | 社区归纳的 Go 目录约定（**非 Go 官方标准**，有 [中文 README](https://github.com/golang-standards/project-layout/blob/master/README_zh.md)）。**先看**：`cmd/`、`internal/`、`pkg/` 三节的解释；小项目只用 `cmd/` + `internal/`，不要照搬全部目录。 |

---

## 2. HTTP 服务、路由框架与 API 契约（G2）

| 项目与链接 | 主语言 / Star / 最近推送 | 适合阶段 | 推荐理由、阅读重点与「先看哪部分」 |
| --- | --- | --- | --- |
| [gin-gonic/gin](https://github.com/gin-gonic/gin) | Go · 89.9k · 2026-12-27 | G2 必学 | 主线 HTTP 框架，生态成熟、文档齐全。**先看**：[README](https://github.com/gin-gonic/gin/blob/master/README.md)、[`docs/doc.md`](https://github.com/gin-gonic/gin/blob/master/docs/doc.md) 与 [`gin.go`](https://github.com/gin-gonic/gin/tree/master)、`context.go`、`middleware/recovery.go`；理解 `Engine` 与 `Context` 的生命周期。 |
| [go-chi/chi](https://github.com/go-chi/chi) | Go · 23.4k · 2026-12-07 | G2 选学替代 | 更贴近标准库 `net/http` 的组合式路由器，中间件可复用普通 `http.Handler`。**先看**：[`chi.go`](https://github.com/go-chi/chi/tree/master) 与 `middleware/` 的 timeout、rate limiter，对比 Gin 的设计取舍。 |
| [labstack/echo](https://github.com/labstack/echo) | Go · 32.9k · 2026-12-20 | E2.1 选学 | 高性能极简框架，适合对比 Bind/Validate 与中间件模型。 |
| [gofiber/fiber](https://github.com/gofiber/fiber) | Go · 41.2k · 2026-12-28 | E2.1 选学 | 受 Express 启发、基于 fasthttp（**不兼容 `net/http` 接口**）。**先看**：README 的设计取舍说明，适合用来理解「性能与生态兼容性」的权衡。 |
| [golang-jwt/jwt](https://github.com/golang-jwt/jwt) | Go · 9.3k · 2026-12-04 | G2 拓展 | Go JWT 实现。**先看**：README 的签发与校验示例；若 G2 不做认证可延后到接入 QuestBoard 时再看。 |
| [golang-migrate/migrate](https://github.com/golang-migrate/migrate) | Go · 19.2k · 2026-12-21 | G2 必用 | 数据库版本迁移工具。**先看**：`database/postgres` 与 up/down 迁移文件命名规范，集成到启动流程或 CLI。 |
| [sqlc-dev/sqlc](https://github.com/sqlc-dev/sqlc) | Go · 18.7k · 2026-12-28 | G2–G4 选学 | 从 SQL 生成类型安全 Go 代码，帮助建立「SQL 优先」而非「ORM 黑盒」的思维。**先看**：`examples/` 与配置文件。 |

---

## 3. 数据库、缓存与异步（G2–G3）

| 项目与链接 | 主语言 / Star / 最近推送 | 适合阶段 | 推荐理由、阅读重点与「先看哪部分」 |
| --- | --- | --- | --- |
| [jackc/pgx](https://github.com/jackc/pgx) | Go · 14.6k · 2026-12-28 | G2 必学 | PostgreSQL 驱动与工具集，性能与特性优于纯 `database/sql` 驱动。**先看**：`pgxpool` 配置与事务示例，再对照 [`database/sql` 文档](https://pkg.go.dev/database/sql) 理解连接池。 |
| [go-sql-driver/mysql](https://github.com/go-sql-driver/mysql) | Go · 15.3k · 2026-12-25 | G2 选读 | 若改用 MySQL 的 `database/sql` 驱动；主线用 PostgreSQL，仅作备选参考。 |
| [redis/go-redis](https://github.com/redis/go-redis)（旧址 `go-redis/redis`，已重定向） | Go · 22.3k · 2026-12-24 | G3 必学 | Redis Go 客户端。**先看**：README 的 `NewClient`、TTL、Pipeline 与 `context` 用法。 |
| [hibiken/asynq](https://github.com/hibiken/asynq) | Go · 13.9k · 2026-11-11 | G3 必学 | 基于 Redis 的分布式任务队列，自带重试、限流、幂等与监控 UI。**先看**：README 的 Quick Start 与 `Task`/`Handler` 模型，用它实现异步徽章计算。 |
| [gorilla/websocket](https://github.com/gorilla/websocket) | Go · 24.9k · 最近推送 2025-03-19（**活跃度较低但仍是常用库**） | E3.1 选学 | WebSocket 实现。**先看**：`examples/` 的 echo 示例，重点理解连接读写 goroutine 分工与关闭。 |

---

## 4. 测试、可观测性与并发工具（G3–G4）

| 项目与链接 | 主语言 / Star / 最近推送 | 适合阶段 | 推荐理由、阅读重点与「先看哪部分」 |
| --- | --- | --- | --- |
| [stretchr/testify](https://github.com/stretchr/testify) | Go · 26.3k · 2026-11-20 | G4 必用 | `assert` / `require` / `mock`，配合标准库 `testing` 使用。**先看**：`assert` 与 `mock` 的 README 示例。 |
| [rs/zerolog](https://github.com/rs/zerolog) | Go · 12.6k · 2026-12-14 | G4 选学 | 零分配 JSON 日志库；若不想引入第三方，直接用 Go 1.21+ 标准库 `log/slog` 即可。**先看**：README 的 Context 与全局日志配置。 |
| [uber-go/zap](https://github.com/uber-go/zap) | Go · 24.7k · 2026-09-16 | G4 选读 | 高性能结构化日志库，与 zerolog/`slog` 对比设计取舍。**先看**：README 的 SugaredLogger vs Logger。 |
| [prometheus/client_golang](https://github.com/prometheus/client_golang) | Go · 6.1k · 2026-12-17 | G4 必学 | Go 指标埋点客户端。**先看**：[`promhttp`](https://github.com/prometheus/client_golang/tree/main) 用法与 Counter / Histogram 示例，配合 [Prometheus Go 指南](https://prometheus.io/docs/guides/go-application/)。 |
| [open-telemetry/opentelemetry-go](https://github.com/open-telemetry/opentelemetry-go) | Go · 6.6k · 2026-12-22 | G4 选学 | OpenTelemetry Go API 与 SDK。**先看**：`example/` 中 HTTP 服务的 tracer 初始化与中间件，配合 [OTel Go 文档](https://opentelemetry.io/docs/languages/go/)。 |
| [prometheus/prometheus](https://github.com/prometheus/prometheus) | Go · 68.5k · 2026-12-28 | G4–G5 选读 | Prometheus 服务端源码（Go 大型工程典范）。**先看**：`docs/` 与 `promql/`，源码仅长期拓展。 |

---

## 5. 服务间契约与架构参考（G5）

| 项目与链接 | 主语言 / Star / 最近推送 | 适合阶段 | 推荐理由、阅读重点与「先看哪部分」 |
| --- | --- | --- | --- |
| [grpc/grpc-go](https://github.com/grpc/grpc-go) | Go · 23.2k · 2026-12-24 | G5 必学 | gRPC Go 实现。**先看**：[`examples`](https://github.com/grpc/grpc-go/tree/master/examples) 的 helloworld / route_guide，配合 [gRPC Go Quickstart](https://grpc.io/docs/languages/go/quickstart/)。 |
| [ThreeDotsLabs/wild-workouts-go-ddd-example](https://github.com/ThreeDotsLabs/wild-workouts-go-ddd-example) | Go · 6.5k · 2026-08-27 | G5 架构参考 | 以「渐进式重构」展示 DDD、Clean Architecture、CQRS 的完整 Go 示例，比直接读理论更易消化。**先看**：[仓库根目录](https://github.com/ThreeDotsLabs/wild-workouts-go-ddd-example/tree/master) README 与 `cmd/`、`internal/` 分层，重点关注从单体到拆分的提交历史。 |
| [ardanlabs/service](https://github.com/ardanlabs/service) | Go · 4.1k · 2026-11-16 | G5–E5.2 架构参考 | 生产级 Go 服务 starter-kit，强调分层、生命周期与可观测性。**先看**：[仓库根目录](https://github.com/ardanlabs/service/tree/master) 的 `README.md` 与 `app/` 的领域分组；**体量较大**，不要逐文件通读。 |
| [bxcodec/go-clean-arch](https://github.com/bxcodec/go-clean-arch) | Go · 10.2k · 最近推送 2024-04-24（**活跃度较低**） | G2–G5 选读 | Clean Architecture 的最小清晰示例，适合第一次理解依赖方向。**先看**：`domain/` 与 `usecase/` 的接口定义；因维护放缓，只学思想不直接依赖。 |
| [docker/compose](https://github.com/docker/compose) | Go · 39.6k · 2026-12-28 | G2–G5 必用 | 本地多容器编排。**先看**：官方 Compose 规范与示例 `compose.yaml`，理解服务依赖、健康检查与网络。 |

---

## 6. 官方文档（均已于 2026-12-28 核验 HTTP 200）

| 资料 | 链接 | 用于等级 |
| --- | --- | --- |
| Go 官方文档首页 | https://golang.org/doc/ | G1–G5 |
| A Tour of Go | https://go.dev/tour/ | G1 |
| Go 官方教程（模块/包/测试） | https://go.dev/doc/tutorial/ | G1 |
| Effective Go | https://go.dev/doc/effective_go | G1–G3 |
| How to Write Go Code | https://go.dev/doc/code | G1 |
| Go Language Specification | https://go.dev/ref/spec | G1 查阅 |
| Managing Dependencies（go.mod / go.sum） | https://go.dev/doc/modules/managing-dependencies | G1 |
| Go Module Version Numbers | https://go.dev/doc/modules/version-numbers | G1–G2 |
| Go 1 Compatibility Guarantee | https://go.dev/doc/go1compat | G1 |
| Go by Example | https://gobyexample.com/ | G1–G3 |
| Package `net/http` | https://pkg.go.dev/net/http | G2 |
| Package `database/sql` | https://pkg.go.dev/database/sql | G2 |
| Go Blog · Context | https://go.dev/blog/context | G3 |
| Diagnostics（pprof / race / vet） | https://go.dev/doc/diagnostics | G3–G4、E4.1 |
| Gin 官方站 | https://gin-gonic.com/ | G2 |
| chi 官方站 | https://go-chi.io/ | G2 |
| Prometheus Go Application 指南 | https://prometheus.io/docs/guides/go-application/ | G4 |
| OpenTelemetry Go | https://opentelemetry.io/docs/languages/go/ | G4 |
| gRPC Go Quickstart | https://grpc.io/docs/languages/go/quickstart/ | G5 |
| Docker Compose Docs | https://docs.docker.com/compose/ | G2–G5 |
| The Twelve-Factor App | https://12factor.net/ | G5 |
| MDN HTTP 文档（前置补充） | https://developer.mozilla.org/en-US/docs/Web/HTTP | G2 前置 |

---

## 7. 按任务索引：每个任务该看哪份资料

> 这是 [tasks.md](./tasks.md) 的「随身资料表」：做某项任务时，先点对应链接，按「看哪部分」读 20–60 分钟就立刻动手，**不要顺着文档无限往下读**。所有链接均于 2026-12-28 核验 HTTP 200。

### G1 语法学徒

| 任务 | 先看资料与具体章节 | 配套练习 |
| --- | --- | --- |
| G1.1 Go 环境、模块与工作区 | [安装与环境](https://go.dev/doc/install) → [Create a module](https://go.dev/doc/tutorial/create-module) → [Compile and install](https://go.dev/doc/tutorial/compile-install) → [go.mod 指令速查](https://go.dev/doc/modules/gomod-ref)（`module` / `go` / `require` 三项）→ [模块布局](https://go.dev/doc/modules/layout) | 在空目录执行 `go mod init example.com/goquest`，写一个 `main.go` 打印一行字，依次跑 `go run .`、`go build`、`go test ./...`、`gofmt -w .`、`go vet ./...` |
| G1.2 基础语法与复合类型 | [A Tour of Go](https://go.dev/tour/) 的 Basics、Composite Types、Methods 三组 → [Go by Example](https://gobyexample.com/) 的 Slices、Maps、Structs | 写 `s := []int{1,2}; t := append(s,3)` 并修改 `t[0]`，观察 `s[0]` 是否变化，解释原因 |
| G1.3 函数、接口与错误处理 | [A Tour of Go](https://go.dev/tour/) 的 Interfaces、Errors → [官方错误处理教程](https://go.dev/doc/tutorial/handle-errors) → [Effective Go · Errors](https://go.dev/doc/effective_go) | 定义 `interface{ Save(Task) error }`，写内存与文件两种实现；用 `fmt.Errorf("save task: %w", err)` 包装并用 `errors.Is` 判断 |
| G1.4 包组织与泛型入门 | [官方泛型教程](https://go.dev/doc/tutorial/generics) → [Effective Go · Package names](https://go.dev/doc/effective_go) → [模块版本规则](https://go.dev/doc/modules/version-numbers) | 建 `cmd/goquest/main.go` 与 `internal/xp/xp.go`，写一个泛型 `Max[T constraints.Ordered]` |
| G1.5 里程碑 CLI 计算器 | 回顾 [Go 官方教程总览](https://go.dev/doc/tutorial/)、[Add a test](https://go.dev/doc/tutorial/add-a-test) | 按 [assignments.md #A1](./assignments.md) 逐条验收 |

### G2 接口工匠

| 任务 | 先看资料与具体章节 | 配套练习 |
| --- | --- | --- |
| G2.1 net/http 生命周期 | [pkg.go.dev/net/http](https://pkg.go.dev/net/http) 看 `Handler`、`ServeMux`、`Server` 三个类型 → [Go by Example · HTTP Server](https://gobyexample.com/http-server) | 只用标准库写 `/health` 与 `/tasks`，设置 `ReadTimeout/WriteTimeout/IdleTimeout`，`curl -i` 观察状态码与 Header |
| G2.2 REST API 契约 | [MDN HTTP 文档](https://developer.mozilla.org/en-US/docs/Web/HTTP) 的 Methods / Status codes / Headers → [RealWorld API 规范（主计划资料）](https://realworld-docs.netlify.app/) 参考资源与错误结构 | 为 `/tasks`、`/xp`、`/badges` 写出 OpenAPI 3 YAML（路径、方法、状态码、分页、Error schema） |
| G2.3 Gin 或 chi | [Gin README](https://github.com/gin-gonic/gin/blob/master/README.md) 与 [Gin docs](https://github.com/gin-gonic/gin/blob/master/docs/doc.md)（路由、绑定、中间件、优雅关闭）；或 [chi 官网](https://go-chi.io/) 与 [chi 源码](https://github.com/go-chi/chi/tree/master) 的 `middleware/` | 实现路由分组 + 请求校验 + 日志/恢复中间件 + `signal.Notify` 优雅关闭 |
| G2.4 分层与依赖注入 | [Effective Go · Interfaces](https://go.dev/doc/effective_go) → [bxcodec/go-clean-arch](https://github.com/bxcodec/go-clean-arch) 的 `domain/` 与 `usecase/`（只学依赖方向） | 拆 `handler` / `service` / `repository`，构造函数注入接口，用内存 repository 跑通 service 单测 |
| G2.5 数据库与事务 | [pkg.go.dev/database/sql](https://pkg.go.dev/database/sql) 的 `DB` / `Tx` / `Row` → [jackc/pgx](https://github.com/jackc/pgx) 的 `pgxpool` 示例 → [golang-migrate/migrate](https://github.com/golang-migrate/migrate) 的迁移文件命名 | `pgxpool` 配置连接池，参数化查询 + 事务提交/回滚，写 up/down 迁移 |
| G2.6 里程碑 | 回顾 [Go 官方教程](https://go.dev/doc/tutorial/) | 按 [assignments.md #A2](./assignments.md) 验收 |

### G3 并发与数据

| 任务 | 先看资料与具体章节 | 配套练习 |
| --- | --- | --- |
| G3.1 goroutine 与竞态 | [Go by Example · Goroutines / WaitGroups](https://gobyexample.com/) → [官方诊断文档 · Data race](https://go.dev/doc/diagnostics) | 并发累加计数器，先用 `go test -race ./...` 复现竞态，再用 `Mutex` 修好 |
| G3.2 channel 与 select | [Go by Example · Channels / Select](https://gobyexample.com/) → [A Tour of Go · Channels](https://go.dev/tour/) | 扇出/扇入 + `select` 同时监听业务 channel 与 `ctx.Done()` |
| G3.3 context 超时传播 | [Go Blog · Context](https://go.dev/blog/context)（全文，约 20 分钟，本任务核心）→ [pkg.go.dev/net/http](https://pkg.go.dev/net/http) 的 `NewRequestWithContext` | HTTP 入口创建带超时 `ctx`，逐层传到 DB/Redis，验证取消后下游立即返回 |
| G3.4 sync 原语 | [Go by Example · Mutexes](https://gobyexample.com/) → [pkg.go.dev/sync 文档](https://pkg.go.dev/sync) 查 `Mutex`/`RWMutex`/`Once`/`Pool` | 保护共享 XP map，用 `sync.Once` 初始化一次资源 |
| G3.5 Redis 与异步任务 | [redis/go-redis](https://github.com/redis/go-redis) README 的 Client/TTL/Pipeline → [hibiken/asynq](https://github.com/hibiken/asynq) README Quick Start | 加缓存与写后失效；用 asynq 投递徽章任务并带幂等键 |
| G3.6 里程碑 | [官方诊断文档](https://go.dev/doc/diagnostics) | 按 [assignments.md #A3](./assignments.md) 验收 |

### G4 可靠性工匠

| 任务 | 先看资料与具体章节 | 配套练习 |
| --- | --- | --- |
| G4.1 测试与基准 | [官方添加测试教程](https://go.dev/doc/tutorial/add-a-test) → [stretchr/testify](https://github.com/stretchr/testify) 的 `assert`/`mock` → [google/go-cmp](https://github.com/google/go-cmp) 的 `cmp.Diff` | 表驱动单测 + `httptest` + `Benchmark*`，跑 `go test -race -cover ./...` |
| G4.2 日志与错误规范 | [pkg.go.dev/log/slog](https://pkg.go.dev/log/slog)（Go 1.21+ 标准库，优先用）或 [rs/zerolog](https://github.com/rs/zerolog)；[官方错误处理教程](https://go.dev/doc/tutorial/handle-errors) | JSON 日志带 `request_id`，错误 `%w` 包装并映射状态码 |
| G4.3 指标与追踪 | [Prometheus Go 应用指南](https://prometheus.io/docs/guides/go-application/) → [prometheus/client_golang](https://github.com/prometheus/client_golang) → [OpenTelemetry Go](https://opentelemetry.io/docs/languages/go/) | 暴露 `/metrics`（Counter + Histogram），写 OTel 串联说明 |
| G4.4 安全与门禁 | [securego/gosec](https://github.com/securego/gosec) README → [golangci/golangci-lint](https://github.com/golangci/golangci-lint) 配置示例 | 本地跑 `gosec ./...` 与 `golangci-lint run`，配置 CI |
| G4.5 里程碑 | [The Twelve-Factor App · Config](https://12factor.net/config) | 按 [assignments.md #A4](./assignments.md) 验收 |

### G5 服务架构师

| 任务 | 先看资料与具体章节 | 配套练习 |
| --- | --- | --- |
| G5.1 配置与容器化 | [The Twelve-Factor App](https://12factor.net/) 的 Config / Dependencies / Disposability → [Docker Compose Docs](https://docs.docker.com/compose/) → [spf13/viper](https://github.com/spf13/viper)（可选） | 多阶段 Dockerfile 构建静态二进制，`docker build` 检查镜像体积 |
| G5.2 gRPC 契约 | [gRPC Go Quickstart](https://grpc.io/docs/languages/go/quickstart/) → [grpc/grpc-go examples](https://github.com/grpc/grpc-go/tree/master/examples) 的 helloworld | 定义 `badge.proto`，实现服务端与客户端，写 REST vs gRPC 对比 |
| G5.3 服务边界与 ADR | [ThreeDotsLabs/wild-workouts-go-ddd-example](https://github.com/ThreeDotsLabs/wild-workouts-go-ddd-example/tree/master) 的 README 与提交历史 → [ardanlabs/service](https://github.com/ardanlabs/service/tree/master) 的 `app/` 分区 | 写 2 篇 ADR + 三档用户量容量估算 |
| G5.4 部署与回滚 | [Docker Compose Docs](https://docs.docker.com/compose/) 的 healthcheck 与重启策略 → [Docker Compose 仓库](https://github.com/docker/compose) 示例 | Compose 编排全部组件，演练一次镜像回滚 |
| G5.5 毕业评审 | 回顾 [roadmap.md](./roadmap.md) 与各阶段 ADR | 按 [assignments.md #A5](./assignments.md) 验收 |

### 选学任务

| 任务 | 先看资料 |
| --- | --- |
| E2.1 框架对比 | [labstack/echo](https://github.com/labstack/echo)、[gofiber/fiber](https://github.com/gofiber/fiber) README 的「为何基于/不基于 net/http」 |
| E3.1 WebSocket | [gorilla/websocket](https://github.com/gorilla/websocket) 的 `examples/` |
| E4.1 pprof 与逃逸分析 | [官方诊断文档](https://go.dev/doc/diagnostics) 的 Profiling 与 `go tool pprof` 章节 |
| E5.1 Kubernetes | [ardanlabs/service](https://github.com/ardanlabs/service/tree/master) 的部署清单与 Kubernetes 官方文档 |
| E5.2 源码拆解 | [prometheus/prometheus](https://github.com/prometheus/prometheus) 或 [ardanlabs/service](https://github.com/ardanlabs/service/tree/master) 按「入口 → 请求链路 → 数据层 → 扩展点」阅读 |

---

## 8. 版本差异与核验提示

- **规范地址变更**：`go-redis/redis` 已重定向到 `redis/go-redis`，清单采用新址并注明旧址。
- **活跃度提示**：`bxcodec/go-clean-arch`（2024-04-24）、`gorilla/websocket`（2025-03-19）推送较早，前者只学架构思想，后者仍为常用 WebSocket 库但需关注维护状态。
- **非官方约定**：`golang-standards/project-layout` 是社区整理而非 Go 团队官方标准，不要把它当硬性规范；Go 官方更强调 `cmd/` + `internal/` + 按领域分包的最小结构。
- **版本差异**：Go 语言兼容性承诺强（[go1compat](https://go.dev/doc/go1compat)），但第三方库大版本 API 差异明显（如 gin v1、grpc-go、go-redis v9）；安装时固定 `go.mod` 版本，阅读同版本文档。
- **未验证项**：以上链接与元数据均已联网核验；**各项目具体章节的教学质量、与你本地环境的兼容性**需在实际学习中确认，本清单不对其背书。
