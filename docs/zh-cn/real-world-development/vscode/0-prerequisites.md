---
title: "练习 0：先决条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 VS Code 练习前，需要准备好环境。你将创建自己的 Tailspin Toys 存储库副本、启动一个可用的 [Codespace][codespaces]，并确认编辑器中的 GitHub Copilot Chat 已正常运行。

## 设置实验存储库

要创建用于编写代码的存储库副本，请基于[模板][template-repository]创建实例。新实例包含实验所需的全部文件，你将在练习中使用它。

1. 在新浏览器窗口中打开 [Tailspin Toys 模板][tailspin-template]。
2. 在实验存储库页面选择 **Use this template** 按钮，创建自己的存储库副本，然后选择 **Create a new repository**。

    ![Use this template button](../../../_images/ex0-use-template.png)

3. 如果你正在参加由 GitHub 或 Microsoft 主导的活动，请遵循导师提供的说明；否则，可在有权使用 GitHub Copilot 的组织中创建新存储库。

    ![Input the repository template settings](../../../_images/ex0-repository-settings.png)

4. 记下所创建的存储库路径（**organization-or-user-name/repository-name**），后续实验会用到它。

> [!NOTE]
> **待办事项已准备好**
>
> 从模板创建存储库时，会自动创建一组 GitHub议题。整个研讨会都会使用这些议题，无需自行创建。

## 创建 Codespace

接下来使用 Codespace 完成实验。

[GitHub Codespaces][codespaces]是一种基于云的开发环境，可让你直接在浏览器中编写、运行和调试代码。它提供功能完整的 IDE，并支持多种编程语言、扩展和工具。

1. 打开新创建的存储库。
2. 选择绿色的 **Code** 按钮。
3. 选择 **Codespaces**标签，并选择 **+** 按钮创建新的 Codespace。

    ![Create a new codespace](../../../_images/ex0-create-codespace.png)

Codespace 创建通常需要几分钟，比手动安装所有服务快得多。可以利用等待时间探索 GitHub Copilot 的其他功能。

> [!CAUTION]
> 后续练习会再次使用此 Codespace。暂时先在浏览器标签页中保持它打开。

> [!NOTE]
> 本研讨会可在 Codespace 或本地 [开发容器][dev-containers]中运行。两者都能确保环境具备顺畅体验所需的前置条件。如果希望在本地运行，请在 VS Code 中打开克隆的存储库，并在提示时选择 **Reopen in Container**；VS Code 会构建相同的开发容器。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## 使用 GitHub Copilot Chat 和智能体模式

要访问 GitHub Copilot Chat 智能体模式，需要在 IDE 中安装 GitHub Copilot Chat 扩展；使用 GitHub Codespace 时通常已安装。

> [!TIP]
> 如果未安装 GitHub Copilot Chat 扩展，可[从 Visual Studio Code Marketplace 安装][copilot-chat-extension]。也可在 Visual Studio Code 中打开扩展视图，搜索 **GitHub Copilot Chat**，然后选择 **Install**。

安装扩展后，可能需要使用 GitHub 账户进行身份验证才能启用。

1. 返回 Codespace。
2. 如果编辑器右侧看不到 Copilot Chat，请选择 Codespace 顶部的 **Copilot Chat**图标。
3. 在 Copilot Chat 窗口中输入类似 “Hello world” 的消息并按 Enter。这应能激活 Copilot Chat。
4. 如果尚未验证身份，系统会提示登录 GitHub 账户。按提示完成身份验证。

    ![Example of Copilot Chat authentication prompt](../../../_images/ex1-copilot-authentication.png)

5. 验证后，应能看到 Copilot Chat 窗口。

## 总结

恭喜，你已创建实验存储库副本，并开始创建用于编写代码的 Codespace。

## 下一步

下面让 Copilot 开始工作。继续学习 [练习 1 - 自定义说明][next-lesson]，向 Copilot 传授项目约定。

## 资源

- [GitHub Codespaces 概览][codespaces]
- [从模板创建存储库][template-repository]
- [Codespaces 入门][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
