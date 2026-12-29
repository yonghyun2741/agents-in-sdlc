---
title: "课程 1 - 安装 GitHub Copilot CLI"
description: "在 Codespace中安装并验证 Copilot CLI，熟悉基本操作，并找到预置的筛选 issue。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

[GitHub Copilot CLI][about-copilot-cli]是运行于终端中的代理式编码助手，可探索代码库、生成代码、运行命令并与外部工具交互。它可以分担任务、请求修改，并让你保持专注。自然的第一步是安装工具！可以使用熟悉的工具完成。

在本课程中，你将：

- 使用 npm安装 GitHub Copilot CLI；
- 使用 GitHub账户验证；
- 信任研讨会仓库并尝试一次快速对话；
- 通过内置 GitHub MCP服务器找到筛选 issue。

## 场景

团队开始使用 AI代理处理不断增长的待办事项。Copilot CLI将这种能力带入终端，许多开发者正是在这里工作。本课会帮助你完成安装和验证，并为研讨会做好准备。

## 安装 Copilot CLI

可通过 [npm][install-cli]、WinGet和 Homebrew安装 Copilot CLI。GitHub Codespaces已预装 Node.js，因此使用 npm。

1. 返回 Codespace并打开终端。
2. 验证 Node.js已安装且满足版本要求：

   ```bash
   node --version
   ```

   应显示版本 24或更高。

3. 全局安装 Copilot CLI：

   ```bash
   npm install -g @github/copilot
   ```

4. 验证安装：

   ```bash
   copilot --version
   ```

   应显示版本号。

## 使用 GitHub验证

首次启动时，Copilot CLI会提示使用 GitHub账户验证。

1. 启动 Copilot CLI：

   ```bash
   copilot
   ```

2. 如有提示，请按照设备代码说明完成验证并授权 Copilot CLI。
3. Copilot CLI会显示：

   ```plaintext
   Copilot can read files in this folder and, with your permission, edit them or run code and shell commands. It will remember your permissions for the rest of this session.

   Do you trust the files in this folder?
   ```

4. 确信路径指向 Tailspin Toys仓库，然后选择 **Yes, and remember this folder for future sessions**。

> [!NOTE]
> 在 Codespace中可能已经通过 GitHub会话完成验证。如果启动时没有提示验证，可以继续使用！

## 熟悉基本操作

普通 shell提示符中的命令直接在 Codespace中运行。Copilot CLI启动后，自然语言会发送给代理，斜杠命令用于控制对话。

1. 输入 `/model`，使用方向键选择 **Auto**，按 <kbd>Enter</kbd>，再按一次 <kbd>Enter</kbd>确认。
2. 输入 `/help`查看当前版本可用命令，再按 <kbd>Esc</kbd>关闭帮助。
3. 请 Copilot回答简单问题：

   ```plaintext
   What are the key files in this project?
   ```

4. 阅读回答，并留意 Copilot如何先探索仓库。
5. 输入 `/mcp list`并确认内置 GitHub MCP服务器可用。
6. 请 Copilot查找筛选 issue：

   ```plaintext
   Using GitHub MCP, find the issue in this repository titled "Allow users to filter games by category and publisher." Give me its URL and a short summary. Don't change anything.
   ```

7. 打开 URL并阅读 issue，下一节快速修改会用到它。

> [!TIP]
> 普通 Copilot CLI会话使用终端当前检出的分支，不会自动创建工作树。每项修改前都应创建功能分支。

## 使用研讨会快捷方式

Copilot CLI通常在使用超出既定权限的工具前询问。在本研讨会中，将使用 `--yolo`重新启动；这是只应在 Codespace等隔离环境中使用的用户批准快捷方式。

> [!CAUTION]
> `--yolo`启用完整自动权限（`--allow-all-tools`、`--allow-all-paths`和 `--allow-all-urls`）。仅用于 Codespace或 VM等隔离环境，切勿将其设为日常开发的默认别名。详情请参阅[允许和拒绝工具使用][allow-all-warning]。

本研讨会使用 `--enable-all-github-mcp-tools`启用后续课程读取 issue和拉取请求所需的 GitHub MCP读写工具。

1. 使用 `/exit`退出。
2. 在仓库根目录重新启动：

   ```bash
   copilot --yolo --enable-all-github-mcp-tools
   ```

3. 再问一个项目问题以确认对话正常，然后使用 `/exit`退出。

Copilot会自动保存对话。稍后更新指令或添加代理后，可使用 `copilot --resume`返回相同功能对话和分支。

## 总结和后续步骤

恭喜！在本课程中，你：

- 使用 npm安装了 GitHub Copilot CLI；
- 使用 GitHub账户完成了验证；
- 信任了研讨会仓库并尝试了快速对话；
- 使用内置 GitHub MCP服务器找到了筛选 issue。

接下来，将[开始第一次专注修改][next-lesson]，使用 Copilot CLI在游戏卡片上显示星级评分。

## 资源

- [安装 GitHub Copilot CLI][install-cli]
- [关于 GitHub Copilot CLI][about-copilot-cli]
- [Copilot CLI命令参考][cli-reference]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-add-star-rating/
[install-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[allow-all-warning]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli#allowing-and-denying-tool-use
