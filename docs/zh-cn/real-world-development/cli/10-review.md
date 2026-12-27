---
title: "第 10 课 - 回顾与后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用的自定义功能和其他资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你已在一条连续的 Tailspin Toys 工作流中使用 GitHub Copilot CLI。你：

- 准备了 Codespace，安装 Copilot CLI，探索了项目，并找到了预置的筛选议题。
- 添加了星级评分，在转发的浏览器中审查结果，并手动合并了第一个拉取请求 (PR)。
- 从筛选议题开始，在 Plan 模式中定义方案，在 Autopilot 模式中构建，并在 Interactive 模式中审查。
- 使用自定义说明指导智能体，然后自定义现有的 `quality-checks` 技能，并用它运行单元测试、lint 和类型检查。
- 添加了 Playwright Model Context Protocol (MCP) 服务器，并在真实浏览器中探索筛选功能。
- 创建并选择了质量保证 (QA) 自定义智能体，以评估需求、覆盖率、技能结果和浏览器证据。
- 审查了完整的筛选更改，并为筛选 PR 授权执行 Agent Merge。
- 探索了用于上下文、模型、共享和可选云委派的斜杠命令。

## 你交付了什么

研讨会包含两个 PR 里程碑，每个里程碑都基于更新后的 `main` 创建了独立分支：

1. **星级评分：** 在游戏卡片上显示现有的 `starRating`，并为未评分状态提供明确回退。
2. **筛选和质量工作流：** 实现筛选，更新说明并将其应用于功能，自定义 `quality-checks` 报告，创建 QA 配置，并包含相关测试。

从规划筛选到创建 PR，你使用了同一个对话和分支。为了精简研讨会，我们将这些工作合并到一个 PR 中。

## 不同类型的验证

你通过多种方式检查代码：自动测试、亲自检查浏览器，以及 Copilot 使用 MCP 在浏览器中探索。`quality-checks` 技能运行了单元测试、lint 和类型检查，并按新的报告格式汇报。QA 将这些结果与需求审查和测试覆盖率一起汇总，然后再创建 PR。

添加的测试应填补真正的缺口；无需新增测试且 QA 运行也正确的情况是可接受的。授权合并前，请审查代码和证据，并在更改后刷新受影响的证据。

## 最佳实践

提供给 Copilot 的上下文和工具会影响它的工作。在本研讨会中，你更新了说明、自定义了技能、创建了 QA 配置，并配置了 MCP 服务器。请在不同对话中复用这些自定义功能，并根据团队需求调整。说明用于设定标准，技能描述可重复任务，自定义智能体定义专业角色，MCP 服务器连接外部工具。请审查实际更改和工具结果，而不仅仅是智能体的摘要。

根据任务匹配**模式和模型**。使用 **Plan** 在构建前思考方案，使用 **Interactive** 在聚焦更改时保持参与，使用 **Autopilot**处理范围明确的任务。例行编辑可选择更快的模型，复杂工作可选择能力更强的模型。

基础设施之外，上下文仍然至关重要。清楚描述你希望构建什么、原因以及实现方式，会显著影响结果。

## 更多探索

你已掌握核心工作流。下面是一些值得了解的其他 CLI 功能：

- `/review`：请代码审查智能体分析更改。
- `/rubber-duck`：讨论问题并获得另一种观点。
- `/fleet`：并行编排独立子任务。
- `/worktree`：隔离独立任务。
- `/delegate`：将任务发送给 Copilot 云智能体。

## 后续步骤

提高任何工具使用能力的最佳方法就是持续使用它！可用于生产代码、兴趣项目、甚至是你构想多年却一直没有开始的应用。与团队分享你的经验，也向他们学习。并且，一如既往地探索文档。

如果希望在终端继续扩展 Tailspin Toys，请继续可选的 [Foundry Backer Concierge 系列][foundry]。要比较其他环境，请探索 [VS Code 研讨会][vscode]、[GitHub Copilot app 研讨会][app]或 [Copilot 云智能体研讨会][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
