---
title: "练习 0：先决条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 Copilot 云智能体练习前，需要准备好环境。你将创建自己的 Tailspin Toys 存储库副本并启动一个 [Codespace][codespaces]，以编辑说明文件并审查云智能体生成的工作。

## 设置实验存储库

要创建用于编写代码的存储库副本，请基于[模板][template-repository]创建实例。新实例包含实验所需的全部文件，你将在练习中使用它。

1. 在新浏览器窗口中打开 [Tailspin Toys 模板][tailspin-template]。
2. 在实验存储库页面选择 **Use this template** 按钮，创建自己的存储库副本，然后选择 **Create a new repository**。

    ![Use this template button](../../../_images/ex0-use-template.png)

3. 如果你正在参加由 GitHub 或 Microsoft 主导的活动，请遵循导师提供的说明；否则，可在有权使用 GitHub Copilot 的组织中创建新存储库。

    ![Input the repository template settings](../../../_images/ex0-repository-settings.png)

4. 记下所创建的存储库路径（**organization-or-user-name/repository-name**），后续实验会用到它。

## 创建 Codespace

接下来使用 Codespace 完成实验。

[GitHub Codespaces][codespaces]是一种基于云的开发环境，可让你直接在浏览器中编写、运行和调试代码。它提供功能完整的 IDE，并支持多种编程语言、扩展和工具。

1. 打开新创建的存储库。
2. 选择绿色的 **Code** 按钮。

    ![Select the Code button](../../../_images/ex0-code-button.png)

3. 选择 **Codespaces** 标签，并选择 **+** 按钮创建新的 Codespace。

    ![Create a new codespace](../../../_images/ex0-create-codespace.png)

Codespace 创建通常需要几分钟，比手动安装所有服务快得多。可以利用等待时间探索 GitHub Copilot 的其他功能。

> [!CAUTION]
> 后续练习会再次使用此 Codespace。暂时先在浏览器标签页中保持它打开。

> [!NOTE]
> 本研讨会可在 Codespace 或本地 [开发容器][dev-containers]中运行。两者都能确保环境具备顺畅体验所需的前置条件。如果希望在本地运行，请在 VS Code 中打开克隆的存储库，并在提示时选择 **Reopen in Container**；VS Code 会构建相同的开发容器。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## 总结

恭喜，你已创建实验存储库副本，并开始创建将与 Copilot 云智能体协作使用的 Codespace。

## 下一步

下面添加云智能体遵循的自定义说明。继续学习 [练习 1 - 自定义说明][next-lesson]。

## 资源

- [GitHub Codespaces 概览][codespaces]
- [从模板创建存储库][template-repository]
- [Codespaces 入门][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
