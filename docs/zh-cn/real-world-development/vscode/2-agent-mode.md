---
title: "练习 2 - 使用 Copilot 代理模式添加新功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

应用程序最简单的更新通常也需要修改多个文件并执行测试。开发者需要找到文件、进行修改、运行测试、调试、确定遗漏的文件，再继续更新，流程会不断重复。

Copilot 代理模式正是为此设计。

代理模式可以在 IDE中更自主地工作：探索项目结构、执行必要更新、运行测试并修复发现的错误。下面了解如何使用代理模式为网站添加新功能。

> [!NOTE]
> 尽管名称相似，代理模式与 cloud agent面向两种不同体验。代理模式在 IDE中执行任务，反馈快速且可交互；cloud agent是异步工作的团队同伴，通过 issue和拉取请求与你协作。

在本练习中，你将了解：

- Copilot代理模式如何探索项目、识别相关文件并协调修改；
- GitHub Copilot代理模式如何跨 UI和数据层实现新功能；
- 如何在合并前审查 Copilot代理模式生成的修改和测试。

## 场景

随着游戏数量增加，希望用户可以按类别和出版商筛选。上一练习已添加 publishers helper，现在将使用 Copilot代理模式完成剩余的数据层、UI和测试工作。

## 启动 Tailspin Toys网站

修改前先运行并探索 Tailspin Toys网站。

网站是面向开发者主题的桌游众筹平台，用户可查看游戏列表和详情。它是一个单体 Astro应用，在构建时将页面渲染为静态 HTML。页面通过 Drizzle ORM直接在 frontmatter中查询本地 SQLite数据库，不存在独立后端 API或客户端 UI框架。可复用的数据访问助手位于 `src/lib/`，交互通过使用标准 DOM API的 Astro `<script>`实现。

1. 返回 Codespace，确认已回到 `main`。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开终端。
3. 创建筛选工作分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 启动网站：

   ```bash
   npm run dev
   ```

5. 当终端显示 `http://localhost:4321`时，按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux）选择该地址。

> [!NOTE]
> 在 Codespace中，选择本地主机链接会转到 `https://<your-codespace-name>-4321.app.github.dev/`私有隧道。

## 使用 Copilot探索待办事项

模板会自动创建 issue待办事项。下面请 GitHub Copilot列出并确定优先级。

1. 在 Copilot Chat代理下拉列表中选择 **Agent**。

   ![聊天视图中的代理选择器截图](../../../_images/shared-chat-mode-selector.png)

2.选择模型。例如可选择 **Claude Sonnet 4.5**，但因 LLM具有概率性，实际建议可能与研讨会略有差异。
3.发送：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4.选择 **Continue**运行列出 issue的命令，并审查列表。

## 实现筛选功能

筛选功能至少需要三个更新：

- 在数据层（`src/lib/`）添加或完善筛选逻辑；
- 添加或更新筛选行为测试；
- 更新游戏列表页以引入筛选 UI。

测试必须通过才能合并。Copilot代理模式可以处理这些任务。

1. 在 Copilot Chat中选择 **New Chat**。
2. 选择 **Add Context**、**Instructions**，然后选择 `ui`指令文件。

   ![选择 UI指令文件的截图](../../../_images/ex3-select-instructions-file.png)

3. 确信代理下拉列表仍选择 **Agent**。
4. 使用以下提示词：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

5. 观察 Copilot探索项目、定位数据层 helper、UI和测试，然后修改文件并运行测试。
6. 测试失败时也不要惊慌；Copilot会在代码生成和测试之间迭代，直到任务完成且未检测到错误。
7. 在浏览器中打开更新后的功能并审查生成代码。

> [!CAUTION]
> 始终应审查 Copilot或其他 AI工具生成的代码。

确认无误后，在 Copilot Chat窗口中选择 **Keep**。

## 总结和后续步骤

恭喜！本练习中，你已使用 GitHub Copilot代理模式为 Tailspin Toys网站添加能力：

- 实现跨 UI和数据层的新功能；
- 让代理探索项目、识别相关文件并协调修改；
- 在合并前审查变更和测试。

现在[使用 Playwright MCP服务器测试功能][next-lesson]并为它创建拉取请求。

### 附加练习：实现分页

游戏列表不断增长时会需要分页。使用本练习学到的技能，请 Copilot实现分页，并考虑页面大小是否由用户选择或固定。

## 资源

- [Copilot ask、edit 和 agent模式：用途与选择][choose-mode]
- [VS Code中的 Agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
