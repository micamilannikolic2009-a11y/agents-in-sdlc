---
title: "练习 2 - 使用 Copilot 智能体模式添加新功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

即使是最简单的应用更新，通常也需要修改多个文件并执行测试等操作。作为开发人员，你的流程通常包括查找必要文件、进行修改、运行测试、调试、发现遗漏的文件、再次更新……如此循环。

这正是 Copilot 智能体模式发挥作用的地方。

Copilot 智能体模式的设计目标是在 IDE 中更自主地行动。它的行为类似开发人员：先探索现有项目结构，执行必要更新，运行测试，并自动修复发现的错误。下面探索如何使用智能体模式向网站引入新功能。

> [!NOTE]
> 尽管名称相似，智能体模式和云智能体面向两种不同体验。智能体模式在 IDE 中执行任务，可快速获得反馈并交互；云智能体作为异步协作者工作，通过议题和拉取请求与你互动。

在本练习中，你将学习：

- Copilot 智能体模式如何探索项目、识别相关文件并协调修改。
- GitHub Copilot 智能体模式如何跨 UI 和数据层实现新功能。
- 如何在合并到代码库前审查 Copilot 智能体模式生成的更改和测试。

## 场景

随着游戏数量不断增加，你希望让用户能够按类别和出版社筛选。上一练习已添加出版社辅助函数，现在将使用 Copilot 智能体模式完成剩余的数据层、UI 和测试工作。

## 运行 Tailspin Toys 网站

在开始更改前，先探索 Tailspin Toys 网站以了解其现有功能。

该网站是以开发者为主题的桌游众筹平台，可列出游戏并显示详情。它是一个单体 Astro 应用，在构建时将页面渲染为静态 HTML。页面通过 Drizzle ORM 在 frontmatter 中直接查询本地 SQLite 数据库；没有独立后端 API 或客户端 UI 框架。可复用的数据访问辅助函数位于 `src/lib/`中，所有交互通过小范围 Astro `<script>`和标准 DOM API 添加。

### 启动网站

为简化运行过程，项目提供了 `npm run dev`任务，用于启动单个 Astro 开发服务器。可在 GitHub Codespace 中按以下步骤运行：

1. 返回 Codespace。完成上一练习后应已返回 `main`。
2. 在 Codespace 中按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开新终端。
3. 创建并切换到用于筛选工作的新分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 运行以下命令启动网站：

   ```bash
   npm run dev
   ```

   Astro 开发服务器就绪后，应能看到类似以下的横幅：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果弹出提示要打开 `http://localhost:4321`的浏览器窗口，请选择 **x**关闭。

5. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），选择终端中的 Astro 服务器地址 `http://localhost:4321`来打开网站。

> [!NOTE]
> 使用 Codespace 时，从终端选择 localhost URL 会自动重定向到 `https://<your-codespace-name>-4321.app.github.dev/`。这是指向当前托管 Web 服务器的 Codespace 私有隧道。

### 浏览网站

网站运行后，可浏览其功能。主要功能包括：

- **主页**：显示带有标题、图片和描述的桌游列表。
- **游戏详情页**：选择游戏后，会进入包含标题、描述、出版社和类别等更多信息的详情页。

## 使用 Copilot 探索待办事项

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面练习前，请返回 Codespace，打开 Copilot Chat 面板，并选择 **New Chat**开始干净的对话。模式和模型选择因练习而异，具体步骤会在需要时说明。

网站的初始实现已经可用，但希望添加新能力。先让 Copilot 查看待办事项。从模板设置项目时，会自动创建议题；请 GitHub Copilot 列出这些条目。

1. 在 Chat 视图的智能体下拉菜单中选择 **Agent**。**Agent**智能体可自主规划并实现跨文件更改、运行终端命令并调用工具。

   ![Screenshot showing the agent picker in the Chat view.](../../../_images/shared-chat-mode-selector.png)

2. 从可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本研讨会作者并不表达对某一模型的偏好。编写研讨会时使用的是 Claude Sonnet 4.5，因此将其作为建议。期望得到的代码建议能保持较高一致性，以确保良好体验。但由于 LLM 具有概率性，你收到的建议可能与研讨会中的示例不同，这是正常且预期的。

> [!NOTE]
> 由于 LLM 的概率性，Copilot 使用的 MCP 命令可能不同，但应仍能完成任务。

