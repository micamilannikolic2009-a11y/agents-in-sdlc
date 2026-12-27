---
title: "练习 1 - 自定义说明（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：智能体模式 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，或者 Copilot 应了解背景信息，就应确保该上下文可被访问。向 Copilot 共享特定上下文有多种方式，其中关键方法是[说明文件][instruction-files]：它们为 Copilot 提供代码生成指导。

在本练习中，你将：

- 探索项目级上下文、编码指南和文档标准如何通过存储库自定义说明及路径限定说明传递给 Copilot，
- 在现有说明下生成筛选功能的第一个数据片段（出版社辅助函数），
- 向 `.github/copilot-instructions.md`添加新的存储库级标准，
- 重新运行相同提示，观察生成代码采用新标准，
- 提交说明更新和筛选片段到 `main`，以便下一练习的 Copilot 使用更新后的指导。

> [!CAUTION]
> 生成的代码可能偏离部分既定标准。Copilot 具有非确定性。本练习的重点是在更新说明后观察行为变化趋势，而不是逐字符匹配输出。

## 说明文件

### 场景

作为优秀的开发团队，Tailspin Toys 为开发实践制定了一套指南和要求，包括：

- 数据层始终需要单元测试。
- UI 应采用深色模式并具有现代感。
- 应通过 TSDoc 文档注释在代码中添加文档。
- 应在每个文件顶部添加注释块，说明该文件的用途。

通过说明文件，你可以确保 Copilot 获得所需信息，按照上述实践执行任务。

### 自定义说明

自定义说明允许你向 Copilot 提供上下文和偏好，使它更好地理解你的编码风格和需求。这项强大功能可以帮助你获得更相关的建议和代码片段。你可以指定首选编码规范、库以及希望使用的注释类型。说明既可应用于整个存储库，也可针对特定文件类型提供任务级上下文。

说明文件有两种：

- `.github/copilot-instructions.md`：发送给 Copilot 的单个说明文件，适用于存储库中的每次请求。应包含大多数聊天或 CLI 请求都适用的项目级信息，例如技术栈、项目概述、最佳实践和全局指导。
- `.github/instructions/*.instructions.md`：可为特定任务或文件类型创建，例如 TypeScript 或 Astro，也可用于创建 UI 组件或一组新的单元测试。

> [!NOTE]
> 在 IDE 中工作时，说明文件只用于 Copilot Chat 生成代码，不用于代码补全或下一处编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云智能体在生成代码时都会使用存储库级说明和带有 `applyTo` frontmatter 的 `*.instructions.md` 文件。
>
> Copilot 最终还支持[使用其他标准的说明文件][custom-instructions-support]，包括 AGENTS.md 和 CLAUDE.md。

### 管理说明文件的最佳实践

创建说明文件的完整讨论超出了本研讨会范围。但示例项目中的示例提供了具代表性的方法。总体而言：

- 将 `copilot-instructions.md`保持在项目级指导范围，例如项目用途、结构和全局编码标准。
- 使用 `*.instructions.md`为文件类型（单元测试、Astro 组件、数据层）或特定任务提供明确说明。
- 使用自然语言。指导应清晰，并提供代码应当和不应当是什么样子的示例。

与使用 AI 没有唯一标准方式一样，创建说明文件也没有唯一方式。通过实验可找到最适合项目的方式。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应维护完善的说明文件集合。探索本项目中的说明时，你可能会注意到多种任务已有说明，包括 [UI 更新][ui-instructions]和 [Astro][astro-instructions]。
>
> Copilot 也能帮助生成说明文件；每个使用界面略有不同。例如 VS Code 中可使用 **Configure Chat → Generate Agent Instructions**，Copilot CLI 中可使用 `/init`，具体见当前实践路径的相关课程。
>
> 想寻找模板或起点？可探索 [awesome-copilot][awesome-copilot]，其中包含说明文件、自定义智能体和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 在项目中探索自定义说明文件

花一点时间阅读此存储库附带的说明文件：其中有一个核心 `copilot-instructions.md`，以及用于各种任务的多个 `*.instructions.md` 文件。可在编辑器或 GitHub 网页界面中打开它们。

1. 打开 `.github/copilot-instructions.md`。
2. 查看该文件的项目简介，以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。留意 **Code standards** 下的嵌套 **GitHub Actions Workflows**指导。这些内容适用于所有 Copilot 交互。
3. 打开 `.github/instructions`文件夹并浏览。你会看到 Astro 文件、Drizzle 数据层、测试等说明。
4. 打开 `.github/instructions/unit-tests.instructions.md`。留意顶部的 `applyTo` 字段，它使用相对存储库根目录的 glob 确定说明适用范围。例如，任何 TypeScript 测试文件（匹配 `**/*.test.ts`）都会应用该说明。
5. 留意为当前项目创建单元测试所设定的说明。
6. 最后打开 `.github/instructions/drizzle.instructions.md`并滚动到底部。留意其中指向其他说明文件（如 `unit-tests.instructions.md`）及现有项目文件的链接。这样可以将大型说明拆分为较小的可复用部分，并在生成代码时指向可参考的示例（其中路径相对于说明文件，而不是存储库根目录）。

> [!NOTE]
> `copilot-instructions.md`中的 **Code formatting requirements** 部分记录了项目的编码标准，但尚未要求在代码中编写文档。下一步将添加 TSDoc 文档注释和文件注释头的规则。

## 为更改创建分支

下面遵循一些最佳实践，为更改创建分支。

