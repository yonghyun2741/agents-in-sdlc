---
title: "练习 5 - 监控和管理代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义代理][previous-lesson] |
|:--|

将 GitHub Copilot置于代理模式后，它会自主探索代码库、提出修改、编辑文件并运行命令。由于工作实时发生在你的机器上，VS Code中的 Copilot Chat会显示每次工具调用和文件编辑。你可以审查差异、接受或拒绝单项修改，并通过后续提示引导对话。

在本练习中，你将：

- 实时监控无障碍代理的工作；
- 审查并接受提议的文件修改；
- 在会话进行中引导代理添加浅色模式切换。

## 场景

[练习 4][previous-lesson]使用的无障碍自定义代理正在实现高对比度模式。工作进行中，设计团队提出新需求：希望有浅色模式切换。无需重新开始对话，下面在现有会话中扩展工作。

## 监控 Copilot进度

Copilot Chat会显示代理执行的每一步，包括探索的文件、运行的命令和提议的修改。

1. 返回练习 4的 Copilot Chat视图。
2. 代理工作时滚动聊天，查看工具调用和文件修改。
3. 当代理提议修改时，差异会内嵌显示：
   - 选择 **Keep**接受；
   - 选择 **Undo**撤销并让代理重新尝试。
4. 可打开聊天顶部的 **Files changed**查看完整修改集。

> [!NOTE]
> 如果工具调用需要权限，例如运行终端命令，代理会暂停并显示 **Allow**提示。只批准你认可的命令。

5. 等待代理完成高对比度模式实现，并留意最终摘要。

## 引导代理添加浅色模式

高对比度模式就位后，在同一对话中添加浅色模式切换。代理会保留之前的组件、样式和本地存储上下文。

1. 在 Copilot Chat输入：

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. 代理会继续工作，并提出浅色模式修改。
3. 每个修改落地后都要审查，使用 **Keep**或 **Undo**。
4. 如果代理偏离需求，可选择聊天输入旁的 **Stop**停止，再发送澄清提示。

> [!TIP]
> 引导进行中的会话通常比重新开始更快。可请求调整、纠正方向或扩展范围。

## 审查修改集

提交前快速检查代理修改的所有内容。

1. 打开 VS Code的 **Source Control**视图。
2. 审查完整变更文件列表，应看到 Astro组件、样式和相关测试的更新。
3. 打开几个变更文件并浏览差异，确认无障碍模式包括 ARIA属性、键盘导航、语义化 HTML和本地存储持久化。
4. 满意后，从 Source Control面板暂存并提交。下一课将发布这些修改。

## 总结和后续步骤

你已使用 Copilot Chat代理模式实时监控并引导会话：审查每个文件修改、接受或拒绝变更，并通过后续提示扩展工作而不丢失上下文。

本课程探索了：

- 实时监控代理工作；
- 接受或拒绝单项文件修改；
- 使用后续提示在会话进行中引导代理。

[下一课][next-lesson]将把无障碍工作发布为拉取请求并审查变更。

## 资源

- [VS Code中的 Copilot Chat][copilot-chat-vscode]
- [使用代理模式][agent-mode]

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
