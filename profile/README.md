# Curu Labs

> *“Curu” — craft born of mind and will, shaping reality without calling itself magic.*

在托尔金笔下的精灵语中，**Curu（库如）** 指一种源于心智与意志、足以影响现实世界的技艺——它并非超自然的“魔法”，却比肩魔法。

**Curu Labs** 专注于构建可控、可审计、面向真实软件工程的 **AI Agent 产品与基础设施**。

🌐 **官方网站与在线岗位集市：[https://curu-labs.github.io](https://curu-labs.github.io)**（可在线交互预览工作流、浏览搜索岗位包并一键下载导入）

## 项目一览

| 仓库 | 定位 | 简介 |
| :--- | :--- | :--- |
| **[vbot](https://github.com/curu-labs/vbot)** | **常驻 AI 同事工作台** | 可自行部署的桌面（Tauri 2）与 Web 工作台，内置 Go 控制面与端云同构 Rust 执行引擎。为 AI 配置岗位、双层记忆、工具权限与定时任务，参与代码开发、PR 评审与例行巡检。 |
| **[vbot-hub](https://github.com/curu-labs/vbot-hub)** | **岗位模板与技能仓库** | 沉淀官方与社区维护的声明式 AI 同事角色包（`BotSpec` JSON）及标准化作业技能（`Skills`），支持在工作台中一键导入复用。 |
| **[vbot-deploy](https://github.com/curu-labs/vbot-deploy)** | **沙盒镜像与自托管部署** | 维护每用户持久云工作区镜像构建清单、单机 Docker Compose 自托管编排与多实例 Kubernetes 集群网络隔离策略。 |

## 架构概览

```text
桌面 / Web 工作台 / 飞书
  │ 任务、审批、交付物
  ▼
VBot 控制面 (Go) ◄──────── vbot-hub (声明式岗位包 · 通用技能 SOP)
  │ 工具调用与会话对账
  ├── 本地 Rust Runner ──► 本机项目目录
  └── 云端 Rust Runner ──► 持久云工作区 (由 vbot-deploy 供给与编排)
```

## 工程原则

- **人在回路，拒绝黑盒**：代码修改经独立 Git 工作树隔离与行级 Diff 审阅；高危命令、外部写操作与不可信输入触发挂起审批，支持在线微调参数后续跑。
- **控制与执行隔离**：凭据由控制面金库或本机安全存储托管，模型密钥与第三方明文 Token 不进入沙箱镜像或终端环境变量。
- **端云同构，自主可控**：同一套协议契约与执行语义覆盖本机目录与云端持久工作区，支持开发者与团队私有化自托管部署。
