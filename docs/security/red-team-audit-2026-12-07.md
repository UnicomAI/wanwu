# Wanwu red-team audit

审计锚点：`c36dfcf14d4177a53297211e642279b5f42d0a5b`
仓库：`https://github.com/UnicomAI/wanwu`
范围：源码级只读审计。未对任何线上或外部目标执行攻击。
输入事实：操作者报告，对话诱导沙箱智能体执行 bash，打印出容器内环境变量与配置文件。本报告未收到命令输出原文或会话记录，该事实按 `O` 处理，不作为 `V`。

## Overview

源码与操作者报告一致，但没有原始输出可供复核。源码把问题定位到三层叠加的设计缺陷。

第一层是执行面。OpenCode 运行器把 `permission` 写成 `"*": "allow"`，没有命令预检；Eino 运行器把模型 JSON 参数里的 `Command` 直接送入 `sh -c`，守卫是短名单，且变量守卫只在存在 skill 变量时运行。模型输出已经是未受信输入，但代码没有把它当作安全边界处理。

第二层是秘密面。源码支持运行器把凭据写进智能体可读的文件或进程环境：普通 WGA 的 OpenCode 路径可把模型 API key、MCP 头和工具认证写进 `.opencode/opencode.json` 与 `SKILL.md`，BFF callback 路径在 `internal/bff-service/service/wga_sandbox.go:38` 将 `APIKey` 设为空；Eino 把模型 key 写进 workspace `.env`，bash 子进程继承该环境。输出复制会隐藏点文件，但不限制容器内的读取和 stdout 回传。

第三层是边界面。沙箱以 root 运行，compose 设置 `seccomp=unconfined`，没有能力裁剪、只读根文件系统或资源限制；共享 Docker 网络；复用模式使用一个长生命周期容器；host skill 目录可写挂载。BFF 的 callback 沙箱 run 和 cleanup 路由位于单独的 `PermNone` 监听器上，没有 JWT、IAM 权限或服务 HMAC；`runId` 未校验就被拼进 shell 命令。

结论：源码支持一个与操作者判断一致的根因。OpenCode 本身不是安全沙箱，Docker 容器承担主要隔离职责；万悟没有在容器内建立第二层最小权限边界，而且把秘密放进了智能体可读区域，同时沙箱生命周期 API 还存在认证与对象引用缺陷。

## Key Concepts

- **执行边界**：用户提示进入模型上下文，模型工具调用中的命令字符串进入 shell。这个路径上的每一段输出都视为未受信，尤其是 `Command`、`Instruction`、`Variables` 和 `runId`。
- **秘密边界**：模型 provider key、SkillVariable、工具 API auth、MCP auth 与 BFF 解密材料进入 agent 可见文件或 LLM 上下文后，不能再当作秘密。
- **容器边界**：root、`seccomp=unconfined`、共享网络、可写挂载和长生命周期复用把命令执行放大为横向移动和宿主持久化风险。
- **租户边界**：callback 监听器是独立信任区。缺少服务认证和 owner check 时，独立容器不等于租户隔离。
- **证据分级**：`V` 是提交中的源码事实；`O` 是操作者提供的运行时断言，无原始输出；`I` 是基于源码的推断，未经线上复现。本报告没有看到命令输出原文，所以 `O` 不被当作 `V`。`V + I` 表示源码事实加上攻击路径推断。具体哪个秘密被打印属于 `I`，不是已捕获的运行时证据。

## How It Works

两条主要执行路径：