3. 使用以下提示请 Copilot 查看存储库中的议题：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. 选择 **Continue**运行列出所有议题的命令。
5. 审查生成的议题列表。

留意 Copilot 如何根据对用户最有价值的事项为议题排序并给出优先级。

## 审查说明文件

在启动智能体生成代码前，最好审查将为 Copilot 提供上下文的说明文件。这里将使用[用户界面 (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)文件，其中包含如何为网站添加功能的上下文。

1. 在 Codespace 中导航到 `.github/instructions/ui.instructions.md`。
2. 留意其中关于添加功能的总体指导，包括：
   - 架构概览。
   - 组件设计、可测试性和无障碍原则。
   - 指向特定文件说明的链接，包括：
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> 说明文件允许你引用其他说明文件和项目文件。路径相对于说明文件的位置，可以实现复用、拆分复杂说明，并提供示例与模板。

## 实现筛选功能

完成筛选功能至少需要三项更新：

- 在数据层（`src/lib/`）中添加或完善剩余筛选逻辑
- 添加或更新筛选行为测试
- 更新游戏列表页以引入筛选 UI

此外，合并到代码库前测试必须运行且通过。Copilot 智能体模式可以代你完成这些任务！下面添加功能。

1. 可继续当前 Copilot 对话，也可选择 **New Chat**开启新会话。
2. 选择 **Add Context**、**Instructions**，然后选择 **ui**说明文件。

   ![Screenshot showing an example of selecting the UI instructions file](../../../_images/ex3-select-instructions-file.png)

3. 确信智能体下拉菜单仍选择 **Agent**。

   ![Screenshot showing the agent picker in the Chat view.](../../../_images/shared-chat-mode-selector.png)

4. 确信仍选择 **Claude Sonnet 4.5**。
5. 使用以下提示，请 Copilot 根据待办议题中的需求实现功能：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. 观察 Copilot 如何先探索项目、定位所需功能相关的文件。应能看到它找到数据层辅助函数、UI 和测试，然后开始修改文件并运行测试。

   ![Screenshot showing Copilot exploring the project files](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot 会执行探索项目、修改文件和运行测试等任务，耗时取决于复杂度和代码库。过程中可能会出现 **Keep**和 **Undo**按钮。Copilot 完成后，你会为全部更改看到 **Keep**或 **Undo**，无需在工作进行时逐项选择。

7. 当 Copilot 提示时，选择 **Continue**运行测试。

   ![Screenshot showing a dialog in the Copilot Chat pane asking the user to confirm they are happy to run tests](../../../_images/ex3-agent-mode-run-tests.png)

8. 过程中可能暂时停顿，甚至看到测试失败。这很正常！Copilot 会在代码生成和测试之间来回迭代，直到完成任务且未检测到错误。

   ![Screenshot showing a complete Chat session with Copilot Agent Mode](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 浏览生成的代码，检查潜在问题。

> [!CAUTION]
> 请记住，审查 Copilot 或任何 AI 工具生成的代码始终很重要。

10. 返回正在运行的网站的浏览器，浏览新功能！
11. 确信一切正常并审查代码后，在 Copilot Chat 窗口中选择 **Keep**。

## 总结与后续步骤

恭喜！在本练习中，你已探索如何使用 GitHub Copilot 智能体模式向 Tailspin Toys 网站添加新能力。你了解了：

- GitHub Copilot 智能体模式如何跨 UI 和数据层实现新功能。
- Copilot 智能体模式如何探索项目、识别相关文件并协调修改。
- 在合并到代码库前审查 Copilot 智能体模式生成的更改和测试。

现在，[使用 Playwright MCP 服务器测试功能][next-lesson]并为其创建拉取请求。

### 奖励探索练习——实现分页

随着游戏数量增长，将需要启用分页。使用本练习学到的技能，请 Copilot 更新网站以实现分页。可考虑：

- 遵循现有最佳实践，包括使用现有说明文件。
- 确信分页实现方式，例如允许用户选择页面大小或固定大小。
- 编写提示时，为 Copilot 提供实现所需的清晰指导。
- 可能需要与 GitHub Copilot 多次迭代并提供上下文。这是常规协作流程！

## 资源

- [Copilot ask、edit 和 agent 模式：作用及使用场景][choose-mode]
- [VS Code 中的智能体模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
