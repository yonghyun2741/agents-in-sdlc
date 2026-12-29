---
title: "课程 6 - 使用 Playwright MCP 验证功能"
description: "在 Copilot CLI 中检查或配置 Playwright MCP，并使用它在浏览器中体验筛选功能。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

编写代码只是工作的一部分。我们还需要处理数据、外部服务，并让 Copilot 可以使用更多自动化能力。这正是 MCP 服务器发挥作用的地方。MCP 服务器让 Copilot 不只使用 CLI 内置功能，还能获得更多工具和服务。

在本课程中，你将：

- 理解模型上下文协议（MCP），以及 Copilot CLI 如何使用它。
- 在尚未提供 Playwright MCP 服务器时添加该服务器。
- 请代理驱动浏览器并体验筛选功能。

## 场景

单元测试和端到端测试固然重要，但验证 UI 更新还需要实际与 UI 交互。你希望让 Copilot像普通用户一样使用正在开发的网站，以进一步自动化变更验证，并提高更新符合预期的信心。

## 什么是模型上下文协议（MCP）？

[模型上下文协议（MCP)][mcp-blog-post]为 AI 代理提供了与外部工具和服务通信的方式。通过 MCP，AI 代理可以实时与外部工具和服务通信，从而访问最新信息并代你执行操作。

这些工具和资源通过 MCP 服务器访问；MCP 服务器充当 AI 代理与外部工具和服务之间的桥梁。每个 MCP 服务器代表一组不同的工具和资源。

常见的 MCP 服务器包括：

- **[GitHub MCP Server][github-mcp]**：提供用于管理 GitHub 仓库、issue 和拉取请求的 API。
- **[Playwright MCP Server][playwright-mcp-server]**：使用 Playwright 提供浏览器自动化能力。

还可以使用许多其他 MCP 服务器。GitHub 提供 [MCP registry][mcp-registry]以改善生态系统的发现和贡献流程。

> [!CAUTION]
> 应像对待项目中的其他依赖项一样对待 MCP 服务器。使用前请审查源代码、验证发布者，并考虑安全影响。

## 添加 Playwright MCP 服务器

如果尚未提供 Playwright MCP 服务器，请添加它，让 Copilot 可以像用户一样与网站交互。

> [!NOTE]
> 如果 Copilot CLI 已配置 Playwright MCP，请跳过以下设置步骤并继续下一节。

1. 返回 Codespace。
2. 在 Copilot CLI 中输入以下命令，打开添加 MCP 服务器对话框：

   ```plaintext
   /mcp add
   ```

3. 对于名称，输入 `playwright`，然后按 <kbd>Tab</kbd>。
4. 按 <kbd>Enter</kbd>确认服务器类型为 **STDIO**，然后按 <kbd>Tab</kbd>。
5. 在 **Command** 对话框中粘贴：

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. 按 <kbd>Control</kbd>+<kbd>S</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>S</kbd>（Windows/Linux）保存新的 MCP 服务器。
7. 按 <kbd>Esc</kbd>退出 MCP 对话框。

## 请 Copilot 使用 Playwright 体验功能

之前已手动确认功能符合预期。现在使用 Copilot 中的 Playwright MCP 服务器完成相同验证！

1. 使用以下提示词，请 Copilot 使用 Playwright MCP 验证功能：

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> 实际上不必明确要求 Copilot 使用 MCP 服务器，它通常会自行判断。但既然知道应使用的工具，适当提示通常不会有坏处；它有助于获得更稳定的结果，并节省一些令牌。

2. 观察 Copilot 在浏览器中列出的步骤，以确认功能正常。
3. 阅读报告，并确保一切符合预期。

Copilot 会启动服务器，使用 Playwright 与网站交互，停止服务器，并生成报告。

## 总结和后续步骤

恭喜！你已经在 Copilot CLI 中使用 Playwright MCP 服务器，在真实浏览器中体验了功能。回顾一下，你：

- 了解了模型上下文协议（MCP）及 Copilot CLI 如何使用它。
- 在尚未提供时添加了 Playwright MCP 服务器。
- 请代理驱动浏览器并体验筛选功能。

接下来，你将[创建 QA 自定义代理][next-lesson]，将技能和浏览器工具整合到专门角色中。

## 资源

- [什么是 MCP，为什么大家都在讨论它？][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [向 Copilot CLI 添加 MCP 服务器][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