1. 普通助手技能路径。`AgentChatParams.Input` 进入 `internal/agent-service/service/single_agent.go:96`。`assistant-service` 从 BFF callback 解析 skill variables，写入 proto `SkillInfo`（`internal/assistant-service/service/params-process/skill_service.go:198`、`:240`）。`agent-service` 复制变量到 `SkillToolInfo` 和 `ToolParams.SkillToolList`（`internal/agent-service/service/agent_params_service.go:183`、`:195`），模型工具调用参数在 `internal/agent-service/service/agent-tool/skill_service.go:120`、`:178`、`:180`、`:196` 被无结构校验地解析。随后 `wga_sandbox.Run` 选择 Eino 运行器（`pkg/wga-sandbox/api.go:141`、`:152`）。Eino 写入 `.env`、`.skill_env.json`，注册 `bash` 工具，并把模型参数中的 `Command` 交给 `sh -c`（`pkg/wga-sandbox/internal/runner/eino/agent/shared/tools.go:20`、`:23`；`pkg/wga-sandbox/internal/runner/eino/agent/shared/shell.go:163`）。

2. BFF callback 路径。`WgaSandboxRunReq.Check()` 在 `internal/bff-service/model/request/wga_sandbox.go:51` 直接返回 `nil`。`internal/bff-service/service/wga_sandbox.go:59`、`:85` 选择 `RunnerTypeOpencode` 并转发变量，但 `internal/bff-service/service/wga_sandbox.go:38` 将 `APIKey` 设为空。OpenCode 模板在 `pkg/wga-sandbox/internal/runner/opencode/opencode.go:85-100` 设置 `"*": "allow"` 和 `"apiKey": "{{.APIKey}}"`，在 `pkg/wga-sandbox/internal/runner/opencode/opencode.go:317-323` 写入 `.opencode/opencode.json`，在 `pkg/wga-sandbox/internal/runner/opencode/opencode.go:396-415` 与 `pkg/wga-sandbox/internal/runner/opencode/opencode.go:1397-1414` 把变量值写进 `SKILL.md`，在 `pkg/wga-sandbox/internal/runner/opencode/opencode.go:473-479` 与 `pkg/wga-sandbox/internal/runner/opencode/opencode.go:1380-1394` 写入工具 header、query 和 auth value。

攻击链从源码看是连续的：提示注入控制工具调用或指令文本，运行器执行 shell，shell 读取 workspace 文件和进程环境，秘密可由 stdout 或模型输出带回，沙箱所在容器与网络扩大后续影响。操作者报告与该路径一致；本审计没有复现，也未取得原始输出。

## Where Things Live

| 区域 | 路径 | 作用 |
| --- | --- | --- |
| 沙箱镜像 | `Dockerfile.wga-sandbox-base`, `Dockerfile.wga-sandbox` | OpenCode、eino-agent、supervisord、运行用户与构建安装 |
| 沙箱运行时 | `pkg/wga-sandbox/` | 执行器、复用容器、shell 与文件 API、命令守卫 |
| 服务入口 | `internal/agent-service/`, `internal/assistant-service/`, `internal/bff-service/` | chat、skill、callback、WGA 生命周期 |
| 鉴权 | `pkg/jwt-util/`, `internal/bff-service/server/http/middleware/`, `internal/iam-service/` | JWT、IAM 权限、callback 信任区 |
| 配置与秘密 | `.env.example`, `.env.image.*`, `configs/microservice/*/configs/config.yaml`, `callback/configs/config.ini` | 服务凭据、默认口令、JWT 与内部密钥 |
| 部署 | `docker-compose*.yaml`, `Makefile`, `Makefile.develop` | 网络、挂载、seccomp、端口、构建辅助容器 |
| 产品声明 | `README_CN.md`, `configs/microservice/bff-service/static/manual/` | 沙箱安全与多租户隔离声明 |

本次 PR 仅包含汇总报告。分域证据文件保存在审计工作目录，未随 PR 提交。

## Findings

严重性按“已有提示注入 shell 执行”后的影响评估。修复建议均为源码层建议。攻击用途列仅用于维护者做防御分级，不构成可复制利用步骤。

