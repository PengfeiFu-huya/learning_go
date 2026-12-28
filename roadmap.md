# Go 学习计划 · 总体路线 Roadmap

> 适用参数：少量编程基础 / 每周 6 小时 / 无明确技术栈 / Go 专项 13 周（78 小时）。
> 核验日期：**2026-12-28**；所有外部链接汇总于 [projects.md](./projects.md) 且已联网核验。

## 1. 升级规则与依赖图

**主线 = GoQuest 经验值与徽章统计服务**，每一级的产出都是下一级的基础，禁止跳级。

**升级规则**：完成该级全部必学任务 + 通过对应 Boss 作业验收 → 解锁下一级；选学任务（`E*`）不阻塞升级；每级打 Git Tag 并写复盘。

```
G1 语法学徒 (Go 基础/模块/接口/错误)       [第 1–2 周, 12h]
   └─> G2 接口工匠 (net/http/Gin/分层/DB)  [第 3–5 周, 18h]
          └─> G3 并发与数据 (goroutine/channel/context/Redis/异步) [第 6–8 周, 18h]
                 └─> G4 可靠性 (测试/日志/指标/追踪/安全)         [第 9–10 周, 15h]
                        └─> G5 服务架构师 (构建/部署/gRPC/ADR)   [第 11–13 周, 15h]
                               └─> [选学] pprof 深挖 / K8s / 大型源码拆解
```

**为什么是这个顺序**：先建立静态类型与 Go 特有的「切片 / 接口 / error」直觉（G1），再用标准库 `net/http` 理解 HTTP 请求生命周期，然后才引入框架与分层（G2）；有了真实服务后再上并发与共享状态（G3），此时才能体会竞态与 context 的意义；接着用测试与可观测性守住质量（G4）；最后才谈部署、服务间契约与架构决策（G5）。**先写对，再写快，最后才谈分布式。**

## 2. 总体时间表（每周 6 小时）

| 等级 | 周次 | 必学耗时 | 累计 | 阶段成果（Git Tag） | 新增架构能力 |
| --- | --- | --- | --- | --- | --- |
| G1 语法学徒 | 1–2 | 12h | 12h | `v0.1` CLI 经验值计算器 | 包组织、纯函数、输入输出边界 |
| G2 接口工匠 | 3–5 | 18h | 30h | `v0.2` GoQuest REST API + PostgreSQL | 请求链路、API 契约、分层与依赖倒置、连接池 |
| G3 并发与数据 | 6–8 | 18h | 48h | `v0.3` 并发 XP 计算 + 缓存 + 异步徽章 | goroutine 生命周期、超时传播、幂等 |
| G4 可靠性工匠 | 9–10 | 15h | 63h | `v0.4` 测试/日志/指标/安全门禁 | 可测性、可诊断性、错误分类 |
| G5 服务架构师 | 11–13 | 15h | 78h | `v0.5` 容器化 + gRPC + 架构评审 | 部署、服务边界、ADR、容量估算 |

**每周节奏建议（6h）**：周二 2h 读文档/示例；周四 2h 写 GoQuest 代码；周末 2h 补测试、跑 `go vet` / `-race`、写复盘。

## 3. 必学 vs 选学

- **必学（78h）**：[tasks.md](./tasks.md) 中全部 `G*` 任务与 [assignments.md](./assignments.md) 的 A1–A5。
- **选学（不阻塞升级）**：
  - `E2.1` Echo / Fiber 与 Gin / chi 框架对比（3h）
  - `E3.1` WebSocket 实时推送（5h）
  - `E4.1` pprof 性能剖析与逃逸分析（5h）
  - `E5.1` Kubernetes 部署与 HPA（10h）
  - `E5.2` 大型 Go 项目源码拆解（长期）

## 4. 各等级详细路线

