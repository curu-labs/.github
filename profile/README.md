# Curu Labs

> *“Curu” — craft born of mind and will, shaping reality without calling itself magic.*

在托尔金笔下的精灵语中，**Curu（库如）** 指一种源于心智与意志、足以影响现实世界的技艺——它并非超自然的“魔法”，却比肩魔法。

**Curu Labs** 专注于构建可控、可审计、面向真实办公协同与软件工程的 **AI Agent 产品矩阵与基础设施**——从 7×24 常驻轻办公云电脑的 AI 同事工作台，到依托既有 K8s Coder 工作区的云端自主编程引擎，再到开发者手边的实时 CLI / IDE 编程副驾。

🌐 **官方门户与在线集市：[https://curu-labs.github.io](https://curu-labs.github.io)**

## 产品与仓库矩阵

| 项目 / 仓库 | 定位 | 状态 | 简介 |
| :--- | :--- | :---: | :--- |
| **[vbot](https://github.com/curu-labs/vbot)** | **7×24 轻办公云电脑与团队工作台** | 🟢 已上线 | 可自托管的桌面（Tauri 2）与 Web 工作台。每位用户配备专属持久化轻办公云电脑（文档、浏览器接管、飞书与外部系统协同），并可将研发任务一键派发至 `vcoder-cloud`。 |
| **[vcoder-cloud](https://github.com/curu-labs/vcoder-cloud)** | **基于 K8s Coder 的云端编程控制面** | 🟢 已上线 | 复用成熟 Go SWE Agent Core 与权威 Rust `vcoder-runner` 执行引擎，按需唤醒开发者常驻 K8s Coder 工作区，在物理锁定的独立 Git Worktree 内完成编码、单测与 PR 提审，支持一键跳转 Coder Web IDE / VS Code。 |
| **`vcoder`** | **终端 CLI 与 IDE 自主编程副驾** | ⏳ 即将迁入 | 运行于终端（CLI）与 VSCode 内的实时工程 Agent。具备全库检索、Plan-First 规划、行级 Diff 审查、检查点一键回退与原生 MCP 扩展。 |
| **[vbot-hub](https://github.com/curu-labs/vbot-hub)** | **声明式岗位包与技能集市** | 🟢 已上线 | 沉淀官方与社区维护的 `vcoderbot.grok/1` 角色模板与标准化 `Skills` SOP，支持工作台一键导入复用。 |
| **[vbot-deploy](https://github.com/curu-labs/vbot-deploy)** | **双层云工作区镜像与集群编排** | 🟢 已上线 | 维护 K8s Coder `coder_script` 自启动模块、每用户轻办公持久云电脑镜像、Docker Compose 编排与 Kubernetes 沙箱隔离清单。 |
| **`vcoder-plugins` / `obsidian-vcoder` / `releases`** | **扩展插件与全平台发行源** | ⏳ 规划迁入 | 官方扩展插件集、Obsidian 协同编程插件，以及跨平台签名二进制与一键安装脚本分发源。 |

## 工程原则

- **场景分治，环境各归其位**：日常办公运行在轻量持久化办公云电脑（秒级唤醒、保留文档与浏览器登录态）；重度编译编码直接复用开发者在 K8s Coder 中已配好全套工具链的常驻工作区，并通过独立 Git Worktree 与主开发目录物理隔离。
- **人在回路，拒绝黑盒**：代码修改经独立 Git 工作树做行级 Diff 审阅；高危命令、外部写操作与不可信输入触发零协程挂起审批，支持在线微调参数后续跑。
- **控制与执行隔离**：个人 Coder 令牌、模型密钥与第三方凭据统一由控制面金库（AES-256-GCM）托管，明文凭据绝不进入沙箱镜像或终端环境变量。
