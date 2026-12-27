---
title: "练习 1 - 自定义说明（云智能体）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：Copilot 云智能体 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，或者 Copilot 应了解背景信息，就应确保该上下文可被访问。[说明文件][instruction-files]正是提供此类指导的方式，使 Copilot 不仅理解你想让它做什么，还理解你希望它如何完成。

在本练习中，你将：

- 探索项目级上下文、编码指南和文档标准如何通过存储库自定义说明及路径限定说明传递给 Copilot，
- 向 `.github/copilot-instructions.md`添加一项新的存储库级标准。

> [!NOTE]
> 与 VS Code 和 CLI 实践路径不同，此处不会运行前后对比提示。Copilot 云智能体在 GitHub 上异步处理议题，因此很难实时并排展示影响。稍后审查云智能体创建的拉取请求时，你会看到说明文件产生的影响。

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

## 添加新的存储库标准

接下来是本练习唯一的编辑操作：添加一条项目级规则，要求文档以 TSDoc 文档注释和文件级注释头的形式写在代码中。稍后分配议题时，云智能体会读取这些内容。

在编辑前，先设置一个分支（云智能体会从议题目标分支读取说明，但应仍然干净地提交更改）：

1. 在 Codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

如前所述，`.github/copilot-instructions.md`旨在向 Copilot 提供项目级信息。下面记录存储库编码标准，以改善代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分，通常位于第 27 行附近。留意该部分记录的编码标准，但尚无内部文档规则，这正是生成的辅助程序缺少文档注释的原因。
3. 在现有标准下方添加以下 Markdown，要求 Copilot 添加文件注释头和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 与上一课一样，说明文件可以位于存储库级（`.github/copilot-instructions.md`）以提供全局指导，也可以是用于特定语言、文件类型或任务的 `*.instructions.md` 文件。对于刚添加的文档注释规则，存储库级文件是合适位置。

## 提交、推送并合并说明更新

云智能体从议题目标分支读取说明文件。下一个练习将议题分配给 Copilot 时，它会从 `main`创建分支，因此说明更改必须进入 `main`才能被读取。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud`到 `main`的拉取请求并合并。此后，云智能体处理下一个练习中的议题时会读取这些说明。

> [!TIP]
> 如果希望在本研讨会中直接使用 `main`，也可以跳过分支并直接提交到 `main`。此处保留分支步骤，是为了让研讨会贴近真实项目的处理方式。

## 总结与后续步骤

你探索了 Copilot 如何从说明文件获取上下文，并向 `.github/copilot-instructions.md`添加了新的存储库级标准。在本实践路径剩余部分的拉取请求中，你会看到该标准的应用。

接下来，[将第一个议题分配给 Copilot 云智能体][next-lesson]。

## 资源

- [GitHub Copilot 自定义说明文件][instruction-files]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [编写更好的自定义说明的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot — 说明文件、自定义智能体和其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
