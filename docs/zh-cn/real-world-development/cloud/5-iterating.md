---
title: "练习 5：迭代 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

## 审查工作

在本实验中，你已使用 GitHub Copilot 完成多项任务，旨在改善用户体验和添加功能。你让 Copilot 为代码添加文档、为设计团队构建相关游戏功能，并实现包括高对比度和浅色模式切换在内的无障碍功能。下面探索代码更改，并在必要时向 Copilot 提供反馈以改进工作。

### 场景

正如多次强调的那样，引入生成式 AI 不会改变软件设计和 DevOps 的基本原则。我们始终应审查生成的代码，并按常规 DevOps 流程处理。出于这一考虑，请在为团队其余成员启用审查前，审查 GitHub Copilot 提供的文档、相关游戏功能和无障碍功能建议。

## 安全与 GitHub Copilot 云智能体

由于 Copilot 云智能体异步且无需人工监督地执行任务，因此实施了若干安全限制：

- Copilot 只能读取存储库，并且只能向其用于编写代码的分支写入。
- 云智能体在 GitHub Actions 中运行，并创建独立的一次性环境。
- 所有 GitHub Actions 工作流都需要人工批准才能运行。
- 默认情况下，[对外部资源的访问受到限制](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，包括 MCP 服务器。

## 审查生成的文档

先探索 GitHub Copilot 云智能体生成的第一个拉取请求 (PR)：为代码添加文档。此处使用 GitHub.com 的标准 PR 界面完成。

> [!NOTE]
> 浏览 PR 时可能看到 GitHub Copilot 被防火墙阻止的警告。这是**预期行为**，因为默认情况下 Copilot 对外部资源（包括外部 MCP 服务器）的访问有限。如果需要，可[自定义或禁用 Copilot 云智能体防火墙][agent-firewall]。

1. 返回存储库的 github.com 页面。
2. 选择 **Pull Requests**打开拉取请求列表。
3. 打开标题类似于 **Add missing documentation**或更完善的拉取请求。

> [!NOTE]
> 如果 Copilot 仍在处理任务，PR 会带有 **[WIP]** 标记。此时请等待 Copilot 完成工作；可能需要几分钟，可以休息片刻或回顾所学内容。

4. 完成后选择 **Files changed**标签并审查更改。

    ![Files changed tab](../../../_images/shared-pr-files-changed.png)

5. 浏览新更新的代码，包括新创建的 TSDoc 文档注释等。确切更改可能有所不同。

    浏览时留意 TSDoc 文档注释、TypeScript 约定和注释头。这些来自练习 2 开始时审查的自定义说明文件。

6. 确信更新符合要求后，返回 **Conversation**标签并向下滚动。
7. 应能看到部分工作流正在等待批准的指示。
8. 如果工作流正在等待批准，选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. 工作流应开始排队，并在 PR 检查区域中显示。正常情况下，单个 Astro 应用的项目检查会通过。完成可能需要几分钟。

## 从 GitHub Copilot 请求更改

与 PR 中的 Copilot 协作不是单向流程。你也可以在 PR 或代码行内评论中像标记团队成员一样标记 Copilot，触发另一次会话以处理反馈。由于结果具有非确定性，无法提供固定的请求措辞。可请求 Copilot 更新，例如：

- 在每个代码文件顶部添加简要说明用途的注释头。
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释。
- 创建描述 Astro 应用结构的 README。

1. 在生成的文档中添加一条请求更改的评论，像标记任何用户一样标记 **@copilot**。可使用上述建议之一，或提出其他希望在代码库中看到的文档改进。
2. 选择 **View Session**查看 Copilot 如何执行更新。留意它如何启动新会话进行修改。
3. 可选择 **Back to pull request**返回拉取请求。

    ![Back to pull request](../../../_images/ex7-back-to-pr.png)

4. Copilot 完成更改后，应能在 PR 中看到新提交。
5. 选择 **Files changed**标签审查更改。

可继续迭代，直到满意。满意后，可将 PR 从草稿状态转换为就绪状态，并合并到 main 分支。

![Convert PR to ready](../../../_images/ex7-ready-for-review.png)

## 审查相关游戏功能

下面返回 Copilot 为解决“在游戏详情页显示相关游戏”议题而生成的 PR。

1. 在 GitHub.com 中返回存储库。
2. 选择 **Pull Requests**标签。
3. 选择标题类似于 **Show related games on the game details page**或更完善的 PR。
4. 选择 **Files changed**标签审查它生成的代码。
5. 确信更新符合要求后，返回 **Conversation**标签并向下滚动。
6. 应能看到部分工作流正在等待批准的指示。
7. 如果工作流正在等待批准，选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. 工作流应进入检查队列。正常情况下，单个 Astro 应用的项目检查会通过。完成可能需要几分钟。
9. **可选：**也可在 Codespace 中切换到此分支，手动测试相关游戏功能。打开 Codespace，运行以下命令（将 `<branch-name>`替换为 Copilot 创建的分支名，例如 **copilot/fix-8**）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot 已构建相关游戏功能！与之前一样，可与 Copilot 迭代请求更新。例如，你可能希望调整显示多少款相关游戏，或确保添加注释头和 TSDoc 文档注释（请记住：分配任务时，尚未更新自定义说明！）同样可在 **Conversation**标签中添加评论来提出请求，Copilot 会启动新会话处理。

## 审查无障碍功能

最后审查使用无障碍自定义智能体实现的无障碍功能。此 PR 应同时包含练习 3 中分配的高对比度模式，以及练习 4 在任务控制台中请求的浅色模式。

1. 在 GitHub.com 中返回存储库。
2. 选择 **Pull Requests**标签。
3. 选择标题类似于 **Add high contrast mode to website**或更完善的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，PR 会带有 **[WIP]** 标记。此时请等待 Copilot 完成工作；可能需要几分钟。

4. 选择 **Files changed**标签审查它生成的代码。
5. 审查实现时，特别留意：
   - 用于切换模式的切换界面组件
   - 使用本地存储持久保存用户偏好
   - 高对比度和浅色模式的 CSS 或样式更改
   - 无障碍属性（ARIA 标签、键盘导航等）
   - 管理模式切换的 JavaScript/TypeScript 代码

6. 确信更新符合要求后，返回 **Conversation**标签并向下滚动。
7. 应能看到部分工作流正在等待批准的指示。
8. 如果工作流正在等待批准，选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. 工作流应进入检查队列。正常情况下，单个 Astro 应用的项目检查会通过。完成可能需要几分钟。
10. **可选：**可切换到此分支，在 Codespace 中手动测试无障碍功能。打开 Codespace，运行以下命令（将 `<branch-name>`替换为 Copilot 创建的分支名）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    然后启动应用，并在浏览器中测试高对比度和浅色模式切换，确认它们按预期工作并在页面重新加载后保持设置。

留意自定义无障碍智能体如何指导 Copilot 按无障碍最佳实践实现这些功能。如果发现任何无障碍问题或改进机会，可像之前处理 PR 时一样，在评论中标记 **@copilot**请求更新。

## 可选练习——继续委派

如果能将真实待办事项交给云智能体并腾出时间处理其他工作，它的效果最好。可在存储库中再创建几个议题并分配给 Copilot，例如：

- 在游戏详情页创建支持者兴趣表单。
- 在游戏列表中实现分页。
- 为数据访问辅助程序添加输入验证和错误处理。

## 总结

你已完成云智能体实践路径。在这些课程中，你：

- **检查了此存储库附带的自定义说明文件**，以观察它们对云智能体输出的影响。
- **将议题分配给 Copilot 云智能体**，并观察它设置环境、制定计划并异步执行。
- **创建并使用了无障碍自定义智能体**，添加高对比度和浅色模式切换。
- **使用 Copilot 智能体页面作为任务控制台**，监控并在执行中指导无障碍会话。
- **审查并迭代了云智能体的拉取请求**，通过标记 `@copilot`请求更改并批准工作流。

## 审查与后续步骤

你已完成云智能体实践路径。如果希望继续探索，其他实践路径也能补充本处所练习的内容：

- 🖥️ **[VS Code 实践路径](../../vscode/)**——直接在 IDE 中探索 Copilot Chat 智能体模式和 MCP 集成。
- 💻 **[CLI 实践路径](../../cli/)**——在终端中交付两个已审查的更改，并使用 Plan 和 Autopilot 模式、智能体技能、自定义 QA 智能体、Playwright MCP、Agent Merge，以及可选的 `/delegate`通往云智能体的桥梁。

在自己的存储库中，可尝试以下后续任务：

- 将重构或测试覆盖率议题分配给云智能体。
- 为其他领域创建自定义智能体。
- 为其他技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot 云智能体防火墙][agent-firewall]

---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
