---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几个练习中，你让 Copilot 云智能体处理了三项独立任务，重点是改善用户体验和添加功能。虽然云智能体设计为异步自主运行，但监控这些任务仍然很重要。

GitHub.com 上的[智能体页面][agents-page]等工具可用于管理分配给云智能体的任务。在此任务控制台中，可以查看所有具有未合并拉取请求的智能体任务，浏览智能体执行的操作，甚至指导正在进行的会话以提供协助。

在本课中，你将：

- 在智能体页面监控云智能体任务。
- 在会话进行中指导智能体，要求增加功能。

## 场景

分配智能体创建高对比度模式后，团队意识到同时添加浅色模式会很有价值。既然工作正在更新网站样式并添加切换功能，顺便加入该功能似乎合乎逻辑。你希望指导智能体，要求它同时添加浅色模式和高对比度模式。

## 审查 Copilot 云智能体任务

下面查看分配给 Copilot 云智能体的所有任务的当前状态。

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 留意主面板和左侧面板中的任务列表。应能看到已分配给 Copilot 的任务，包括：
    - 更新代码库文档。
    - 生成用于修改游戏的 API。
    - 为网站添加高对比度模式。
3. 选择一项正在运行的任务，审查 Copilot 已执行的操作，包括：
    - 从存储库检出代码。
    - 创建 Copilot 工作环境。
    - 设置 MCP 服务器。
    - 执行完成任务所需的各种步骤。

> [!NOTE]
> 所列具体步骤会因 Copilot 工作状态和采用的方法而有所变化。

4. 留意右侧显示的拉取请求 (PR) 面板，可用于进一步监控 PR 和已更改的文件。

## 指导云智能体

既然已经看到活跃任务，下面请 Copilot 在处理高对比度模式时同时添加浅色模式切换。

1. 选择与添加高对比度模式相关的会话。具体标题会因 Copilot 使用的名称和工作状态而有所不同。

    ![任务控制台中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它表示已完成设置并开始工作。此时会看到与以下内容相似的消息。
3. 在 **Steer active session while Copilot is working**对话框中输入以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面中高亮 steer active session while copilot is working 对话框的云智能体任务截图](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd>发送提示。
5. 留意 Copilot 如何确认提示并将其纳入工作流程。

## 让 Copilot 完成工作

与之前一样，Copilot 将处理更新后的任务！它会在发送消息后完成当前步骤，并将新请求纳入工作流程。

与之前一样，此过程可能需要几分钟，因此可以暂停并回顾目前学到和探索的内容。

## 总结与后续步骤

本课探索了 Copilot 智能体页面，即监控和指导 GitHub Copilot 云智能体任务的中心位置。通过任务控制台，你可以跟踪所有活跃和已完成的任务、审查正在执行的工作，甚至重定向进行中的任务以调整范围或提供更多指导。

你探索了以下概念：

- 使用任务控制台和智能体页面监控云智能体任务。
- 重定向进行中的会话以要求增加功能。

Copilot 即将完成无障碍功能的工作，下面可以关注[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
