---
title: "练习 5 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义智能体][previous-lesson] |
|:--|

将 GitHub Copilot 置于智能体模式后，它会自主工作：探索代码库、提出更改、编辑文件并运行命令。由于这些工作正在你的机器上实时发生，VS Code中的 Copilot Chat 会实时显示每次工具调用和文件编辑。你可以在内联界面审查每个差异，接受或拒绝单项更改，并通过后续提示继续指导对话，无需离开编辑器。

在本练习中，你将：

- 实时监控无障碍智能体的工作。
- 审查并接受提议的文件编辑。
- 在会话中途指导智能体，除高对比度外再添加浅色模式切换。

## 场景

你在[练习 4][previous-lesson]中使用的无障碍自定义智能体正在实现高对比度模式。工作进行中，设计团队提出了额外请求：也希望添加浅色模式切换，因为部分用户觉得默认主题过暗。无需从头开始新对话，可继续指导现有会话以扩展工作。

## 监控 Copilot 的进度

Copilot Chat视图会显示智能体执行的每一步，包括读取的文件、运行的命令和提议的编辑。每个文件编辑都会在聊天中以内联差异及 **Keep** / **Undo**控件显示。

1. 返回练习 4 中的 Copilot Chat视图。
2. 智能体工作时，滚动聊天以查看每次工具调用。应能看到文件读取、文件编辑以及它请求运行的终端命令。
3. 智能体提议文件编辑时，会显示差异：
    - 选择 **Keep**接受更改。
    - 选择 **Undo**还原更改，让智能体再尝试一次。
4. 也可打开聊天顶部的 **Files changed**指示器，查看此会话中智能体修改的完整工作集。

> [!NOTE]
> 如果工具调用请求权限（例如运行终端命令），智能体会暂停并显示 **Allow**提示。只批准你认为安全的命令。

5. 等待智能体完成高对比度模式实现。应能看到总结所做更改的最终消息。

## 指导智能体添加浅色模式

高对比度模式已就绪，下面继续同一对话以添加浅色模式切换。由于继续使用同一聊天会话，智能体会保留此前工作中的全部上下文，包括修改的组件、使用的样式方法和设置的本地存储模式。

1. 在 Copilot Chat输入框中发送以下后续提示：

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. 智能体会在之前进度上继续工作，探索已完成的更改并提出浅色模式添加方案。
3. 与审查高对比度模式时一样，审查每个落地的新编辑。对每个差异使用 **Keep**或 **Undo**。
4. 如果智能体朝不希望的方向推进，例如尝试以不希望的方式重构切换 UI，可使用聊天输入框旁的 **Stop**按钮停止它，然后发送澄清后的后续消息。

> [!TIP]
> 指导进行中的会话比从头开始更快。可使用后续提示请求调整（“简化 CSS，使用 CSS变量而不是重复选择器”）、纠正方向（“不要添加第三个切换控件，将浅色模式集成到现有设置面板中”），或扩展范围（“还为两个切换控件添加键盘快捷键”）。

## 审查工作集

提交工作前，快速检查智能体修改的全部内容。

1. 在 VS Code中打开 **Source Control**视图。
2. 审查完整的更改文件列表。应能看到 Astro组件、样式及相关测试的更新。
3. 打开几个已更改的文件并浏览差异。确认自定义智能体的无障碍模式已落实，包括 ARIA 属性、键盘导航、语义化 HTML 和通过本地存储持久保存。
4. 确信无误后，在 Source Control面板中暂存并提交更改。将在[下一课][next-lesson]发布这些更改。

## 总结与后续步骤

你使用 Copilot Chat 智能体模式监控并指导了进行中的会话：实时审查每个文件编辑，接受或拒绝更改，并发送后续提示在不丢失上下文的情况下扩展工作。

在本课中，你探索了：

- 实时监控智能体工作。
- 接受或拒绝单个文件编辑。
- 使用后续提示在会话中途指导智能体。

在[下一课][next-lesson]中，你会将无障碍工作作为拉取请求发布，并审查本实验中本地自定义智能体产生的更改。

## 资源

- [VS Code中的 Copilot Chat][copilot-chat-vscode]
- [使用智能体模式][agent-mode]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
