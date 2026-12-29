---
title: "练习 0：先决条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在开始 Copilot cloud agent 练习之前，需要准备环境。你将创建 Tailspin Toys 仓库的副本，并启动一个可以编辑指令文件、审查云代理生成内容的 [Codespace][codespaces]。

## 设置实验仓库

要创建用于编写代码的仓库副本，请从[模板][template-repository]创建实例。新实例包含实验所需的全部文件，你将在练习中使用它。

1. 在新浏览器窗口中打开 [Tailspin Toys 模板][tailspin-template]。
2. 在实验仓库页面选择 **Use this template**，创建仓库副本，然后选择 **Create a new repository**。

    ![Use this template 按钮](../../../_images/ex0-use-template.png)

3. 如果正在参加由 GitHub 或 Microsoft 主导的研讨会，请按照导师提供的说明操作。否则，请在你有权使用 GitHub Copilot 的组织中创建新仓库。

    ![输入仓库模板设置](../../../_images/ex0-repository-settings.png)

4. 记下所创建的仓库路径（**organization-or-user-name/repository-name**），稍后实验中会用到。

## 创建 Codespace

接下来使用 Codespace 完成实验练习。

[GitHub Codespaces][codespaces]是一种云端开发环境，可以直接在浏览器中编写、运行和调试代码。它提供功能完整的 IDE，并支持多种编程语言、扩展和工具。

1. 打开新建的仓库。
2. 选择绿色的 **Code** 按钮。

    ![选择 Code 按钮](../../../_images/ex0-code-button.png)

3. 选择 **Codespaces** 标签页，然后选择 **+** 按钮创建新的 Codespace。

    ![创建新的 Codespace](../../../_images/ex0-create-codespace.png)

创建 Codespace 可能需要几分钟，但仍然比手动安装所有服务快得多！可利用这段时间探索 GitHub Copilot 的其他功能。

> [!CAUTION]
> 未来练习中会返回此 Codespace。目前请将它保留在浏览器标签页中。

> [!NOTE]
> 本研讨会可在 Codespace 或本地 [开发容器][dev-containers]中运行。两者都能确保环境包含顺利体验所需的全部前置条件。如果希望在本地运行，请在 VS Code 中打开克隆仓库，并在提示时选择 **Reopen in Container**。VS Code 会构建与 Codespace 相同的开发容器。

## 总结

恭喜，你已创建实验仓库副本！你也已开始创建 Codespace，稍后将使用它与 Copilot cloud agent 协作。

## 下一步

下面添加 cloud agent 遵循的自定义指令。继续学习[练习 1 - 自定义指令][next-lesson]。

## 资源

- [GitHub Codespaces 概述][codespaces]
- [从模板创建仓库][template-repository]
- [Codespaces 入门][codespaces-quickstart]

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