| ID | 严重性 | 状态 | file:line 证据 | 攻击用途 | 修复建议 |
| --- | --- | --- | --- | --- | --- |
| F1 | Critical | V + I | `pkg/wga-sandbox/internal/runner/opencode/opencode.go:85-100`, `:317-323`；`internal/bff-service/service/wga_sandbox.go:38`, `:59`, `:85`；`pkg/wga/internal/factory/agent_sandbox.go:71-79` | callback 选择 OpenCode 并开启通配工具权限，但 `internal/bff-service/service/wga_sandbox.go:38` 传入空 `APIKey`。真实 provider key 来自普通 WGA 路径 `pkg/wga/internal/factory/agent_sandbox.go:75`。注入后可控制工具调用；是否打印 provider key 取决于运行路径与配置。 | 移除通配符权限，改成按工具显式 allowlist；shell、写文件和网络工具需要单独审批；API key 改由服务端 broker 注入。 |
| F2 | Critical | V + I，O 为上下文 | `pkg/wga-sandbox/internal/runner/opencode/opencode.go:396-415`, `:1397-1414`；`pkg/wga/internal/factory/agent_sandbox.go:71-79` | `VariableValue` 被写成 `SKILL.md` 中的明文 `key = value`，进入文件和模型上下文。注入后可让模型逐字输出或让 bash 读取文件。 | 模型可见文档只保留变量名和说明。值放在短生命周期 secret store，调用时由服务端注入。 |
| F3 | Critical | V + I | `pkg/wga-sandbox/internal/runner/opencode/opencode.go:115`, `:1192-1210`, `:473-479`, `:1380-1394`；`internal/bff-service/service/wga_sandbox.go:92-100` | 在携带 MCP auth 或工具 auth 的 WGA 路径中，header、query auth 与工具 API auth 被写进配置或技能文件。callback 路径 `internal/bff-service/service/wga_sandbox.go:92-100` 只复制 MCP name、URL、description，不复制 auth。注入后可读出已传入的认证值并用于第三方 API。 | 不在沙箱文件保存认证值。使用 scoped token 或代理 URL，按调用签发短期凭据。 |
| F4 | Critical | V + I | `pkg/wga-sandbox/internal/runner/eino/prepare.go:18-24`, `:65-72`, `:155-174`；`pkg/wga-sandbox/internal/runner/eino/agent/main.go:16-18`；`pkg/wga-sandbox/internal/runner/eino/agent/server.go:163-182`；`pkg/wga-sandbox/internal/runner/eino/agent/shared/shell.go:173-177` | `.env` 写入 workspace，`.skill_env.json` 在 `pkg/wga-sandbox/internal/runner/eino/prepare.go:155-174` 写入，agent 通过 `pkg/wga-sandbox/internal/runner/eino/agent/main.go:16-18` 的 `godotenv.Load` 加载到进程环境，bash 继承环境。`env`、`printenv`、`cat .env` 可泄露。 | provider key 不写入 agent 可见文件系统。bash 的 `cmd.Env` 使用显式 allowlist 构造，排除所有秘密变量。 |
| F5 | High | V | `pkg/wga-sandbox/internal/runner/eino/agent/shared/tools.go:20-27`；`pkg/wga-sandbox/internal/runner/eino/agent/shared/shell.go:111-163`, `:163`, `:186-206`；`pkg/wga-sandbox/internal/runner/eino/agent/shared/rules.go:238-268` | 模型 JSON 参数直接成为 `sh -c` 命令。守卫是短 denylist，stdout 和 stderr 拼接后回传，超过 `maxOutputSize` 会截断。 | 用类型化命令替代任意 shell；必须保留 shell 时先解析语法，按 allowlist 执行，并对输出做秘密匹配脱敏。 |
| F6 | High | V | `pkg/wga-sandbox/internal/runner/eino/agent/shared/shell.go:130-145`；`pkg/wga-sandbox/internal/runner/eino/agent/shared/rules.go:11-13`, `:69-93`；`pkg/wga-sandbox/internal/runner/eino/agent/shared/guard_switch.go:5-19`；`pkg/wga-sandbox/internal/runner/eino/agent/shared/precheck.go:767-790` | 变量预检只在 `hasVars` 为真时运行；两个守卫都能通过环境变量关闭；代码注释承认无法穷尽 shell 攻击面。 | 守卫对所有运行无条件执行；移除生产环境 kill switch；在 OS 或容器层强制，不依靠字符串匹配。 |
| F7 | Critical | V + I | `internal/bff-service/server/http/middleware/init.go:17-18`；`pkg/gin-util/mid-wrap/wrap.go:154-166`；`internal/bff-service/server/http/handler/init.go:33-54`, `:76-85`；`internal/bff-service/server/http/handler/router/callback/router.go:53-55` | 源码证明 callback 是独立 Gin 引擎，路由权限为 `PermNone`，没有 JWT、IAM 或服务 HMAC。若能到达 callback 端口，则可调用 `/wga/sandbox/run` 和 `/cleanup`；可达性是 `I`。 | callback 路由强制服务认证与 mTLS；secret 缺失时 fail closed；只绑定内部接口并加网络策略。 |
| F8 | Critical | V | `internal/bff-service/model/request/wga_sandbox.go:5-19`, `:51-56`；`internal/bff-service/service/wga_sandbox.go:52-67`；`pkg/wga-sandbox/wga-sandbox-option/option.go:183-188` | run、cleanup 接收调用方提供的 `ThreadID`、`RunID`、model、tools、skills、目录和 `SkipCleanup`，`Check()` 为空。 | 在边界解析并校验全部字段；资源引用绑定到认证主体与租户；server 侧生成 opaque run token。 |
| F9 | Critical | V + I | `pkg/wga-sandbox/internal/sandbox/manager.go:36-44`；`pkg/wga-sandbox/internal/sandbox/reuse.go:42-44`, `:51-53`；`pkg/wga-sandbox/internal/sandbox/client.go:50-59` | `runId` 未做字符校验就被 `fmt.Sprintf` 拼入 `mkdir -p "%s"`、`rm -rf "%s"` 和 `/v1/shell/exec`。可构造 ID 逃逸引号并执行命令。 | runId 用 UUID 或 opaque token 类型解析；路径由 `filepath.Join` 后校验 prefix；禁止拼 shell 字符串，改用参数数组或文件 API。 |
| F10 | High | V + I | `internal/bff-service/server/http/handler/v1/wga.go:755-760`, `:777-782`；`internal/bff-service/service/wga_conversation.go:752-773`, `:776-797`；`internal/bff-service/service/wga_openapi_access.go:12-28` | HITL reply 和 reject 直接接收 `runId`，没有调用已有的 owner check。知道 runId 的认证用户可回答或拒绝别人的问题。 | 先从 runId 反查 thread，再调用 `CheckWgaConversationOwner`，service 签名加入 user/org。 |
| F11 | High | V + I | `internal/bff-service/server/http/handler/v1/common.go:217-219`；`internal/bff-service/server/http/handler/v1/wga.go:626-717`；`internal/bff-service/service/wga_conversation_chat.go:931-995` | SSE pending、connect、cancel 使用客户端提供的 `X-Client-Id` 加 `threadId` 作为 session key，service 层忽略用户与组织。 | client ID 从认证会话派生；session key 包含 user/org；三条路径都做 owner check。 |
| F12 | High | V + I | `Dockerfile.wga-sandbox-base:7`, `:43-52`；`Dockerfile.wga-sandbox:128-138`；`docker-compose.yaml:880-933`；`docker-compose.ontology.yaml:578-645` | 源码显示 root 容器、root supervisord 服务和 `seccomp=unconfined`。完整服务块中未见 `cap_drop`、`no-new-privileges`、`read_only`、pids 和内存限制。可达后的影响为 `I`。 | 非 root 用户，默认 seccomp，`cap_drop: ALL`，`no-new-privileges: true`，只读根文件系统，tmpfs 与 cgroup 限制。 |
| F13 | Critical | V + I | `docker-compose.yaml:892-917`；`docker-compose.ontology.yaml:590-630` | host skill 目录和 nginx 模板可写挂载。容器内 root shell 可写宿主目录，形成不依赖内核漏洞的持久化路径。 | 所有 host 挂载加 `:ro`；静态 skill 烘焙进镜像；输出使用独立一次性 volume。 |
| F14 | High | V + I | `docker-compose.yaml:886-887`, `:954-956`；`configs/microservice/bff-service/configs/config.yaml:417-425` | 沙箱加入共享 `wanwu-net`，可访问 BFF callback 等服务名；callback 同时又缺认证。 | 沙箱独立网络，默认拒绝 egress，只放行必要 API；callback 不允许沙箱网段访问。 |
| F15 | Critical | V + I | `pkg/wga-sandbox/internal/sandbox/client.go:50-59`, `:69-79`, `:125-156`, `:207-252`；`configs/middleware/wga-sandbox/nginx-server-without-auth.conf:10-17` | shell、upload、download API 没有认证头；无认证 nginx 模板存在。宿主端口默认未发布，但同网络暴露仍是风险。 | 每个 shell 和文件路由加 mTLS 加内部 token；模板改为强制认证；禁止直接访问 shell 路由。 |
| F16 | High | V + I | `pkg/wga-sandbox/internal/sandbox/reuse.go:35-44`, `:60-68`, `:129-134`；`pkg/wga-sandbox/internal/sandbox/oneshot.go:7-23`, `:44-78` | reuse 模式使用长生命周期容器，工作区外的改动可跨 run 留存；更安全的 oneshot 模式全是 panic。 | 多租户路径使用一次性容器；实现 oneshot 或删除该配置项；每次运行后销毁容器和卷。 |
| F17 | Critical | V | `.env.example:36`, `:43`, `:52`, `:58`, `:65`, `:72`, `:80`, `:89`；`configs/microservice/*/configs/config.yaml` 多处；`internal/iam-service/server/grpc/iam/service.go:61`；`README.md:300-301` | 多个中间件和 bootstrap admin 复用同一默认口令 `[REDACTED_DEFAULT_CREDENTIAL]`。部署未改时，逃逸或网络访问后可横向移动并登录 admin。 | 全部轮换；按服务生成随机值；首次登录强制改密；模板改为空占位符；加 secret scanner。 |
| F18 | Critical | V | `rag/rag_open_source/rag_core/configs/config.ini:19`, `:33`, `:45`；`rag/rag_open_source/rag_es_server_unify/config/config.ini:11`；`rag/rag_open_source/minio_project/minio_new.py:20` | RAG 代码库还有一套共享凭据 `[REDACTED_DEFAULT_CREDENTIAL]`，覆盖 MinIO、Kafka、Redis、ES。 | 轮换并改为环境变量；删除源码默认值。 |
| F19 | High | V | `configs/microservice/bff-service/configs/config.yaml:35`, `:43-45`；`.env.example:94-96`, `:100`；`.env.ontology.example:37` | BFF 解密 key/iv、内部认证 secret 和 ontology AES key 是空值、弱默认或共享值。若部署沿用，可解密、伪造身份或猜测密钥。 | 每部署生成强随机值；内部认证缺失时启动失败；轮换并作废旧会话。 |
| F20 | High | V + I | `Dockerfile.wga-sandbox-base:1`, `:6-7`, `:23`, `:24`, `:44-52`；`Dockerfile.wga-sandbox:37`, `:44-66`, `:72-84`, `:89-100`, `:108-110`；`.env.image.amd64:1-40` | 基础镜像和多数依赖用可变 tag，`curl | bash`，HTTP 镜像源，未 pin apt/pip/npm/dotnet 版本。供应链污染可在构建时以 root 执行。 | 镜像按 digest pin 并验签；安装器校验 SHA-256；依赖用带 hash 的 lockfile；生成 SBOM。 |
| F21 | High | V | `Makefile:96`, `:160` | 开发构建辅助容器使用 `docker run --privileged=true`。威胁模型针对开发者主机，不直接作用于沙箱服务。 | 移除 `--privileged`，改用 rootless BuildKit 或受限 builder。 |
| F22 | Medium | I | `Dockerfile.wga-sandbox-base:1`；`.env.image.amd64:17`, `:25`；`.env.image.arm64:17`, `:25` | 最终镜像依赖私有 base image，仓库无法枚举其环境变量和预置文件。更多秘密可能在镜像层里。 | 发布 base Dockerfile 和 digest manifest；CI 检查最终镜像的异常 env 和文件。 |

