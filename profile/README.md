# Curu Labs

> *“Curu” — craft born of mind and will, shaping reality without calling itself magic.*

在托尔金笔下的精灵语中，**Curu（库如）** 指一种源于心智与意志、足以影响现实世界的技艺——它并非超自然的“魔法”，却比肩魔法。

**Curu Labs** 专注于构建可控、可审计、面向真实软件工程的 **AI Agent 产品与基础设施**：从开发者手边的实时编程副驾，到 7×24 常驻值守的 AI 同事工作台。

## 产品与生态

| 项目 | 定位 | 简介 |
| :--- | :--- | :--- |
| **[VBot](https://github.com/curu-labs/vbot)** | **常驻 AI 同事工作台** | 可自行部署的桌面（Tauri 2）与 Web 工作台，内置 Go 控制面与端云同构 Rust 执行引擎。为 AI 配置岗位、记忆、工具权限与定时任务，参与代码开发、PR 评审与例行巡检。 |
| **VCoder** · [安装与发行版](https://github.com/curu-labs/releases) | **本地自主编程 Agent** | 运行于终端（CLI）与 VSCode 内的工程副驾。支持全库检索、Plan-First 规划、行级 Diff 审查、会话回退与原生 MCP 扩展，提供键盘流与 IDE 一致的结对体验。 |
| **[Maiar](https://github.com/curu-labs/maiar)** | **岗位模板、技能与插件集** | *Maiar（迈雅）：协助塑造世界的专职存在。* 汇集官方与社区维护的声明式 AI 同事岗位包（`BotSpec`）、可复用 Agent Skills 与扩展插件。 |
| **[Arda](https://github.com/curu-labs/arda)** | **云工作区镜像与部署底座** | *Arda（阿尔达）：承载万物的世界。* 提供预置研发工具链的持久云工作区沙盒镜像（`ghcr.io/curu-labs/arda`）及 Docker Compose / Kubernetes 自托管编排。 |

## 协同全景

```text
开发者与团队
  ├── 实时结对 (In-Loop) ────► VCoder (CLI / VSCode) ──────► 本机项目目录
  │
  ├── 长期值守 (Autonomous) ─► VBot (桌面 / Web / 飞书)
  │                              ├── 本地 Rust Runner ─────► 本机项目目录
  │                              └── 云端 Rust Runner ─────► Arda 持久云工作区
  │
  └── 共享能力生态 ──────────► Maiar (岗位模板 · Skills · 插件)
```

## 工程原则

- **人在回路，拒绝黑盒**：代码修改经独立 Git 工作树隔离与行级 Diff 审阅；高危命令、外部写操作与不可信输入触发挂起审批，支持在线微调参数后续跑。
- **控制与执行隔离**：凭据由控制面金库或本机安全存储托管，模型密钥与第三方明文 Token 不进入沙箱镜像或终端环境变量。
- **端云同构，自主可控**：同一套协议契约与执行语义覆盖本机目录与云端持久工作区，支持开发者与团队私有化自托管部署。

## 快速开始

- **部署与试用 VBot 工作台**：查看 [curu-labs/vbot](https://github.com/curu-labs/vbot) 快速上手指南
- **获取 VCoder CLI 与客户端安装包**：前往 [curu-labs/releases](https://github.com/curu-labs/releases)
- **探索或贡献岗位包与技能**：访问 [curu-labs/maiar](https://github.com/curu-labs/maiar)
