---
title: "课程 0 - 先决条件"
description: "创建 Tailspin Toys 的个人副本，并为 Copilot CLI研讨会准备 GitHub Codespace。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

开始 Copilot CLI课程前，需要完成环境准备。你将创建 Tailspin Toys仓库的个人副本，并启动一个[Codespace][codespaces]。下一课会在其集成终端中安装并运行 Copilot CLI。

在本课程中，你将：

- 从模板创建 Tailspin Toys项目的个人副本；
- 创建 Codespace并确认项目已就绪。

## 设置实验仓库

你将使用自己的 Tailspin Toys项目副本。现在从[模板仓库][tailspin-template]创建。新仓库包含实验所需的全部文件。

1. 在新浏览器窗口中打开 [Tailspin Toys模板][tailspin-template]。
2. 选择 **Use this template**，再选择 **Create a new repository**。
3. 如果正在参加由 GitHub或 Microsoft主导的研讨会，请遵循导师说明。否则，请在有权使用 GitHub Copilot的组织中创建仓库。
4. 记下仓库路径（`organization-or-user-name/repository-name`），后续会用到。

> [!NOTE]
> 从模板创建仓库时会自动创建 GitHub issues待办事项。整个研讨会都会使用这些 issue，无需自行创建。

请使用研讨会模板的新副本，其中包含仓库指令、应用代码、测试、`quality-checks`技能和待办事项。如果使用旧副本，请向主持人确认所需文件是否齐全。

## 创建 Codespace

接下来使用 Codespace完成研讨会。

[GitHub Codespaces][codespaces]是一种云端开发环境，可直接在浏览器中编写、运行和调试代码，并提供支持多种编程语言、扩展和工具的完整编辑器。

1. 打开新建的仓库。
2. 选择 **Code**。
3. 选择 **Codespaces**标签页，再选择 **Create codespace on main**。
4. 等待 Codespace设置完成。模板会安装项目依赖、Playwright Chromium和本地数据库。
5. 如果看到“Do you trust the authors of the files in this folder?”提示，选择 **Trust Folder & Continue**。
6. 在仓库根目录打开终端并启动应用：

   ```bash
   npm run dev
   ```

7. 当 Codespaces报告端口 `4321`可用时，选择 **Open in Browser**并确认 Tailspin Toys网站已加载。
8. 返回终端，按 <kbd>Ctrl</kbd>+<kbd>C</kbd>停止开发服务器。

## 总结和后续步骤

环境已准备完成！在本课程中，你：

- 从模板创建了 Tailspin Toys项目的个人副本；
- 创建了 Codespace并确认项目已就绪。

接下来，将在 Codespace中[安装 GitHub Copilot CLI][next-lesson]并使用 GitHub账户验证。

## 资源

- [GitHub Codespaces概述][codespaces]
- [从模板创建仓库][template-repository]
- [Codespaces入门][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-install-copilot-cli/
[codespaces]: https://github.com/features/codespaces