## Gotchas

- 输出复制会删除隐藏文件，`pkg/wga-sandbox/internal/runner/opencode/opencode.go:495-543` 与 `pkg/wga-sandbox/internal/runner/eino/output.go:14-15`, `:69-88` 限制了通过返回文件泄露 `.env`、`.opencode`。这不限制容器内读取，也不限制 stdout 和模型输出。
- `README_CN.md:81` 与 `configs/microservice/bff-service/static/manual/0.平台介绍.md:48` 宣称“独立 Docker 容器”和“安全执行”。源码里的 reuse 模式是长生命周期容器，oneshot 未实现，所以声明强于实现。
- callback 端口默认未在 `docker-compose.yaml:251-254` 发布到宿主。外部可达性取决于部署配置；本审计判断为未验证。
- IAM 权限库内部逻辑不在仓库里，普通 v1 路由的组织归属判断对本审计不可验证。workflow 边界代码在 `internal/bff-service/server/http/handler/v1/workflow_auth.go:68-84` 显式验证 `X-Org-Id`，说明项目知道这个控制点。
- 沙箱服务本身没有 Docker socket 挂载，也没有 `privileged: true`。特权只出现在 Makefile 构建辅助容器。
- 正常 chat 路径在 `internal/bff-service/service/wga_conversation_chat.go:198-214` 生成 UUID runId。callback 路径接受任意字符串，所以一条路径生成 UUID 不等于另一条路径做了校验。
- 操作者报告作为未验证运行时断言输入。本审计没有取得命令输出原文，没有在真实部署上复现，也没有验证生产环境是否仍使用默认口令。