1. 从上一课的 Codespace 返回。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开新终端。
3. 创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 在更新说明前使用 Copilot Chat

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面练习前，请返回 Codespace，打开 Copilot Chat 面板，并选择 **New Chat**开始干净的对话。模式和模型选择因练习而异，具体步骤会在需要时说明。

要观察自定义说明的影响，请先在现有说明文件下发送提示。稍后更新说明并重新发送相同提示，观察差异。

1. 关闭之前练习中打开的编辑器标签页，使 Copilot只读取所需上下文。
2. 打开 `src/lib/publishers.ts`，使 Copilot 知道辅助函数应位于何处。
3. 在 Chat 视图的智能体下拉菜单中选择 **Agent**，让 Copilot 应用文件更改。

   ![Screenshot showing the agent picker in the Chat view.](../../../_images/shared-chat-mode-selector.png)

4. 发送以下提示：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot 会探索项目并应用代码更新，通常会涉及辅助函数文件及其测试。
6. 留意提议的辅助函数是一个类型化函数，它以 `db`客户端作为第一个参数，并返回类型化的出版社数组；这是来自 `.github/instructions/drizzle.instructions.md`中的数据层约定（适用于 `src/lib/*.ts`）。
7. 留意提议的代码缺少 TSDoc 文档注释和文件级注释头。

> [!CAUTION]
> Copilot 具有概率性，即使未明确要求，也可能添加文档注释。如果发生这种情况也没问题；说明更新后的一致性改善仍然是本练习的重点。

## 添加新的存储库标准

如前所述，`.github/copilot-instructions.md`旨在向 Copilot 提供项目级信息。下面记录存储库编码标准，以改善代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分，通常位于第 27 行附近。留意该部分记录的编码标准，但尚无内部文档规则，这正是生成的辅助函数缺少文档注释的原因。
3. 在现有标准下方添加以下 Markdown，要求 Copilot 添加文件注释头和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 与上一课一样，说明文件可以位于存储库级（`.github/copilot-instructions.md`）以提供全局指导，也可以是用于特定语言、文件类型或任务的 `*.instructions.md` 文件。对于刚添加的文档注释规则，存储库级文件是合适位置。

## 重新运行提示并观察变化

1. 返回 Copilot Chat，并选择 **New Chat**清空对话。
2. 再次打开 `src/lib/publishers.ts`，让 Copilot 聚焦于正确的文件。
3. 发送与之前相同的提示：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 留意提议的文件现在以类似以下注释块开头：

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 留意提议的函数现在包含类似以下的 TSDoc 注释：

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

你刚刚引导 Copilot 遵循新的项目标准，并将其应用于下一练习将依赖的实际代码。

## 提交说明并推送分支

说明文件与存储库中的其他资产一样，应使用与其他项目内容相同的源代码管理方式管理。下面提交并推送分支。

1. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开新终端。
2. 在终端中运行以下命令，确认说明更新和辅助函数更改：

   ```bash
   git status
   ```

3. 暂存并提交说明更新以及 Copilot 为辅助函数基础修改的所有文件：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # 如果 git status 显示其他支持性更新（例如测试），也将这些文件添加到暂存区。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 将分支推送到存储库：

   ```bash
   git push -u origin custom-instructions
   ```

## 创建并合并拉取请求

分支推送后，应创建拉取请求，并将它关联到待办事项中的文档标准议题。虽然可手动处理，但可以让 Copilot 使用项目已连接的 GitHub 工具代为完成：查找议题、创建 PR，并在合适时合并。

> [!NOTE]
> 这是 Copilot 首次为你执行 GitHub 操作。项目模板已将 GitHub 工具连接到工作区，无需额外设置；首次使用某个工具时，VS Code可能提示登录 GitHub。按提示授权即可。下一课会了解这种连接（Model Context Protocol）的工作方式。

1. 在 Codespace 中打开 Copilot Chat。
2. 按 <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）打开 Copilot Chat，并确保智能体选择器中已选择 **Agent**。
3. 请 Copilot 查找与说明文件更新相关的议题，并从当前分支创建 PR；描述说明更新以及新增加的出版社辅助函数基础：

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot 开始查找议题并创建 PR。
5. 提示 **Allow** Copilot 代你执行 GitHub 操作时，审查命令并在适当情况下选择 **Allow**。
6. PR 创建后，请 Copilot 合并 PR，并使用以下提示将本地分支切回 main：

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. 提示 **Allow** Copilot 代你执行 GitHub 操作及运行 shell 命令时，审查并在适当情况下选择 **Allow**。

借助 GitHub Copilot，你已创建并合并一个拉取请求！

## 总结与后续步骤

你探索了 Copilot 如何从说明文件获取上下文，然后在 VS Code 中使用 Copilot Chat：

- 发送代码生成提示，并观察现有说明下 Copilot 产生的结果，
- 向 `.github/copilot-instructions.md`添加新的存储库级标准，
- 重新运行相同提示，并观察提议的代码采用新标准，
- 提交说明更新和辅助函数基础到 `main`，以便下一练习继续构建。

接下来，在 [智能体模式][next-lesson]中应用这些说明，让 Copilot 跨代码库添加新功能。

## 资源

- [GitHub Copilot 自定义说明文件][instruction-files]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [编写更好自定义说明的 5 个技巧][copilot-instructions-five-tips]
- [GitHub Copilot 个人自定义说明][personal-instructions]
- [Awesome Copilot — 说明文件、自定义智能体和其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
