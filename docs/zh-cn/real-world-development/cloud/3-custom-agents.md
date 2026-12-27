---
title: "练习 3 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

[GitHub Copilot 中的自定义智能体][custom-agents-concept]允许你创建专门针对开发工作流中特定任务或领域的 AI 助手。通过在存储库的 `.github/agents`文件夹中定义智能体 Markdown 文件，可以向 Copilot 提供聚焦说明、最佳实践、编码模式和领域知识，引导它更有效地执行特定类型的工作。团队可将专业经验编入可复用智能体，例如强制遵循 [WCAG][wcag]合规性的无障碍智能体、遵循安全编码实践的安全智能体，或维护一致测试模式的测试智能体。

自定义智能体由项目的 `.github/agents`文件夹中或全局 `~/.copilot/agents`中的 Markdown 文件定义。每个文件都有包含至少 `name`和 `description`的 YAML frontmatter，后面是定义智能体行为、专长和说明的 Markdown 提示。

### 自定义智能体与智能体技能的比较

自定义智能体和[智能体技能][agent-skills-concept]之间存在一定重叠。两者主要都使用 Markdown 文件定义，并告诉 AI 如何执行操作。最清晰的区分方式是：**自定义智能体是工作者，技能是工具**。

自定义智能体拥有自己的上下文窗口，能够编排技能（甚至其他智能体）来完成工作。在本实验中，无障碍自定义智能体会根据无障碍指南审查并更新网站；执行此任务时，它可能调用拉取请求工作流技能或运行测试的技能。

> [!NOTE]
> 编写自定义智能体没有唯一“正确”方式。与 AI 相关的一切一样，应通过测试和迭代找到适合环境和场景的方法。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

你将探索以下内容：

- 如何定义自定义智能体。
- 如何将任务分配给自定义智能体。

## 场景

Tailspin Toys 致力于确保其众筹平台对所有用户都可访问，无论用户的视觉能力或偏好如何。最近的反馈表明，一些用户发现当前深色主题中文本和背景之间的对比度不足，因而难以阅读。为解决这一无障碍问题，设计团队要求实现可开关的高对比度模式。

由于无障碍至关重要，你希望尽快实现。下面使用自定义智能体生成相应功能。

## 审查无障碍自定义智能体

无障碍自定义智能体已为你创建。审查其内容，以了解它如何指导 Copilot。

返回 Codespace，然后审查无障碍自定义智能体文件：

1. 打开 `.github/agents/accessibility.md`。
2. 留意其中包含 `name`和 `description`字段的 YAML frontmatter。

> [!CAUTION]
> 自定义智能体的 frontmatter 中必须包含 `name`和 `description`。

3. 接着浏览并审查以下部分：
   - 为无障碍网站生成代码时的核心职责。
   - 无障碍最佳实践。
   - HTML、CSS 和 JavaScript 示例。
   - 常见陷阱和错误列表。

## 创建并分配议题

任务控制台是管理环境中所有智能体的中心位置。你可以将任务分配给 Copilot 云智能体、监控任务，甚至在执行过程中重定向并提供更多指导。下面先分配创建高对比度模式的任务。

1. 打开存储库。
2. 选择议题标签。
3. 选择 **New issue**打开新议题对话框。
4. 选择 **Blank issue**创建空白议题。
5. 标题设为 `Add high contrast mode to website`。
6. 描述设为：

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

7. 选择 **Create**创建议题。
8. 在右侧选择 **Assign to Copilot**打开分配对话框。
9. 从自定义智能体列表中选择 **Accessibility agent**。

    ![Screenshot of cloud agent assignment, with custom agent and accessibility highlighted](../../../_images/ex5-select-custom-agent.png)

10. 选择 **Assign**。
11. Copilot 开始在后台处理任务！

## 总结与后续步骤

本课探索了 GitHub Copilot 中的[自定义智能体][custom-agents]：它们是针对特定任务和领域量身定制的专业 AI 助手。通过自定义智能体，可以将团队的专业经验和标准编入可复用智能体，引导 Copilot 更有效地执行特定类型的工作。

你探索了以下概念：

- 自定义智能体如何定义。
- 如何将任务分配给自定义智能体。

Copilot 正在实现高对比度模式，下面可以关注[如何从任务控制台监控和指导智能体会话][next-lesson]。

## 资源

- [关于自定义智能体][custom-agents]
- [在组织中准备使用自定义智能体][org-custom-agents]
- [在企业中准备使用自定义智能体][enterprise-custom-agents]

---

| [← 上一课：GitHub Copilot 云智能体][previous-lesson] | [下一课：监控和管理智能体 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
