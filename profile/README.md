# Curu Labs

> *“Curu” — craft born of mind and will, shaping reality without calling itself magic.*

在托尔金笔下的精灵语中，**Curu（库如）** 指一种源于心智与意志、足以影响现实世界的技艺——它并非超自然的“魔法”，却比肩魔法。

**Curu Labs** 专注于构建可控、可审计、面向真实办公协同与软件工程的 **AI Agent 产品矩阵与基础设施**——从 7×24 常驻轻办公云电脑的 AI 同事工作台，到依托既有 K8s Coder 工作区的云端自主编程引擎，再到开发者手边的实时 CLI / IDE 编程副驾。

🌐 **官方门户与在线集市：[https://curu-labs.github.io](https://curu-labs.github.io)**

## 产品与仓库矩阵

| 项目 / 仓库 | 定位 | 状态 | 简介 |
| :--- | :--- | :---: | :--- |
| **[vbot-app](https://github.com/curu-labs/vbot-app)** | **VBot 跨平台桌面工作台客户端** | 🟢 已上线 | 基于 Tauri 2 + React 19 + 内嵌本地 Rust `vcoder-runner` 的原生桌面工作台，汇聚 AI 同事花名册、全局审批收件箱、交付物视图与云桌面人工接管。 |
| **[vbot-controld](https://github.com/curu-labs/vbot-controld)** | **7×24 轻办公 AI 同事纯 Go 控制面** | 🟢 已上线 | 100% 纯 Go 无状态办公协同控制面（`bot-controld`）及云电脑伴生守护（`provisionerd`、`vm-browserd`），负责记忆、定时自唤醒、飞书协同、AES-256-GCM 凭据金库与持久轻办公云电脑调度。 |
| **[vcoder-cloud](https://github.com/curu-labs/vcoder-cloud)** | **基于 K8s Coder 的云端编程控制面** | 🟢 已上线 | Go SWE 控制面（`vcoder-cloudd`），按需唤醒开发者常驻 K8s Coder 工作区，在物理锁定的独立 Git Worktree 内完成编码、单测与 PR 提审，支持一键跳转 Coder Web IDE / VS Code。 |
| **[agent-core](https://github.com/curu-labs/agent-core)** | **共享 Agent 内核与 Rust 执行引擎** | 🟢 已上线 | `vbot-controld` 与 `vcoder-cloud` 共用的 Go Agent Loop 内核（办公 / 编程两种场景）、同构 Rust `vcoder-runner` 执行器与 `agent-rpc` 协议契约；一个 Tag 同时发布 Go 模块、Rust crate 与 Runner 预编译二进制。 |
| **[vbot-hub](https://github.com/curu-labs/vbot-hub)** | **声明式岗位包、技能与 MCP 集市** | 🟢 已上线 | 沉淀官方与社区维护的 `vcoderbot.grok/1` 角色模板（8 款）、标准化 `Skills` SOP（9 篇）与预置 `MCP` 应用目录 JSON（9 款），支持工作台与控制面一键同步复用。 |
| **[vbot-deploy](https://github.com/curu-labs/vbot-deploy)** | **双层云工作区镜像与集群编排** | 🟢 已上线 | 维护 K8s Coder `coder_script` 自启动模块、纯化控制面与每用户轻办公云电脑镜像、Docker Compose 编排及 Kubernetes 沙箱隔离清单。 |
| **`vcoder`** | **终端 CLI 与 IDE 自主编程副驾** | ⏳ 即将迁入 | 运行于终端（CLI）与 VSCode 内的实时工程 Agent。具备全库检索、Plan-First 规划、行级 Diff 审查、检查点一键回退与原生 MCP 扩展。 |
| **`vcoder-plugins` / `obsidian-vcoder` / `releases`** | **扩展插件与全平台发行源** | ⏳ 规划迁入 | 官方扩展插件集、Obsidian 协同编程插件，以及跨平台签名二进制与一键安装脚本分发源。 |

## 工程原则

- **场景分治，环境各归其位**：日常办公运行在轻量持久化办公云电脑（秒级唤醒、保留文档与浏览器登录态）；重度编译编码直接复用开发者在 K8s Coder 中已配好全套工具链的常驻工作区，并通过独立 Git Worktree 与主开发目录物理隔离。
- **人在回路，拒绝黑盒**：代码修改经独立 Git 工作树做行级 Diff 审阅；高危命令、外部写操作与不可信输入触发零协程挂起审批，支持在线微调参数后续跑。
- **控制与执行隔离**：个人 Coder 令牌、模型密钥与第三方凭据统一由控制面金库（AES-256-GCM）托管，明文凭据绝不进入沙箱镜像或终端环境变量。
