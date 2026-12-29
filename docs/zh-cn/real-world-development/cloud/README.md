---
slug: zh-cn/real-world-development/cloud
title: "GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot cloud agent][cloud-agent]**让 GitHub Copilot 在云端异步工作。你在 GitHub 上分配任务，云代理会在后台接手：探索仓库、进行修改并创建拉取请求，而你可以继续处理其他事项。

在这些练习中，你将添加云代理遵循的自定义指令，然后分配 GitHub issue，让代理实现工作。你将审查并使用自定义代理来塑造其工作方式，在代理仪表板中监控并引导会话，最后审查其拉取请求并迭代结果。

## 练习

| 练习 | 主题 | 说明 |
|----------|-------|-------------|
| [0. 先决条件][ex0] | 设置 | 创建仓库和 Codespace |
| [1. 自定义指令][ex1] | 上下文 | 添加云代理遵循的自定义指令 |
| [2. Cloud Agent][ex2] | 异步代理 | 将 issue 分配给 Copilot cloud agent |
| [3. 自定义代理][ex3] | 专门代理 | 审查并使用自定义代理 |
| [4. 管理代理][ex4] | 监控 | 监控并引导代理会话 |
| [5. 迭代][ex5] | 审查 | 审查 PR、迭代 Copilot 的工作并选择后续步骤 |

## 先决条件

参加本研讨会前，请确保具备：

- [ ] 使用有效 **Copilot Student、Pro、Pro+、Business 或 Enterprise** 方案的 GitHub 账户
- [ ] 为你的账户或组织启用 Copilot cloud agent

> [!TIP]
> 没有付费方案？已验证学生可通过 [GitHub Education][callout-student-plan-education]免费使用 GitHub Copilot。**Copilot Student**方案包含本研讨会使用的代理、MCP、代码审查和 Copilot CLI 功能，因此可以通过它完成每条学习路径。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> Cloud agent 可用于 **Copilot Student、Pro、Pro+、Business 和 Enterprise**；仅 Copilot Free除外。在 Copilot Business 或 Enterprise 中，管理员必须为组织启用。

> [!NOTE]
> 此学习路径不涉及 MCP。若要了解如何在 Copilot 中使用 MCP 服务器，请参阅 [CLI 学习路径](../cli/)或 [VS Code 学习路径](../vscode/)。

## 开始

**[从练习 0：先决条件开始 →][ex0]**

[cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