### G1 语法学徒 · Go 基础与工具链
- **前置**：无（建议已有 Git 与 HTTP 基础，见 [README.md](./README.md)）。
- **学习目标**：熟练使用 Go 工具链，理解值语义、切片、接口与 error，写出惯用 Go 代码。
- **核心知识点**：`go mod` / `go.work` / `GOPROXY`；`go run/build/test/vet/fmt`；变量、常量、控制流、数组、切片（底层数组与扩容）、map、结构体；函数多返回值、方法接收者（值 vs 指针）；接口隐式实现与「接受接口、返回结构体」；`errors.Is/As`、`fmt.Errorf("%w")`、panic/recover 边界；泛型入门；包可见性。
- **学习顺序与耗时**：G1.1(2h) → G1.2(4h) → G1.3(3h) → G1.4(2h) → G1.5(1h)，共 12h。
- **常见误区**：① 把 `nil` 切片和空切片混为一谈；② 切片 `append` 后不意识到底层数组被共享；③ 滥用 `panic` 当业务错误；④ 用「继承」思维理解接口，到处写空接口 `interface{}` / `any`；⑤ 忽略 `gofmt`，代码风格混乱。
- **推荐资料**：[A Tour of Go](https://go.dev/tour/)、[Go by Example](https://gobyexample.com/)、[Effective Go](https://go.dev/doc/effective_go)、[Go 官方教程](https://go.dev/doc/tutorial/)、[golang/go](./projects.md)。
- **任务与作业**：见 [tasks.md #G1](./tasks.md) 与 [assignments.md #A1](./assignments.md)。

### G2 接口工匠 · HTTP、框架与分层
- **前置**：G1 全部必学 + A1 通过。
- **学习目标**：从命令行程序过渡到生产可读的 REST API 服务，建立分层与依赖倒置习惯。
- **核心知识点**：`net/http` 的 `Handler` / `ServeMux` / `Request` / `ResponseWriter`；超时与 `http.Server` 配置；REST 资源、状态码、分页、统一错误响应；Gin 或 chi 的路由分组、中间件、参数绑定校验；handler → service → repository 分层；`database/sql` 与 `pgx`、连接池、`context` 传递、事务与参数化查询；数据库迁移。
- **学习顺序与耗时**：G2.1(3h) → G2.2(3h) → G2.3(4h) → G2.4(4h) → G2.5(3h) → G2.6(1h)，共 18h。
- **常见误区**：① 一上来就用 Gin，不懂 `net/http` 导致中间件和超时都只会照抄；② 把业务 SQL 和 HTTP 解析都写进 handler（「胖 handler」）；③ 用字符串拼接 SQL；④ 不设 `ReadTimeout` / `WriteTimeout` / `IdleTimeout`；⑤ 用全局变量传数据库和 configs，无法单测。
- **推荐资料**：[net/http 文档](https://pkg.go.dev/net/http)、[database/sql 文档](https://pkg.go.dev/database/sql)、[Gin README](https://github.com/gin-gonic/gin/blob/master/README.md)、[go-chi/chi](./projects.md)、[jackc/pgx](./projects.md)、[golang-migrate/migrate](./projects.md)。
- **任务与作业**：见 [tasks.md #G2](./tasks.md) 与 [assignments.md #A2](./assignments.md)。

### G3 并发与数据 · goroutine、context 与缓存异步
- **前置**：G2 全部必学 + A2 通过。
- **学习目标**：安全地使用 Go 的并发能力，处理共享状态、超时与异步任务。
- **核心知识点**：goroutine 调度概念与生命周期；`sync.WaitGroup`、`Mutex` / `RWMutex` / `Once` / `Pool`、并发写 map 会 panic；channel 的缓冲、关闭与 `select`、扇出扇入；`context.WithTimeout` / `WithCancel` / `WithValue` 与超时沿调用链传播；`go test -race`；`go-redis` 缓存与 TTL、缓存失效；`hibiken/asynq` 或受控后台 worker 处理徽章计算、幂等键。
- **学习顺序与耗时**：G3.1(4h) → G3.2(3h) → G3.3(3h) → G3.4(3h) → G3.5(3h) → G3.6(2h)，共 18h。
- **常见误区**：① 随手 `go func()` 不管理退出，造成 goroutine 泄漏；② 不传 `context`，下游超时无法中断；③ 用 channel 解决所有共享状态问题，反而写出难读代码（能用 mutex 就别硬套 channel）；④ 忽略 `-race`，上线后才发现数据竞争；⑤ 异步任务不做幂等，重试后重复发徽章。
- **推荐资料**：[Go Blog · Context](https://go.dev/blog/context)、[Go 并发模式（Go by Example）](https://gobyexample.com/)、[go.dev 诊断工具](https://go.dev/doc/diagnostics)、[redis/go-redis](./projects.md)、[hibiken/asynq](./projects.md)。
- **任务与作业**：见 [tasks.md #G3](./tasks.md) 与 [assignments.md #A3](./assignments.md)。

### G4 可靠性工匠 · 测试、可观测与安全
- **前置**：G3 全部必学 + A3 通过。
- **学习目标**：让服务可测、可诊断、能挡住常见安全问题。
- **核心知识点**：`testing` 表驱动测试、`httptest`、接口 mock、`testify` / `go-cmp`、`-cover` 与 `-bench`；`log/slog` 或 `zerolog` 结构化日志与 `request_id`；错误分类（客户端错 vs 服务端错）与 `%w` 包装；`prometheus/client_golang` 暴露 `/metrics` 与 RED 指标；OpenTelemetry Go SDK 概念；`gosec` 静态安全检查、`golangci-lint`、密钥环境变量、限流与 CORS。
- **学习顺序与耗时**：G4.1(4h) → G4.2(3h) → G4.3(3h) → G4.4(3h) → G4.5(2h)，共 15h。
- **常见误区**：① 只测「正常路径」，不测错误与边界；② 把错误统一吞成 `fmt.Println` 后返回 500，丢失堆栈与上下文；③ 日志打印敏感字段（密码、token）；④ 指标只埋请求数，没有延迟与错误率；⑤ 把 lint 当可选，PR 红着也合并。
- **推荐资料**：[Go 官方诊断文档](https://go.dev/doc/diagnostics)、[Prometheus Go 指南](https://prometheus.io/docs/guides/go-application/)、[OpenTelemetry Go](https://opentelemetry.io/docs/languages/go/)、[golangci-lint](./projects.md)、[securego/gosec](./projects.md)。
- **任务与作业**：见 [tasks.md #G4](./tasks.md) 与 [assignments.md #A4](./assignments.md)。

### G5 服务架构师 · 部署、契约与架构决策
- **前置**：G4 全部必学 + A4 通过。
- **学习目标**：把 GoQuest 真正部署起来，并能解释服务边界与演进取舍。
- **核心知识点**：12-Factor 配置、环境变量与密钥分离；多阶段 Dockerfile 构建静态二进制；`docker compose` 编排与依赖健康检查；gRPC + protobuf 契约、与 REST 对比；超时、有限重试与退避、熔断/降级；liveness 与 readiness 探针、优雅关闭与版本回滚；ADR、容量估算（QPS/连接数/内存）、何时该拆服务。
- **学习顺序与耗时**：G5.1(3h) → G5.2(3h) → G5.3(3h) → G5.4(3h) → G5.5(3h)，共 15h。
- **常见误区**：① 为「微服务」而拆分，把一次事务变成跨服务分布式事务；② 不设超时让慢依赖拖垮全链路；③ 容器里直接 `go run` 或用超大基础镜像；④ ADR 写成变更日志，不写「放弃方案的理由」；⑤ 照搬 `golang-standards/project-layout` 全部目录，项目还很小就造出几十个空包。
- **推荐资料**：[The Twelve-Factor App](https://12factor.net/)、[gRPC Go Quickstart](https://grpc.io/docs/languages/go/quickstart/)、[Docker Compose](https://docs.docker.com/compose/)、[ThreeDotsLabs/wild-workouts-go-ddd-example](./projects.md)、[ardanlabs/service](./projects.md)。
- **任务与作业**：见 [tasks.md #G5](./tasks.md) 与 [assignments.md #A5](./assignments.md)。

## 5. 何时引入复杂度（避免过设计）

| 场景 | 建议做法 | 不要做 |
| --- | --- | --- |
| 单服务、日活很低 | 一个 Go 二进制 + PostgreSQL + Compose，目录按 `cmd/`、`internal/` 划分 | 上 K8s、服务网格、CQRS 框架 |
| 并发请求变多 | 先用 `context` + 超时 + 连接池，跑 `-race` 与压测定位瓶颈 | 一上来就引入复杂 worker pool 库 |
| 读多写少的热点查询 | 先索引，再 Redis 缓存 + TTL + 失效策略 | 多级缓存 + 缓存预热平台 |
| 耗时任务阻塞请求 | 引入一个简单异步队列（asynq 或受控 goroutine worker）并做幂等 | 直接上 Kafka 集群 |
| 某模块需要独立扩缩容或语言优势 | 只拆这一个服务（GoQuest 正是这种场景） | 把整个系统一次性拆成多个服务 |
| 服务间需要强一致事务 | 优先调整边界，把相关数据放回同一服务/同一库 | 急着引入两阶段提交 |

**一句话原则**：复杂度由**可观测的痛点**驱动，不由技术清单驱动。每引入一个组件，都要写清「解决什么当前问题、引入什么新成本」。

## 6. 时间多或少时如何调整

### 每周只有 3 小时
- 拉长到 **26 周**，或保留 G1、G2、G3.1–G3.3、G4.1–G4.2、G5.1、G5.5 作为核心，把数据库迁移、Redis、异步、OTel、gRPC 标记为后续补齐。
- **不要跳过 Boss 作业验收**：可以缩小实现范围，但不能降低验收标准。

### 每周 10 小时
- 保持等级顺序，加厚 G2.2（OpenAPI 契约）、G4.1（边界与模糊测试）、G4.4（CI 门禁）；
- 在 G3 后插入 `E3.1` WebSocket 实时推送，在 G4 后插入 `E4.1` pprof + 逃逸分析；
- 用真实压测数据（如 `hey`）验证优化效果。

### 每周 20 小时以上
- 6–7 周走完必学，随后 `E5.1` Kubernetes 部署、`E5.2` 阅读 `ardanlabs/service` 或 `prometheus/prometheus` 源码；
- 把 GoQuest 接入主计划 QuestBoard，完成跨语言服务调用与降级演练。

### 通用调整规则
1. 卡住超过 2 小时：先查 [projects.md](./projects.md) 的官方文档与示例，再拆小任务；连续两周卡住就缩小实现范围。
2. 每周复盘 15 分钟：运行 `go vet ./...`、`go test -race ./...`，记录本周最容易忘的 3 条 Go 惯用法。
3. 时间参数变化后，修改 [README.md](./README.md) 的参数表与本文件时间表，**任务编号与看板 ID 保持不变**，避免进度错位。
