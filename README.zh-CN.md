# Kang — Kang 开源 AI 体系

[English](README.md) | 简体中文

我在构建面向企业 AI 转型、Agent 协作和 AI 原生产品交付的证据驱动系统。

## 这套工作背后的一个问题

> 怎样把模糊、复杂的企业工作，转化成可验证、可治理、可恢复，而且真正能够投入使用的 AI 系统？

模型很少是难点。难点在于：某一份状态归谁所有，什么才算任务真正完成的证据，交接被打断时会发生什么，以及哪些决定仍然必须由人来做。模糊的工作必须先变成一份显式的契约，才谈得上把自动化交给它。

下面所有内容，就是我分块推进这个问题的结果：诊断业务、定义契约、构建并协同 Agent、审计产出。每个项目都是独立仓库，有自己的 README、自己的范围，也有自己的局限。

## 体系全貌

```text
企业问题
        ↓
企业 AI 诊断
        ↓
产品架构
流程治理
        ↓
Agent 数字员工团队
Agent 协作
前端标准
        ↓
B2B 体验审计
产品验收审计
        ↓
README / PPT / 报告
```

> 这是一张生态地图，不是严格的运行时流水线。各阶段描述的是项目所处的工作位置，而不是强制的执行顺序。

## 1. 企业 AI 转型

在自动化任何环节之前，先弄清业务真实如何运转。

