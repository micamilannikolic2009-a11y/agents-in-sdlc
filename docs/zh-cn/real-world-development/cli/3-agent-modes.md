---
title: "第 3 课 - 智能体模式：Plan 和 Autopilot"
description: "使用 Plan 达成方案共识，使用 Autopilot 根据议题构建筛选功能，并使用 Interactive 模式审查结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

我们先向项目添加了一个小功能，但更大的更改需要更完善的流程。幸运的是，GitHub Copilot CLI 能够融入组织现有的流程，确保我们构建正确的内容并采用正确的方式。这是你使用典型智能体驱动开发流程的首批课程之一：从议题生成新功能，确保代码有效、功能符合预期，最终成功合并。

> [!NOTE]
> 随着筛选功能工作流程推进，你将使用同一个对话和分支。通常，不同文件类型会使用不同分支或 PR，但这里采用快捷方式，以便专注于核心概念。

在本课中，你将：

- 从 GitHub 议题发起新的 Copilot 对话。
- 在 Plan 模式中定义需求。
- 使用 Autopilot 模式实现新功能。
- 审查代码。
- 在转发的浏览器中手动验证功能。

继续开发此功能时，你还会更新存储库说明、自定义现有的 `quality-checks` 技能、添加 MCP 验证、创建 QA 智能体，并创建功能 PR。

## 场景

Tailspin Toys 的目录正在不断扩大，访问者需要按类别和出版社筛选游戏。待办议题描述了该功能，但在编码前仍需就类别组合等细节达成一致。你将使用 Plan 模式解决这些决策，然后使用 Autopilot 授权执行范围明确的实现。

## 背景

向开发流程引入 AI 编码智能体不会改变基本原则，反而会让这些原则更加重要！大多数开发人员遵循的流程如下：

1. 从描述待办事项的议题开始。
2. 制定需要构建的计划。
3. 构建并审查代码。
4. 运行测试以验证代码。
5. 手动验证新功能。
6. 创建拉取请求 (PR)。
7. 完成代码审查并通过持续集成后，合并代码。

> [!NOTE]
> 具体步骤会因团队和组织而异，但大多只是上方流程的变体。

坚持这一标准方法，可以确保 AI 生成的代码满足既定需求，并经历与手写代码相同的审查过程。

## 对话模式

**对话模式**控制智能体的自主程度。按 <kbd>Shift</kbd>+<kbd>Tab</kbd>循环切换模式：

- **Interactive**：你与智能体协作。智能体提出更改，并在继续前等待输入。
- **Plan**：智能体首先制定计划，并禁止编辑项目文件。
- **Autopilot**：智能体自主工作，包括编写代码、运行测试并迭代，直到任务完成。

先进入 Plan 模式，审查计划，然后使用 Autopilot 实现。

## 从议题开始

开始筛选工作前，请返回 Codespace，并确认存储库和终端已准备就绪。

1. 返回 Codespace。如果它已停止，请在继续前重新启动。
2. 确信星级评分 PR 已合并。
3. 如果终端未打开，请按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
4. 更新 `main`，然后为筛选工作创建分支：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. 启动 Copilot CLI：

   ```bash
   copilot --yolo
   ```

6. 按 <kbd>Tab</kbd>两次，打开 **Issues** 标签。
7. 按 <kbd>A</kbd>显示所有议题。
8. 使用方向键选中标题为 **Allow users to filter games by category and publisher** 的议题。
9. 按 <kbd>C</kbd>将议题添加到提示，并返回 **Session** 标签。

请注意，提示现在以 `#7`（或相近编号）开头。`#` 用于将 GitHub 议题或拉取请求 (PR) 纳入上下文。

## 制定筛选功能计划

规划让你有机会在交给 Copilot 前确定功能实现或任务执行的方法。对于复杂工作，花一点时间制定计划总是值得的。下面切换到 Plan 模式，并请 Copilot 创建计划。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd>切换到 Plan 模式。确认提示下方的模式指示器显示 **Plan**。
2. 在上一步添加的议题引用后输入以下提示：

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot 开始制定计划：首先探索项目，然后确定最佳方案。

3. 计划过程中，Copilot 可能询问筛选能力应如何工作。根据你的偏好回答；这里没有唯一正确答案！
4. 计划完成后，按 <kbd>Control</kbd>+<kbd>E</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）展开计划。
5. 上下滚动以审查计划。
6. 如果计划的任何部分与你的决定不符，请请 Copilot 修改。

## 批准 Autopilot

计划已经编写并审查完毕，现在可以实现它了！让 Copilot 使用 Autopilot 执行。

Autopilot 会迭代处理问题，直到它认为任务已完成。

1. 选择 **Accept plan and build on autopilot (recommended)**，或你所安装版本中含义相近的选项。
2. 确认提示下方的模式指示器显示 **Autopilot**。
3. 观察 Copilot 按既定计划迭代、生成代码并运行测试。

> [!NOTE]
> 批准可能会立即开始实现，因此请先审查计划。如果 Copilot 报告缺少依赖项或端口冲突，请先解决环境问题，再将检查视为完成。

## 审查并验证实现

代码生成后，应像审查任何其他代码一样进行审查并合并。下面同时审查代码并运行网站，确保一切正常。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd>进入 Interactive 模式。确认模式指示器不再显示 **Plan** 或 **Autopilot**。
2. 输入 `/diff`并检查筛选实现及测试。
3. 将结果与议题以及规划期间的决定进行比较。
4. 完成代码审查后，按 <kbd>Esc</kbd>退出差异视图。
5. 审查项目检查的输出，并请 Copilot 解决任何失败项。

## 探索新功能

代码看起来不错，但能否运行？按照之前的方法启动应用，并通过 Codespaces 转发端口打开网站。

1. 请 Copilot 启动应用：

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. 当 Codespaces 报告端口 `4321` 可用时，选择 **Open in Browser**。
3. 尝试类别筛选、出版社筛选，以及你在计划中约定的组合筛选。
4. 确信重置和空结果行为符合议题及你的决定。
5. 返回 Codespace，并请 Copilot 停止它启动的开发服务器。

## 总结与后续步骤

你已使用不同对话模式构建并审查了一个功能。在本课中，你：

- 从 GitHub 议题发起了新的 Copilot 对话。
- 在 Plan 模式中定义了需求。
- 使用 Autopilot 模式实现了新功能。
- 审查了代码。
- 在转发的浏览器中手动验证了功能。

接下来，通过[使用自定义说明][next-lesson]进一步了解代码生成，以确保其遵循文档化的实践。

## 资源

- [GitHub Copilot CLI 中的 Autopilot][autopilot]
- [Copilot CLI 命令参考][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
