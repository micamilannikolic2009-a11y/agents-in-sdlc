---
title: "练习 4 - 自定义智能体"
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

## 场景

Tailspin Toys 致力于确保其众筹平台对所有用户都可访问，无论用户的视觉能力或偏好如何。最近的反馈表明，一些用户发现当前深色主题中文本和背景之间的对比度不足，因而难以阅读。为解决这一无障碍问题，设计团队要求实现可开关的高对比度模式。

由于无障碍至关重要，你希望尽快实现。下面使用自定义智能体生成相应功能。

在本练习中，你将：

- 审查现有的无障碍自定义智能体。
- 在 Copilot Chat 中使用无障碍智能体实现高对比度模式。

## 审查无障碍自定义智能体

无障碍自定义智能体已为你创建。下面审查其内容，以了解它如何指导 Copilot。

返回 Codespace，打开终端，并从 `main`创建一个全新分支用于无障碍工作（练习 3 的筛选 PR 将保持独立）：

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. 打开 `.github/agents/accessibility.md`。
2. 留意包含 `name`和 `description`字段的 YAML frontmatter。

> [!CAUTION]
> 自定义智能体的 frontmatter 中必须包含 `name`和 `description`。

3. 接着浏览并审查以下部分：
   - 为无障碍网站生成代码时的核心职责。
   - 无障碍最佳实践。
   - HTML、CSS 和 JavaScript 示例。
   - 常见陷阱和错误列表。

## 在 Copilot Chat 中使用自定义智能体

VS Code会在 Copilot Chat 视图底部的智能体下拉菜单中显示 `.github/agents`中定义的每个自定义智能体。可选择一个自定义智能体，将聊天会话限定于该智能体的说明和工具。

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面练习前，请返回 Codespace，打开 Copilot Chat 面板，并选择 **New Chat**开始干净的对话。模式和模型选择因练习而异，具体步骤会在需要时说明。

1. 如果尚未选择，在 Chat 视图的智能体下拉菜单中选择 **Agent**。

   ![Screenshot showing the agent picker in the Chat view.](../../../_images/shared-chat-mode-selector.png)

2. 在聊天视图底部选择智能体下拉菜单（显示当前智能体，默认为 **default**）。
3. 从可用智能体列表中选择 **Accessibility agent**。
4. 向无障碍智能体发送以下提示：

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chat 开始工作：探索代码库、提出更改并应用编辑。
6. 编辑落地时，**Files changed**指示器会更新，以便查看智能体修改的工作集。

> [!NOTE]
> 此过程可能需要几分钟。Copilot 会真实修改存储库；在工作时，它会编辑现有的 Astro组件、CSS 和相关测试。

你将在下一课审查并指导这项进行中的工作。

## 总结与后续步骤

本课探索了 GitHub Copilot 中的[自定义智能体][custom-agents]：它们是针对特定任务和领域量身定制的专业 AI 助手。通过自定义智能体，可以将团队的专业经验和标准编入可复用智能体，引导 Copilot 更有效地执行特定类型的工作。

你探索了以下概念：

- 自定义智能体如何定义。
- 如何在 Copilot Chat 智能体模式中使用自定义智能体。

接下来，你将[监控并指导智能体的工作][next-lesson]：实时审查更改，并在同一会话中添加浅色模式切换。

## 资源

- [关于自定义智能体][custom-agents]
- [在 IDE 中创建自定义智能体][creating-custom-agents-ide]
- [VS Code 中的自定义智能体][custom-agents-vscode]
- [自定义智能体配置][custom-agents-config]
- [awesome-copilot 中的自定义智能体][awesome-copilot-agents]

---

| [← 上一课：使用 Playwright MCP 服务器测试功能][previous-lesson] | [下一课：监控和管理智能体 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
