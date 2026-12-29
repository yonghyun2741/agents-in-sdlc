---
title: "练习 0：先决条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在开始 VS Code 练习前，需要准备环境。你将创建 Tailspin Toys 仓库的副本，启动用于工作的 [Codespace][codespaces]，并确认编辑器中的 GitHub Copilot Chat 正常运行。

## 设置实验仓库

要创建用于编写代码的仓库副本，请从[模板][template-repository]创建实例。新实例包含实验所需文件，你将在练习中使用它。

1. 在新浏览器窗口中打开 [Tailspin Toys 模板][tailspin-template]。
2. 在实验仓库页面选择 **Use this template**，创建自己的仓库副本，然后选择 **Create a new repository**。

   ![Use this template 按钮](../../../_images/ex0-use-template.png)

3. 如果正在参加由 GitHub 或 Microsoft 主导的研讨会，请遵循导师说明。否则，可在有权使用 GitHub Copilot 的组织中创建仓库。

   ![输入仓库模板设置](../../../_images/ex0-repository-settings.png)

4. 记下仓库路径（**organization-or-user-name/repository-name**），稍后会用到。

> [!NOTE]
> **待办事项已经准备好**
>
> 从模板创建仓库时会自动创建 GitHub issues 待办事项，之后会直接使用，无需自行创建。

## 创建 Codespace

接下来使用 Codespace 完成实验练习。[GitHub Codespaces][codespaces]是一种云端开发环境，可直接在浏览器中编写、运行和调试代码，并支持多种语言、扩展和工具。

1. 打开新建的仓库。
2. 选择绿色的 **Code** 按钮。

   ![选择 Code 按钮](../../../_images/ex0-code-button.png)

3. 选择 **Codespaces** 标签页，并选择 **+** 创建新的 Codespace。

   ![创建新的 Codespace](../../../_images/ex0-create-codespace.png)

创建可能需要几分钟，但仍然比手动安装所有服务快得多。可利用这段时间探索 GitHub Copilot。

> [!CAUTION]
> 未来练习中会返回此 Codespace。目前请将它保留在浏览器标签页中。

> [!NOTE]
> 本研讨会可在 Codespace 或本地[开发容器][dev-containers]中运行。两者都能确保环境包含所需前置条件。如果希望在本地运行，请在 VS Code 中打开克隆仓库，并在提示时选择 **Reopen in Container**。

## 使用 GitHub Copilot Chat 和代理模式

要使用 GitHub Copilot Chat代理模式，需要在 IDE 中安装 GitHub Copilot Chat扩展；使用 GitHub Codespace时通常已安装。

> [!TIP]
> 如果尚未安装，可从 [Visual Studio Code Marketplace][copilot-chat-extension]安装。也可打开扩展视图，搜索 **GitHub Copilot Chat**，然后选择 **Install**。

安装后可能需要使用 GitHub账户登录：

1. 返回 Codespace。
2. 如果编辑器右侧未显示 Copilot Chat，请选择 Codespace顶部的 **Copilot Chat**图标。
3. 在 Copilot Chat窗口输入“Hello world”并按 Enter，以激活聊天。
4. 如未登录，按照提示登录 GitHub账户。

   ![Copilot Chat身份验证提示示例](../../../_images/ex1-copilot-authentication.png)

5. 验证后，应能看到 Copilot Chat窗口。

## 总结

恭喜，你已创建实验仓库副本，并开始创建 Codespace，稍后编写代码时会使用它。

## 下一步

下面让 Copilot开始工作。继续学习[练习 1 - 自定义指令][next-lesson]，教它遵循项目约定。

## 资源

- [GitHub Codespaces概述][codespaces]
- [从模板创建仓库][template-repository]
- [Codespaces入门][codespaces-quickstart]

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
