---
title: "练习 4 - 监控和管理代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几节练习中，你让 Copilot cloud agent分别处理了三项改善用户体验和添加功能的任务。尽管 cloud agent能够异步自主运行，监控这些任务仍然很重要。

GitHub.com上的[代理页面][agents-page]等工具可用于管理分配给 cloud agent的任务。在此 Mission control中，你可以查看所有具有开放拉取请求（PR）的代理任务，了解已执行的操作，甚至引导进行中的会话。

在本课程中，你将：

- 浏览代理页面以监控 cloud agent任务；
- 引导进行中的会话以请求其他功能。

## 场景

分配代理创建高对比度模式后，团队认为此时也应添加浅色模式。由于工作已涉及更新网站样式和切换功能，自然也应包含浅色模式。你希望引导代理同时添加浅色模式和高对比度模式。

## 审查 Copilot cloud agent任务

下面查看分配给 Copilot cloud agent的全部任务状态。

1. 打开 [Copilot agents 页面](https://github.com/copilot/agents)。
2. 留意主窗格和左侧窗格中的任务列表。应能看到已分配给 Copilot的任务，包括：
   - 更新代码库文档；
   - 生成用于修改游戏的 API；
   - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，审查 Copilot 已执行的操作，可能包括：
   - 从仓库检出代码；
   - 为 Copilot创建工作环境；
   - 设置 MCP服务器；
   - 执行完成任务所需的步骤。

> [!NOTE]
> 具体步骤会因 Copilot的工作状态和采用的方法而异。

4. 留意右侧的拉取请求（PR）窗格，可在其中查看 PR和已修改文件，以进行进一步监控。

## 引导 cloud agent

现在已看到活动任务，下面在代理处理高对比度模式时，请它同时包含浅色模式切换。

1. 选择与添加高对比度模式有关的会话。具体标题会因 Copilot使用的名称和工作状态而异。

   ![Mission control中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它完成设置并开始工作。此时会看到类似以下的消息。
3. 在 **Steer active session while Copilot is working**对话框中输入：

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![代理页面中突出显示引导对话框的截图](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd>发送提示。
5. 留意 Copilot如何确认提示并将其纳入工作流程。

## 让 Copilot继续工作

与之前一样，Copilot会处理更新后的任务，并将新请求整合到发送提示时正在执行的步骤之后。

完成可能需要几分钟，可以利用这段时间回顾已学到的内容。

## 总结和后续步骤

本课程介绍了 Copilot代理页面，即监控和引导 GitHub Copilot cloud agent任务的中心。在 Mission control中，可以跟踪所有进行中和已完成的任务，审查正在执行的工作，甚至重定向进行中的任务以调整范围或提供更多指导。

你探索了：

- 使用 Mission control和代理页面监控 cloud agent任务；
- 重定向进行中的会话以请求更多功能。

Copilot完成无障碍功能后，可以转向[迭代 Copilot创建的拉取请求][next-lesson]。

## 资源

- [Copilot代理页面][agents-page]
- [关于自定义代理][custom-agents]

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
