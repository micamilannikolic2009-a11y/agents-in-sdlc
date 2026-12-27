---
title: "练习 3 - 使用 Playwright MCP 服务器测试功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：智能体模式][previous-lesson] · [下一课：自定义智能体 →][next-lesson]

你刚使用智能体模式构建了筛选功能。在创建拉取请求前，应确认它确实能在浏览器中运行。无需亲自逐项操作，而是连接 **Playwright MCP 服务器**，让 Copilot 驱动真实浏览器测试功能，然后发布分支并创建 PR。

在本练习中，你将：

- 了解 Model Context Protocol (MCP)以及 MCP 服务器如何为 Copilot 扩展新工具，
- 将 Playwright MCP 服务器添加到工作区，
- 请 Copilot 使用它在浏览器中手动测试筛选功能，
- 发布分支并为筛选工作创建拉取请求。

## 什么是 Model Context Protocol (MCP)？

智能体模式能够接触编辑器之外的资源时会更加强大。Model Context Protocol (MCP)正是 Copilot 实现这一能力的方式：它为智能体与外部工具和服务通信提供标准方法。

![图示智能体模式的内部工作方式，以及它如何通过 MCP 服务器和 VS Code扩展提供的工具与上下文、LLM 和工具交互](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/)为 AI 智能体提供了与外部工具和服务通信的方式。通过 MCP，AI 智能体可以实时通信，以访问最新信息（使用资源）并代你执行操作（使用工具）。

这些工具和资源通过 MCP 服务器访问；MCP 服务器充当 AI 智能体与外部工具和服务之间的桥梁。MCP 服务器负责管理 AI 智能体与外部工具（例如现有 API 或本地工具，如 npm 包）之间的通信。每个 MCP 服务器代表一组 AI 智能体可访问的工具和资源。

常见的现有 MCP 服务器包括：

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**：提供用于管理 GitHub 存储库的 API。智能体可使用它创建存储库、更新现有存储库，以及管理议题和拉取请求。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**：使用 Playwright 提供浏览器自动化功能，可导航网页、填写表单和选择按钮。

还有许多其他 MCP 服务器，可提供不同工具和资源。GitHub 维护了一个 [MCP registry](https://github.com/mcp)，以改善发现和生态贡献。

> [!CAUTION]
> 对 MCP 服务器应采用与项目其他依赖项相同的安全态度。使用前，请仔细审查源代码、验证发布者，并考虑安全影响。只使用可信服务器，并谨慎授予对敏感资源或操作的访问权限。

## 审查 MCP 配置

`.vscode/mcp.json`配置了此 VS Code 工作区可用的 MCP 服务器。

1. 在 Codespace 中打开 `.vscode/mcp.json`。
2. 应能看到已配置的 `github`服务器：

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

此 `github`条目随项目模板提供，这也是 Copilot 能在上一练习中读取待办议题的原因。它使用[远程 GitHub MCP 服务器][remote-github-mcp-server]，无需在本地安装；VS Code 会通过 HTTP连接，首次使用工具时可向 GitHub 验证身份。

## 添加 Playwright MCP 服务器

下面添加第二个服务器。[Playwright MCP 服务器][playwright-mcp-server]为 Copilot 提供可控制的浏览器，这正是测试功能所需的工具。

1. 在 `.vscode/mcp.json`中，在 `github`旁边添加 `playwright`条目，使文件如下：

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. 保存文件。

与远程 `github`服务器不同，`playwright`是**本地**服务器：VS Code通过运行 `npx @playwright/mcp@latest`在你的机器上启动它。`--headless`标志让 Playwright 在没有可见窗口的情况下运行浏览器，这是 Codespace 中没有桌面的环境所必需的。

> [!NOTE]
> Tailspin Toys 项目已使用 Playwright进行端到端测试，因此通常已安装浏览器。如果 Copilot 报告缺少浏览器，请让它运行 `npx playwright install chromium`后重试。

## 启动并信任服务器

VS Code按需启动 MCP 服务器：Copilot 第一次需要服务器工具时，VS Code会启动它并询问你是否信任。

1. 在 `.vscode/mcp.json`中，`playwright`条目上方会出现 **Start**操作。选择它以立即启动服务器并确认配置正确。
2. 如果 VS Code询问是否信任服务器，请审查配置并选择信任，以便服务器启动。

手动启动是可选的；如果跳过此步骤，下一步 Copilot 首次需要工具时，VS Code会启动服务器并提示你信任。

## 测试筛选功能

[Playwright MCP 服务器][playwright-mcp-server]为 Copilot 提供了可驾驶的真实浏览器。智能体可以打开页面、导航、应用筛选并读取结果，不必由你亲自逐项操作，然后向你总结结果。这是确认功能符合预期且无需离开对话的最快方式。

底层中，Playwright MCP 服务器读取页面的[无障碍树][playwright-mcp-server]，而不是依赖截图。这意味着智能体会像辅助技术一样根据结构化、带标签的元素（按钮、链接、列表项）进行推理；快速功能检查因此也能兼作轻量无障碍检查。

服务器已连接且应用正在运行后，请 Copilot 检验刚构建的筛选功能：

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot 会通过 Playwright MCP 服务器启动浏览器、逐步执行并报告发现。请将摘要与议题中的验收标准对照；如果发现问题，请提出后续问题或让它修复代码，再创建拉取请求。

> [!NOTE]
> 此测试要求应用运行在 `http://localhost:4321`。如果已停止开发服务器，请先重新启动，再发送提示。首次使用 Playwright MCP 服务器时，Copilot可能需要下载浏览器；如果报告浏览器缺失，请让它运行 `npx playwright install chromium`后重试。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## 发布分支并创建拉取请求

确认功能正常后，即可创建拉取请求 (PR)，供团队审查。第一步是发布 `filtering-vscode`分支。

1. 在 Codespace 中打开 **Source Control**面板，并审查 Copilot 所做的更改。
2. 选择 **+**图标暂存更改。
3. 使用 **Sparkle**按钮生成提交消息。

   ![Screenshot of the Source Control panel showing the changes made](../../../_images/ex3-source-control-changes.png)

4. 选择 **Publish**将分支推送到存储库。

## 创建拉取请求

创建拉取请求的方法有很多，例如通过 github.com 或 GitHub 命令行界面 (CLI)。既然正在使用 GitHub Copilot，不妨让它代为创建 PR！它可以找到相关议题并创建关联的 PR。

1. 打开 Copilot Chat 面板，并选择 **New Chat**开始新会话。
2. 确信智能体下拉菜单已选择 **Agent**，以便 Copilot 使用 GitHub 工具。
3. 请 Copilot 创建 PR：

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 根据提示选择 **Continue**，允许 Copilot 收集信息并执行操作。首次使用 GitHub 工具时可能会提示验证 GitHub；按提示授权即可。
5. 留意 Copilot 如何搜索议题、找到正确议题并创建 PR。
6. 选择 Copilot 生成的链接审查拉取请求，但暂时**不要合并**。

## 总结与后续步骤

恭喜！在本练习中，你：

- 了解了 Model Context Protocol (MCP)以及 MCP 服务器如何为 Copilot 扩展新工具，
- 将 Playwright MCP 服务器添加到工作区，
- 使用它在浏览器中手动测试筛选功能，再交付，
- 发布分支并为筛选工作创建拉取请求。

你使用 MCP 服务器**测试**了功能，但 MCP 只是扩展 Copilot 的一种方式。接下来，[创建自定义智能体][next-lesson]以简化无障碍审查等聚焦任务。

## 资源

- [什么是 MCP，为什么所有人都在讨论它？][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code 中的 MCP 服务器][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