| 项目 | 作用 |
| --- | --- |
| [enterprise-ai-diagnostic-skills](https://github.com/KanG-ciyuan/enterprise-ai-diagnostic-skills) | 证据门驱动的企业 AI 流程诊断 Skill 链 —— 从管理层访谈、流程映射，到材料分析、诊断结论与影子试点。 |
| [kang-product-architect](https://github.com/KanG-ciyuan/kang-product-architect) | 在动手实现之前，定义入口、角色、权限、模块边界、状态归属、交接与完成标准。 |
| [kang-enterprise-process-reviewer](https://github.com/KanG-ciyuan/kang-enterprise-process-reviewer) | 审查业务流程中的责任划分、证据、交接、例外、授权与人工决策门。 |
| [crm-project-review-assistant](https://github.com/KanG-ciyuan/crm-project-review-assistant) | 浏览器端复核助手：把原始的 CRM 项目 Excel 导出转成可审计的问题清单与运营复核报告，全部在客户端解析。 |

## 2. Agent 工程基础设施

其余工作赖以运行的基础设施：角色协同、Agent 之间的交接契约，以及 Skill 生命周期。

| 项目 | 作用 |
| --- | --- |
| [kang-agent-workforce](https://github.com/KanG-ciyuan/kang-agent-workforce) | 编排型 Skill：协调四个产品研发方向的专家 Skill，包含显式的角色委派、交接契约与复核关卡。 |
| [kang-agent-collab](https://github.com/KanG-ciyuan/kang-agent-collab) | 轻量、与具体 Agent 无关（agent-agnostic）的交接协议，面向 AI 编码 Agent，基于 Git 与共享项目记忆。 |
| [kang-meta-skill](https://github.com/KanG-ciyuan/kang-meta-skill) | 通过受治理的 Skill 工程流程，研究、创建、评估并发布可复用的 Agent Skill。 |

**旗舰基础设施项目：** `kang-agent-collab`。这个标签描述的是它在架构中的位置 —— 整个体系交接工作所依赖的状态转移契约由它承载 —— 而不是它的受欢迎程度。它是一个基于文件的协议与 Skill，刻意不做编排器，也不做服务。

## 3. AI 产品交付与质量

判断一个已经做出来的东西是否真的可交付：相关的标准与独立审计。

| 项目 | 作用 |
| --- | --- |
| [kang-frontend-standard](https://github.com/KanG-ciyuan/kang-frontend-standard) | 面向 AI 编码 Agent 的通用前端设计与交付标准。 |
| [kang-b2b-ux-auditor](https://github.com/KanG-ciyuan/kang-b2b-ux-auditor) | B2B 与 SaaS 体验审计 Skill —— 任务理解、角色导航、状态反馈与恢复。 |
| [kang-product-acceptance-auditor](https://github.com/KanG-ciyuan/kang-product-acceptance-auditor) | 独立的产品验收 Skill —— 基于已确认的真实用户场景，核验任务、权限、交接、恢复与发布阻塞项。 |
| [kang-ppt-skill](https://github.com/KanG-ciyuan/kang-ppt-skill) | 面向 AI Agent 的演示文稿质量标准 —— 在生成 PPTX 之前先确定叙事与视觉方向。 |
| [kang-github-readme](https://github.com/KanG-ciyuan/kang-github-readme) | 创建、审计并有选择地改进具体仓库的 GitHub README，采用 preview-first、证据感知的范围控制。 |

## 4. 早期工作与方法论

早期实验与方法论，它们帮助塑造了当前的体系。

| 项目 | 作用 |
| --- | --- |
| [ai-agent-rules](https://github.com/KanG-ciyuan/ai-agent-rules) | 面向 AI Agent 的执行规范，围绕五阶段确认流水线，目标是减少理解偏差与返工。 |
| [workflow-five-steps](https://github.com/KanG-ciyuan/workflow-five-steps) | 用于设计 AI 工作流的五步法，适用于 Coze、n8n、Dify 等平台。 |
| [renovation-agent](https://github.com/KanG-ciyuan/renovation-agent) | 零依赖的 Node.js demo：把一段自由文本的装修咨询转成结构化销售线索，可选接入 Coze 与飞书 Webhook。 |

## 这个页面是什么

这是账号的 profile 仓库。它只包含本 `README.md`、对应的简体中文版 `README.zh-CN.md`，没有别的东西 —— 没有源码、没有构建、没有测试套件、没有 CI、也没有版本号。软件都在上面那 15 个项目仓库里；要运行、阅读或审计其中任何一个，请点进对应链接。

## 证据与边界

- `VERIFIED` —— 本页 15 个项目链接全部指向公开仓库。每个链接都用 `gh repo view KanG-ciyuan/<repo> --json name,visibility` 单独检查，并用 `gh api repos/KanG-ciyuan/<repo>` 复核。
- `VERIFIED` —— 上列 15 个项目均采用 MIT 许可证。本 profile 仓库不是：它没有 `LICENSE` 文件，也不对其声明任何许可证。
- `HISTORICAL` —— `ai-agent-rules` 与 `workflow-five-steps` 是账号中最早的两个项目（最后推送时间为 2026-06-23 与 2026-06-26，而当前这些 Skill 为 2026-09-14）。它们被保留为方法论演进的一部分，而不是仍在积极开发的产品。
- `TO_VERIFY` —— 上述描述是对各项目自身范围说明的概括。行为层面的结论、测试结果与局限，属于各项目自己的仓库与证据章节，本页不重新验证。
- `TO_VERIFY` —— `renovation-agent` 是本地 demo，不是已部署系统：没有鉴权，也没有测试套件；它的 Coze 回复链路已接好但从未被演示过，飞书 Webhook 推送也未被观察到成功。
- 本页不对采用度、使用量、受欢迎程度或社区做任何声明。项目按其在工作中承担的角色排列，这是编辑性的位置安排，不是经过测量的排名 —— 第 2 节里的旗舰标签同样如此。
- 本页不发布网站、联系地址或所在地。

## 开源许可证

本 profile 仓库没有 `LICENSE` 文件，因此不对其声明任何许可证。上列每个项目分别授权，且全部 15 个均采用 MIT 许可证。

---

> I care less about making agents look autonomous, and more about making their work **recoverable, verifiable, and useful**.

> 比起让 Agent 看起来更自主，我更在意让它们的工作**可恢复、可验证、真正有用**。
