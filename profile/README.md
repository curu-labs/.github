# Curu Labs

> *“Curu” — craft born of mind and will, shaping reality without calling itself magic.*

在托尔金笔下的精灵语中，**Curu（库如）** 指一种源于心智与意志、足以影响现实世界的技艺——它并非超自然的“魔法”，却比肩魔法。

**Curu Labs** 专注于构建可控、可审计、面向真实软件工程的 **AI Agent 产品矩阵与基础设施**——从开发者手边的实时自主编程副驾，到 7×24 常驻值守的 AI 同事工作台。

🌐 **官方门户与在线集市：[https://curu-labs.github.io](https://curu-labs.github.io)**

## 产品与仓库矩阵

| 项目 / 仓库 | 定位 | 状态 | 简介 |
| :--- | :--- | :---: | :--- |
| **[vbot](https://github.com/curu-labs/vbot)** | **7×24 常驻 AI 同事工作台** | 🟢 已上线 | 可自行部署的桌面（Tauri 2）与 Web 工作台，内置无状态 Go 控制面与端云同构 Rust 执行引擎。支持岗位配置、双层记忆、工具审批与周期巡检。 |
| **`vcoder`** | **终端 CLI 与 IDE 自主编程副驾** | ⏳ 即将迁入 | 运行于终端（CLI）与 VSCode 内的实时工程 Agent。具备全库检索、Plan-First 规划、行级 Diff 审查、检查点一键回退与原生 MCP 扩展。 |
| **[vbot-hub](https://github.com/curu-labs/vbot-hub)** | **声明式岗位包与技能集市** | 🟢 已上线 | 沉淀官方与社区维护的 `vcoderbot.grok/1` 角色模板与标准化 `Skills` SOP，支持工作台一键导入复用。 |
| **[vbot-deploy](https://github.com/curu-labs/vbot-deploy)** | **持久云沙盒与自托管编排** | 🟢 已上线 | 维护每用户持久云工作区镜像、单机 Docker Compose 自托管编排与 Kubernetes 沙箱网络隔离清单。 |
| **`vcoder-plugins` / `obsidian-vcoder` / `releases`** | **扩展插件与全平台发行源** | ⏳ 规划迁入 | 官方扩展插件集、Obsidian 协同编程插件，以及跨平台签名二进制与一键安装脚本分发源。 |

## 工程原则

- **人在回路，拒绝黑盒**：代码修改经独立 Git 工作树或待审变更池做行级 Diff 审阅；高危命令、外部写操作与不可信输入触发挂起审批，支持在线微调参数后续跑。
- **控制与执行隔离**：凭据由控制面金库或本机安全存储托管，模型密钥与第三方明文 Token 不进入沙箱镜像或终端环境变量。
- **端云同构，自主可控**：同一套协议契约与执行语义覆盖本机目录与云端持久工作区，支持开发者与团队私有化自托管部署。
