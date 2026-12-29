---
title: "课程 7 - 创建并使用 QA 代理"
description: "创建一个 QA 自定义代理，将 issue 需求、quality-checks 技能和 Playwright MCP 结合起来。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

你已经使用 `quality-checks` 技能运行自动检查，并使用 Playwright MCP 在浏览器中观察筛选体验。现在，将这些能力整合到一个具有明确 QA 流程的自定义代理中。

在本课程中，你将：

- 探索自定义代理如何使用指令、技能和 MCP 工具。
- 创建并检查可复用的质量保证配置。
- 选择 QA 代理，并根据筛选 issue 审查其发现。

## 场景

在创建拉取请求（PR）之前，Tailspin Toys 希望统一审查需求、代码质量、自动检查、测试覆盖和浏览器行为。自定义代理可以协调此 QA 流程，并生成可复用报告。

## 什么是自定义代理？

自定义代理是在 Markdown 配置中定义的 Copilot 专门版本。配置描述代理的用途、指令和可用工具。本研讨会将在 `.github/agents/qa.agent.md` 中定义 QA 角色，并在 Copilot CLI 中选择它。

你使用过的各种自定义功能各司其职：仓库指令描述团队标准，`quality-checks` 技能封装可重复检查，Playwright MCP 提供浏览器工具，QA 配置告诉 Copilot 如何使用这些能力评估需求并报告发现，而不会替代它们，也不需要另开对话。

## 创建 QA 配置

在创建功能 PR 前，请 Copilot 创建可复用的 QA 配置。该配置将定义 QA 要执行的检查及必须遵守的边界。

1. 返回 Codespace，并确认筛选对话处于 Interactive 模式。
2. 请默认代理创建新的自定义代理：

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## 检查配置

使用新代理前，请审查其配置，确认 Copilot 已捕获预期的 QA 工作流和边界。这样可避免代理在你只希望验证功能时改变功能。

1. 输入 `/diff`并打开 `.github/agents/qa.agent.md`。
2. 阅读 frontmatter。`description` 是必需项；`name` 是可选项，但添加名称会为代理提供清晰的显示名称。
3. 阅读配置指令，并确认 QA 会从需求出发，遵循仓库指令，运行 `quality-checks` 技能，并使用 Playwright MCP。
4. 确认 QA 会报告支持证据，修改实现代码前先询问，不提交更改或创建拉取请求。
5. 如果生成的配置缺少任何职责或边界，请先请默认代理修改，再继续。

## 根据 issue 运行 QA

对话开始时，Copilot CLI 会加载项目代理。创建配置后恢复同一个筛选对话，再选择 QA，以便它使用已在上下文中的 issue 和规划决定。

1. 使用以下提示词启用代理：

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 因为代理刚创建，可能不会立即出现在可用代理列表中，但它确实存在，上面的命令可以激活它。

2. 使用以下提示词，请 QA 代理审查功能：

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA 代理开始工作！
4. 阅读其完成后提供的报告。

## 总结和后续步骤

你已为工作流添加可复用的专门角色，并审查了它的工作。在本课程中，你：

- 探索了自定义代理如何使用指令、技能和 MCP 工具。
- 创建并检查了可复用的质量保证配置。
- 选择了 QA 代理，并根据筛选 issue 审查其发现。

现在，实现、技能更新、QA 配置、测试和验证报告都已准备好供审查。接下来，你将[汇总这些内容创建功能 PR，并使用 Agent Merge][next-lesson]。

## 资源

- [为 Copilot CLI 创建自定义代理][create-agents]
- [自定义代理配置][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
