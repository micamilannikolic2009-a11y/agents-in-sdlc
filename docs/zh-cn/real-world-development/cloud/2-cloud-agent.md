---
title: "练习 2 - GitHub Copilot 云智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义说明][previous-lesson] |
|:--|

很少有组织不会被技术债务困扰。这可能是不需解决的安全问题、需要更新的遗留代码，也可能是由于没有时间实现而长期搁置在待办事项中的功能请求。GitHub Copilot 云智能体能够更新代码、添加功能，并以自主方式执行任务。智能体完成工作后，会生成一个供人工开发人员审查的草稿 PR。这样可以卸载繁琐任务、加速开发进程，并让开发人员专注于更宏观的工作。

你将与 Copilot 云智能体一起探索：

- 为生成代码自定义环境。
- 确信操作安全执行。
- 明确限定任务范围的重要性。
- 将议题分配给 Copilot。

## 场景

Tailspin Toys 希望处理一些技术债务。最初创建网站第一版的承包商留下了不理想的文档——准确地说，文档几乎完全缺失。作为第一步，他们希望为应用中的所有导出函数添加 TSDoc 文档注释。

此外，设计团队已准备改进游戏发现体验。他们希望每款游戏的详情页显示相关游戏，即同一类别中的其他作品，以便用户继续浏览。他们暂时不需要完善的实现，只希望获得可用于 UX 验收测试的内容。这个需求目前是阻塞项，但还有一些优先级更高的议题。

这类任务很容易长期被降级优先级，也正适合分配给 Copilot 云智能体。它可异步处理这些任务，让开发人员专注于其他工作；之后再回来审查 Copilot 的成果并确认一切符合预期。

## GitHub Copilot 云智能体简介

