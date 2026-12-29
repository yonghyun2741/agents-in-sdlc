---
title: "课程 2 - 添加星级评分：快速实现"
description: "使用 Copilot CLI 对游戏卡片进行小幅修改，在转发的浏览器中审查，并将其作为第一个拉取请求合并。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

现在已经安装并尝试过 Copilot CLI，可以开始修改项目了。先做一个小改动：游戏数据中已有星级评分，但主页上的游戏卡片尚未显示。你将请代理将评分展示出来，审查修改，并将其作为第一个拉取请求合并。

在本课程中，你将：

- 在功能分支上开始一次专注的 Copilot 对话。
- 请代理对项目进行小幅修改。
- 使用 `/diff` 审查修改。
- 运行应用，并在转发的浏览器中确认修改。
- 创建并合并第一个拉取请求。

## 场景

Tailspin Toys 中的每款游戏都可以有星级评分，游戏详情页已经显示了该数据；但主页上的游戏卡片只显示标题、类别、出版商和描述。作为热身练习，你将让代理在每张卡片上显示现有评分。这是一个很小且独立的修改，适合第一次会话。

## 对话的组成

**对话**是你使用 Copilot CLI 完成任务的环境。与 Copilot app 不同，普通 CLI 对话使用终端中当前检出的仓库和 Git 分支，不会创建专用工作树。保存的对话可以让你稍后继续同一次讨论；文件和分支仍是磁盘上的普通 Git 状态。

一次对话中会看到：提示词和代理的回答、代理探索并编辑文件时的工具活动，以及可通过 `/diff` 检查的修改。

## 开始对话并请求修改

先开始新对话，以实现功能。

1. 返回 Codespace。
2. 如果终端未处于打开状态，按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
3. 如尚未打开 Copilot，请运行：

   ```bash
   copilot --yolo
   ```

4. 使用斜杠命令 `/new` 并按 <kbd>Enter</kbd>，确保已开始新会话。
5. 使用以下提示词请求修改：

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot 会探索项目，找到用于显示游戏详情的文件，并创建必要代码。现在已使用 Copilot CLI 添加了一个新功能！

## 审查差异

即使是小修改，所有 AI 生成的变更在合并前都应审查。下面就在 Copilot CLI 中查看修改。

1. 输入 `/diff`并检查每个变更文件。
2. 确认评分存在时，游戏卡片会显示数字评分；`starRating` 为 `null` 时会显示 `No rating yet`。
3. 确认测试覆盖了这两种状态。
4. 审查 Copilot 运行的检查结果，并请它修复任何失败。
5. 审查完成后，按 <kbd>Esc</kbd>退出差异界面。

> [!NOTE]
> 与所有生成式 AI 工具一样，Copilot 具有概率性而非确定性，具体代码可能不同。应审查行为，而不是期望完全一致的实现。

## 检查修改

仅阅读代码并不能确保其正常工作。让 Copilot 启动网站，然后在 Codespaces 转发的浏览器中检查更新后的用户界面（UI）。

1. 请 Copilot 启动应用：

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. 当 Codespaces 报告端口 `4321` 可用时，选择 **Open in Browser**。
3. 确认游戏卡片显示满分为五的评分。
4. 返回 Copilot，并请它停止已启动的服务器：

   ```plaintext
   Stop the development server you started.
   ```

## 创建并合并第一个拉取请求

现在已完成功能！接下来创建拉取请求（PR），将新代码合并到项目中。

1. 请默认代理提交修改：

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. 输入 `/pr create`。Copilot CLI 创建 PR 时会推送现有提交，并显示 PR URL。
3. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），选择 Copilot CLI 显示的 URL，以打开 PR。
4. 审查变更文件和检查。
5. 准备就绪后，选择 **Merge pull request**，然后确认合并。
6. 返回 Codespace，并使用 `/exit`退出 Copilot CLI。
7. 更新本地 `main`：

   ```bash
   git checkout main
   git pull
   ```

## 总结和后续步骤

恭喜！你已使用 GitHub Copilot CLI 交付了第一个修改，具体完成了：

- 在功能分支上开始一次专注的 Copilot 对话。
- 指导代理对游戏卡片进行小幅修改。
- 使用 `/diff`审查修改。
- 运行应用，并在转发的浏览器中确认星级评分。
- 创建并合并了第一个拉取请求。

接下来，你将[从筛选 issue 出发，在 Plan 和 Autopilot 模式下工作][next-lesson]，构建更大的功能。

## 资源

- [关于 GitHub Copilot CLI][about-copilot-cli]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