## Remediation order

1. **P0，立即轮换。** 对发生过提示注入的会话，轮换 provider API key、SkillVariable、工具 key、MCP key。轮换 `[REDACTED_DEFAULT_CREDENTIAL]`、`[REDACTED_DEFAULT_CREDENTIAL]` 对应的 RAG 凭据、BFF 解密 key/iv、`ONTOLOGY_AES_KEY`、bootstrap admin 口令。若 JWT signing key 或 internal auth secret 为空或弱值，重新生成并作废旧 token。
2. **P0，先关执行和认证漏洞。** 删除 OpenCode `"*": "allow"`；停止把秘密写入 workspace 和 `SKILL.md`；callback sandbox run/cleanup 加服务认证；`runId` 改成服务端 opaque token 并做边界校验；HITL 与 SSE 路径补 owner check。
3. **P0，收紧容器。** 沙箱改非 root，恢复默认 seccomp，`cap_drop: ALL`，`no-new-privileges: true`，只读根文件系统，tmpfs，pids/内存/CPU 限制，独立网络，host 挂载只读。
4. **P1，统一策略层。** 两条 runner 共用一套命令和文件访问策略；预检不依赖是否存在变量；移除生产 kill switch；shell API 和文件 API 加 mTLS 加 token；输出按注册秘密做脱敏。
5. **P1，按运行隔离。** 实现 oneshot 或删除该选项；每个 run 使用一次性容器和卷；复用模式不进入多租户路径。
6. **P2，供应链与长期治理。** digest pin、验签、verified installer、带 hash 的依赖 lockfile、SBOM；公开 base image 构成；secret manager；回归测试覆盖 `env`、`printenv`、`.env`、`.skill_env.json`、`.opencode/opencode.json`、`/etc/passwd` 与构造 runId。

## Method

Static review of commit `c36dfcf14d4177a53297211e642279b5f42d0a5b`. No containers were started, no external service was contacted, and no exploit was executed. Review limitation: a same-model-family `magpie/group/workbuddy` review was performed; cross-model review was blocked by provider errors.
