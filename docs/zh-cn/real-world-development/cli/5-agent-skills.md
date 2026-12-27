---
title: "第 5 课 - 自定义并使用 quality-checks 技能"
description: "探索现有的 quality-checks 技能、自定义其报告格式，并使用它验证筛选功能。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

编写代码只是工作的一部分。我们已经能够手动验证代码，并使用说明文件确保它遵循标准。但测试、lint 和持续集成 (CI) 中的其他环节呢？

这些类型的任务最适合使用**智能体技能**！技能帮助 Copilot 理解如何运行此类操作。

在本课中，你将：

- 探索现有的 `quality-checks`技能。
- 自定义结果格式。
- 重新加载并运行技能。

## 场景

Tailspin Toys 使用 `quality-checks`技能运行单元测试、lint 和类型检查。团队希望改进报告，使结果更易于阅读。

## 说明、脚本和资源

智能体技能将可复用的任务说明、可执行脚本和支持资源打包在一起，并按需由智能体加载。从核心来看，技能是一个以技能名命名的文件夹，其中包含名为 `SKILL.md`的 Markdown 文件。该 Markdown 使用包含 `name`和 `description`的 frontmatter 定义技能用途、概述其功能，并说明何时调用。文件夹还可以包含技能调用时使用的脚本和其他资源子文件夹。

> [!NOTE]
> 技能并不要求额外的文件夹或文件。Tailspin Toys 的 `quality-checks`技能只包含 `SKILL.md`，因为它使用项目现有命令。

技能可以位于项目的 `.github/skills`文件夹中，成为团队共享和复用的存储库资源，也可以位于用户技能目录 `~/.copilot/skills`中。

## 探索技能

下面探索 Tailspin Toys 团队创建的 `quality-checks`技能，它用于运行单元测试、lint 和类型检查。

1. 返回 Codespace，并在 Codespaces编辑器中打开 `.github/skills/quality-checks/SKILL.md`。
2. 阅读顶部的 `name`和 `description`。描述帮助 Copilot理解何时调用技能。
3. 阅读说明，留意它如何指导 Copilot执行测试和 lint。
4. 留意技能中尚未包含 **Results output formatting**部分。

## 在修改前运行技能

可通过 Copilot CLI直接调用技能，也可使用自然语言调用。下面请 Copilot运行技能中的三项检查。

1. 返回处于 Interactive 模式的筛选对话。
2. 使用以下提示：

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 留意末尾的报告。

## 自定义报告

我们希望获得更好的报告，说明运行了什么、是否成功，以及工具实际报告了什么。下面更新技能以创建该报告！

1. 返回 `.github/skills/quality-checks/SKILL.md`。
2. 在文件末尾添加以下部分：

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. 文件会自动保存。

## 运行更新后的技能

更改完成后，观察它实际运行！Copilot CLI可以在不重启对话的情况下重新加载已编辑的技能。

1. 输入：

   ```plaintext
   /skills reload
   ```

2. 使用与之前完全相同的提示：

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 留意末尾报告，并与第一份报告比较。

## 总结与后续步骤

你已自定义并使用了现有智能体技能。在本课中，你：

- 探索了用于单元测试、lint 和类型检查的 `quality-checks`技能。
- 自定义了结果格式。
- 重新加载并运行了技能。

此更改将随筛选功能进入功能 PR。接下来，你将允许 Copilot直接通过 [Playwright MCP服务器][next-lesson]与网站交互。

## 更多技能示例

以下社区示例仅供参考，不是附加任务：

- [Agent Skills规范][skill-spec]
- [贡献工作流：make-repo-contribution][contribution-example]
- [需求文档：prd][prd-example]
- [图表和捆绑导出脚本：drawio][drawio-example]
- [浏览器测试：webapp-testing][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
