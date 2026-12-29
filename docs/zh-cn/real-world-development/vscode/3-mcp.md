---
title: "练习 3 - 使用 Playwright MCP服务器测试功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：代理模式][previous-lesson] · [下一课：自定义代理 →][next-lesson]

你刚使用代理模式构建了筛选功能。在创建拉取请求前，应确认它在浏览器中确实有效。下面连接 **Playwright MCP服务器**，让 Copilot在真实浏览器中测试功能，再发布分支并创建 PR。

在本练习中，你将：

- 了解模型上下文协议（MCP）以及 MCP服务器如何为 Copilot扩展工具；
- 将 Playwright MCP服务器添加到工作区；
- 请 Copilot使用该服务器在浏览器中手动测试筛选功能；
- 发布分支并为筛选工作创建拉取请求。

## 什么是模型上下文协议（MCP）？

代理模式能够访问编辑器之外的资源时会更加强大。模型上下文协议（MCP）为 Copilot提供了这种能力，是代理与外部工具和服务通信的标准方式。

![代理模式内部结构及其与上下文、LLM和工具（包括 MCP服务器与 VS Code扩展提供的工具）交互的示意图](../../../_images/ex1-mcp-diagram.png)

[模型上下文协议（MCP）][mcp-blog-post]为 AI代理提供与外部工具和服务通信的方式。通过 MCP，代理可以实时通信、访问最新信息，并代你执行操作。

这些工具和资源通过 MCP服务器访问，服务器充当 AI代理与外部工具和服务之间的桥梁。每个 MCP服务器代表一组可访问的工具和资源。

常见服务器包括：

- **[GitHub MCP Server][github-mcp-server]**：提供管理 GitHub仓库、issue和拉取请求的 API；
- **[Playwright MCP Server][playwright-mcp-server]**：使用 Playwright提供浏览器自动化。

GitHub还提供 [MCP registry][mcp-registry]以改善发现和生态贡献。

> [!CAUTION]
> 应像对待项目中的其他依赖项一样对待 MCP服务器。使用前审查源代码、验证发布者并考虑安全影响，只使用可信服务器。

## 查看 MCP配置

`.vscode/mcp.json`配置了此 VS Code工作区可用的 MCP服务器。

1. 在 Codespace中打开 `.vscode/mcp.json`。
2. 应能看到已配置的 `github`服务器：

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

此模板已包含 `github`服务器，因此 Copilot可以读取上一练习中的 issue待办事项。它使用[远程 GitHub MCP服务器][remote-github-mcp-server]，无需本地安装；VS Code通过 HTTP连接，并在首次使用工具时提示登录 GitHub。

## 添加 Playwright MCP服务器

下面添加第二个服务器。 [Playwright MCP服务器][playwright-mcp-server]为 Copilot提供可控制的浏览器。

1. 在 `.vscode/mcp.json`中，除 `github`外添加 `playwright`：

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. 保存文件。

与远程 `github`服务器不同，`playwright`是**本地**服务器：VS Code通过运行 `npx @playwright/mcp@latest`启动它。`--headless`在没有桌面的 Codespace中运行无界面浏览器。

> [!NOTE]
> Tailspin Toys项目已使用 Playwright进行端到端测试，因此所需浏览器通常已安装。如 Copilot报告缺少浏览器，可运行 `npx playwright install chromium`再试。

## 启动并信任服务器

VS Code按需启动 MCP服务器：首次需要服务器工具时会启动，并询问是否信任。

1. 在 `.vscode/mcp.json`中，`playwright`条目上方会出现 **Start**操作。选择它以启动服务器并确认配置正确。
2. 如果 VS Code询问是否信任服务器，请审查配置并选择信任。

手动启动是可选的；若跳过，下一步首次使用工具时 VS Code会启动并提示信任。

## 测试筛选功能

[Playwright MCP服务器][playwright-mcp-server]为 Copilot提供真实浏览器，可打开页面、导航、应用筛选并读取结果。

服务器连接且应用运行后，请 Copilot：

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot会通过 Playwright MCP服务器启动浏览器、逐步操作并报告发现。对照 issue验收标准审查摘要；若有异常，可请求修正后再创建 PR。

## 发布分支并创建拉取请求

确认功能正常后，可发布 `filtering-vscode`分支并创建 PR。

1. 在 Codespace中打开 **Source Control**面板并审查 Copilot的修改。
2. 选择 **+**暂存修改。
3. 使用 **Sparkle**按钮生成提交消息。
4. 选择 **Publish**推送分支。

在 Copilot Chat中选择 **New Chat**，确信 **Agent**已选中，然后请它创建 PR：

```plaintext
Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
```

选择 Copilot生成的链接审查 PR，但暂时不要合并。

## 总结和后续步骤

本练习中，你：

- 了解了 MCP及 MCP服务器如何扩展 Copilot；
- 添加了 Playwright MCP服务器；
- 使用它在浏览器中测试筛选功能；
- 发布分支并创建拉取请求。

接下来，[创建自定义代理][next-lesson]以简化无障碍审查等专注任务。

## 资源

- [什么是 MCP以及为什么大家都在讨论它？][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code中的 MCP服务器][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