[GitHub Copilot 云智能体](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可在后台执行任务，方式与人类开发人员类似。与人类协作一样，你可以采用多种方式使用智能体，包括[将 GitHub 议题分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配后，Copilot 会创建草稿拉取请求以跟踪进度、设置环境并开始工作。任务进行中或完成后，都可以查看 Copilot 的会话。准备好供你审查方案时，它会在拉取请求中标记你！

## 明确限定说明范围的重要性

GitHub Copilot 中没有魔法，也不能跳过思考。即使看似直接的操作，在深入分析后也可能具有复杂性，因此要[注意如何为 Copilot 云智能体限定任务范围][cloud-agent-best-practices]。可以把它当作 AI结对编程伙伴：分阶段工作、学习、实验并调整。即使引入生成式 AI，软件开发的基本原理也不会改变。

## 存储库中的自定义说明

之前的练习介绍了自定义说明以及它们如何指导 Copilot。如果已完成自定义说明实践，你应该已经看到 `.github/copilot-instructions.md`的作用；如果还没有，建议先快速查看。在将工作分配给 Copilot 云智能体前，先只读浏览此存储库中已有的说明文件，以便稍后观察其影响。

在存储库的 GitHub 网页界面或已有运行中的 Codespace 中打开以下文件：

- `.github/copilot-instructions.md`——审查 **Code standards**部分，尤其是 TypeScript 约定和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md`——留意将说明限定到 `**/*.test.ts`文件的 `applyTo` frontmatter。

在下一节将 `Code lacks documentation`议题分配给云智能体时，请留意生成的拉取请求中是否包含 TSDoc 文档注释、TypeScript 约定和注释头；这些均来自说明文件。后续练习还会再次指出。

## 为 Copilot 云智能体设置开发环境

无论由谁编写代码，都通常需要特定环境和一些设置脚本，以确保一切就绪。向执行 SWE 类任务的 Copilot 分配任务时也一样。

云智能体使用 [GitHub Actions][github-actions]创建工作环境。可通过位于 `.github/workflows/copilot-setup-steps.yml`的[特殊设置工作流][setup-workflow]配置环境，使智能体开始工作前运行所需步骤，从而获得所需开发工具和依赖项。本实验已预先配置该工作流，以确保 Copilot 能访问 Node.js、项目依赖项、端到端测试所需的浏览器二进制文件，以及迁移并填充后的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 允许你在存储库的“Actions”标签页中测试设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 将权限设置为完成你的步骤所需的最低权限。Copilot 的操作将使用它自己的令牌。
    permissions:
      # 如果设置步骤中需要克隆存储库（例如安装依赖项），则需要 `contents: read` 权限。如果设置步骤不克隆存储库，Copilot 会在步骤完成后自动克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端和应用设置 - Node.js（整个应用现在使用 Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # 迁移并填充本地 SQLite 数据库，以便构建和测试有可用数据。
      - name: Set up the database
        run: npm run db:setup
```

该文件看起来与其他 GitHub 工作流文件类似，但有几个关键点：

- 它包含一个名为 `copilot-setup-steps`的作业。Copilot 开始处理拉取请求前，该作业会在 GitHub Actions 中执行。
- `workflow_dispatch`触发器允许在存储库的 **Actions**标签页中手动运行工作流。可用于测试工作流是否成功运行，而无需等待 Copilot 自动执行。

## 添加文档

所有人都理解文档的重要性，但大多数项目要么信息过时，要么完全缺失。这类技术债务通常得不到处理，会降低生产力，增加维护和引入新开发人员的难度。幸运的是，Copilot 擅长创建文档，因此这是分配给 Copilot 云智能体的理想议题。它会在后台生成所需文档；稍后的练习中可回顾其工作。

1. 在新浏览器标签页中打开存储库的 github.com 页面。
2. 选择 **Issues**标签。
3. 选择 **New issue**打开新议题对话框。
4. 选择 **Blank issue**创建空白议题。
5. 标题设为 `Code lacks documentation`。
6. 描述设为：

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. 选择 **Create**创建议题。
8. 在右侧选择 **Assign to Copilot**打开分配对话框。

  ![Assigning Copilot to an issue](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

10. 选择 **Pull Requests**标签。
11. 打开新生成的拉取请求 (PR)，标题可能类似于 `[WIP]: Code lacks documentation`。如果列表中没有新 PR，请稍等片刻后刷新浏览器。
12. 几分钟后，Copilot 应会创建待办事项列表。

> [!NOTE]
> Copilot 创建待办事项列表可能需要几分钟。此时它正在创建环境（运行上述工作流）、分析项目，并确定处理问题的最佳方案。

13. 审查列表及将要完成的任务。
14. 向下滚动拉取请求时间线，应能看到 Copilot 已开始处理议题的更新。
15. 选择 **View session**。

  ![Copilot session view](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 如果看不到最新状态指示，请刷新页面。

16. 留意会话中的实时滚动信息，以及 Copilot 如何探索代码、理解状态、暂停思考并决定合适的计划，然后创建代码。

此过程可能需要几分钟。Copilot 云智能体的主要目标之一是异步执行任务，让你专注于其他工作。下面利用这一特性：既将另一个任务分配给 Copilot 云智能体，也开始编写代码，为应用添加功能。

## 在游戏详情页添加相关游戏部分

如前所述，GitHub Copilot 云智能体的优势之一是可以划分工作：你专注于一组任务时，它可以专注于另一组任务。虽然为设计团队添加相关游戏区并不一定耗时很长，但节省出的时间仍可用于其他任务。现在将此任务分配给 Copilot 云智能体！

1. 返回 github.com 上的存储库。
2. 选择 **Issues**标签。
3. 选择 **New issue**打开新议题对话框。
4. 选择 **Blank issue**使用空白模板。
5. 标题设为 `Show related games on the game details page`。
6. 描述设为：

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. 选择 **Create**创建议题。
8. 在右侧选择 **Assign to Copilot**打开分配对话框。

  ![Assigning Copilot to an issue](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

不久后，应能在议题第一条评论看到一组 👀，表示 Copilot 正在处理！

![Copilot uses the eyes emoji to indicate it's working on the issue](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在处理第二项请求！Copilot 云智能体的工作方式类似 SWE，因此无需持续监控，而是在完成后进行审查。下面转向创建和使用自定义智能体。

## 总结与后续步骤

本课探索了 [GitHub Copilot 云智能体][copilot-agents]。通过云智能体，你可以将议题分配给 Copilot，并异步执行任务。可以用它处理技术债务、创建新功能或协助从一个框架迁移到另一个框架。

你探索了以下概念：

- 为生成代码自定义环境。
- 确信操作安全执行。
- 明确限定任务范围的重要性。
- 将议题分配给 Copilot。

云智能体正在后台工作，现在可以将注意力转向创建和使用自定义智能体。[Copilot 云智能体也可使用 MCP 服务器][cloud-agent-mcp]，并能读取已在先前模块中探索的自定义说明。

## 资源

- [关于 Copilot 云智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义智能体 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
