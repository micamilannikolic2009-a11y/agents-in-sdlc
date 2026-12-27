---
title: "第 8 课 - 创建并合并功能 PR"
description: "一起审查筛选、说明、技能更新、QA 配置和测试，然后创建 PR 并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

筛选实现、说明更新、技能更新、质量保证 (QA) 配置和测试都已保存在同一个分支上。现在一起审查这些更改并创建拉取请求。星级评分的拉取请求 (PR) 由你亲自合并；这次将允许 **Agent Merge** 管理流程。

> [!NOTE]
> 通常应将功能、说明更新、技能更新和 QA 智能体拆分为几个独立 PR。为了精简研讨会，你已将完整的筛选和质量工作流集中在同一个对话和分支中，所有工作都进入这个 PR。

在本课中，你将：

- 了解 Agent Merge 及其如何自动化合并生命周期。
- 检查完整的功能更改和验证证据。
- 创建筛选 PR。
- 仅在审查后启用 Agent Merge，并确认 PR 已合并。

## 场景

在整个筛选工作流中，你已使用 Copilot 规划、实现和验证功能。现在，Tailspin Toys 希望自动化剩余的 PR 工作，同时由开发人员控制合并授权。

## Agent Merge 简介

**Agent Merge** 会自动化完成合并拉取请求所需的剩余工作。启用后，Copilot 会处理阻塞 PR 的问题，包括修复失败的持续集成 (CI) 检查、响应审查评论，以及在必要时变基，然后在存储库允许时启用 GitHub 自动合并。

此前你会亲自选择 **Merge pull request**。Agent Merge 可以承担这一责任。启用 Agent Merge 前，请审查工作并确认它已准备就绪。

## 使用 Agent Merge 管理 PR

所有代码都已创建，下面一起审查、创建 PR，并让 Agent Merge 管理剩余流程。

1. 返回 Codespace。
2. 输入 `/agent`打开智能体对话框。
3. 从选项列表中选择 **Default**，然后按 <kbd>Enter</kbd>。
4. 使用 `/pr create`创建新 PR。
5. 使用 `/pr agentmerge`激活 agent merge。
6. Copilot 会监控 PR 上的持续集成流程。一切成功后，它会执行合并。
7. 确认看到类似于 “PR #14 was squash-merged successfully.” 的 Copilot 消息。

> [!IMPORTANT]
> Agent Merge 不会绕过必需审批、分支保护、合并队列、存储库设置或权限。若操作受阻，请阅读报告原因，并在存储库允许时手动完成已审查的合并。

## 总结与后续步骤

你已自动化开发流程中的多个环节，包括生成代码、测试和验证代码，以及拉取请求流程。你：

- 了解了 Agent Merge及其如何自动化合并生命周期。
- 棃查了完整功能更改和验证证据。
- 创建了筛选 PR。
- 仅在审查后启用 Agent Merge，并确认 PR 已合并。

接下来，你将[探索其他实用的 Copilot CLI 斜杠命令][next-lesson]，包括上下文、模型、共享和可选云委派。

## 资源

- [使用 Copilot CLI 管理拉取请求][manage-prs]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
