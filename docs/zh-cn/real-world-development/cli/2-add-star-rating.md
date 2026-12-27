---
title: "第 2 课 - 添加星级评分：快速入门"
description: "使用 Copilot CLI 对游戏卡片进行小幅更改，在转发的浏览器中审查，并将其作为第一个拉取请求合并。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

现在你已安装 Copilot CLI 并尝试过一次对话，可以开始对项目做出第一个更改了。保持更改规模较小：游戏数据中已有星级评分，但主页上的游戏卡片尚未显示。你将请智能体展示该评分、审查更改，并将其作为第一个拉取请求合并。

在本课中，你将：

- 在功能分支上发起一次聚焦的 Copilot 对话。
- 请智能体对项目进行小幅修改。
- 使用 `/diff` 审查更改。
- 运行应用，并在转发的浏览器中确认更改。
- 创建并合并第一个拉取请求。

## 场景

Tailspin Toys 中的每款游戏都可以拥有星级评分，该评分已经显示在游戏详情页上。但主页的游戏卡片只显示标题、类别、出版社和描述。作为热身练习，你将让智能体在每张卡片上显示现有评分；这是一次小而完整的更改，非常适合第一次会话。

## 对话的组成

**对话**是你在 Copilot CLI 中处理任务的地方。与 Copilot app 不同，普通 CLI 对话使用终端中当前检出的存储库和 Git 分支，而不会创建专用工作树。保存的对话可以让你稍后继续同一讨论，文件和分支仍保留在磁盘上普通的 Git 状态中。

在一次对话中，你会看到三类内容：提示和智能体的响应、智能体探索并编辑文件时的工具活动，以及可通过 `/diff` 检查的更改。

## 发起对话并请求更改

下面发起一个新对话，以开始实现功能。

1. 返回 Codespace。
2. 如果终端未打开，请按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
3. 如果尚未启动 Copilot，请运行：

   ```bash
   copilot --yolo
   ```

4. 使用斜杠命令 `/new` 并按 <kbd>Enter</kbd>，确保已启动新会话。
5. 使用以下提示请求更改：

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot 会探索项目、定位用于显示游戏详情的文件，并创建所需代码。你已经通过 Copilot CLI 添加了一个新功能！

## 审查差异

即使是小更改，合并前也应审查所有 AI 生成的更改。现在在 Copilot CLI 中检查。

1. 输入 `/diff` 并检查每个已更改的文件。
2. 确认卡片在评分存在时显示数字评分，在 `starRating` 为 `null` 时显示 `No rating yet`。
3. 确认测试覆盖了两种状态。
4. 审查 Copilot 运行的检查结果，并请它修复任何失败项。
5. 完成审查后，按 <kbd>Esc</kbd>退出差异界面。

> [!NOTE]
> 与所有生成式 AI 工具一样，Copilot 具有概率性而非确定性，因此你的确切代码可能有所不同。应审查行为，而不要期待某一种固定实现。

## 检测更改

我们不应只阅读代码并假设其运行正常。请 Copilot 启动网站，以便在 Codespaces 转发的浏览器中检查更新后的界面。

1. 请 Copilot 启动应用：

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. 当 Codespaces 报告端口 `4321` 可用时，选择 **Open in Browser**。
3. 确认游戏卡片显示满分为五分的评分。
4. 返回 Copilot，并请它停止已启动的服务器：

   ```plaintext
   Stop the development server you started.
   ```

## 创建并合并第一个拉取请求

你已经创建了功能！现在创建拉取请求 (PR)，将新代码合并到项目中。

1. 请默认智能体提交更改：

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. 输入 `/pr create`。Copilot CLI 会在创建 PR 时推送现有提交，并显示 PR URL。
3. 在 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux）键按住的同时选择 Copilot CLI 显示的 URL，以打开 PR。
4. 审查更改的文件和检查项。
5. 准备就绪后，选择 **Merge pull request**，然后确认合并。
6. 返回 Codespace，并使用 `/exit`退出 Copilot CLI。
7. 更新本地 `main`：

   ```bash
   git checkout main
   git pull
   ```

## 总结与后续步骤

恭喜！你已使用 GitHub Copilot CLI交付了第一个更改。具体而言，你：

- 在功能分支上发起了一次聚焦的 Copilot 对话。
- 指导智能体对游戏卡片进行小幅修改。
- 使用 `/diff` 审查了更改。
- 运行应用，并在转发的浏览器中确认了星级评分。
- 创建并合并了第一个拉取请求。

接下来，你将[从筛选议题开始，并使用 Plan 和 Autopilot 模式][next-lesson]构建更大的功能。

## 资源

- [关于 GitHub Copilot CLI][about-copilot-cli]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
