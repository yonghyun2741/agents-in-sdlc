---
slug: zh-cn/real-world-development/cli
title: "GitHub Copilot CLI"
description: "学习 Copilot CLI 模式、自定义功能、MCP 工具和拉取请求自动化，并构建、验证和交付 Tailspin Toys 的两项变更。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

**[GitHub Copilot CLI][about-copilot-cli]** 将 GitHub Copilot 作为代理式编码助手带入终端。它可以探索代码库、生成代码、运行命令，并连接外部工具——全部通过命令行完成，无需切换到图形化编辑器即可保持工作流畅。

研讨会按照一条连续的 Tailspin Toys 工作流程进行：

1. 在 GitHub Codespaces 中准备项目，安装 Copilot CLI，并熟悉基本操作。
2. 添加星级评分， 在浏览器中检查结果，并手动合并第一个拉取请求（PR）。
3. 从筛选问题出发，在 Plan 模式中确定方案，在 Autopilot 模式中实现功能，再在 Interactive 模式中审查结果。
4. 更新仓库指令，并将其应用于筛选工作。
5. 自定义现有的 `quality-checks` 技能，并用它运行项目检查。
6. 添加 Playwright Model Context Protocol（MCP）服务器，并在浏览器中检查筛选行为。
7. 创建质量保证（QA）自定义代理，用于审查需求、覆盖范围和验证证据。
8. 审查完整的筛选变更，并使用 Agent Merge 合并筛选 PR。
9. 了解上下文、模型、共享和选择性委派给云代理等实用斜杠命令。

为保持研讨会专注，你将创建两个 PR：星级评分，以及包含指令更新、技能更新、QA 配置和测试的筛选变更。筛选和质量工作流共享同一个对话和分支，因此你可以在探索各项工具时持续构建。

## 课程

| 练习 | 主题 | 说明 |
|----------|-------|-------------|
| [0. 先决条件][ex0] | 设置 | 创建存储库和 Codespace |
| [1. 安装 Copilot CLI][ex1] | 安装 | 安装并验证 Copilot CLI，然后熟悉基本操作 |
| [2. 添加星级评分：快速实现][ex2] | 首次变更 | 显示现有评分和空值回退，然后合并第一个 PR |
| [3. 代理模式：Plan 和 Autopilot][ex3] | 代理模式 | 从 issue 规划功能，使用 Autopilot 实现，再在 Interactive 模式中审查 |
| [4. 使用自定义指令引导 Copilot][ex4] | 上下文 | 探索并更新指令，然后将其应用于筛选工作 |
| [5. 自定义并使用质量检查技能][ex5] | 可重复的检查 | 探索现有技能，修改报告格式，并运行检查 |
| [6. 使用 Playwright MCP 验证功能][ex6] | 浏览器观察 | 在 CLI 中配置 MCP，并检查筛选行为 |
| [7. 创建并使用 QA 代理][ex7] | 需求和覆盖范围 | 创建并选择专门配置，然后收集最终验证证据 |
| [8. 创建并合并功能 PR][ex8] | 审查和合并 | 审查完整变更，创建 PR，并使用 Agent Merge |
| [9. GitHub Copilot CLI 中的斜杠命令][ex9] | CLI 功能 | 探索上下文、模型、共享，以及选择性委派给云代理 |
| [10. 总结和后续步骤][ex10] | 摘要 | 审查工作流程、可复用的自定义功能和更多资源 |
| [可选：集成 Foundry][foundry] | 托管代理 | 准备模型，部署目录感知代理，并将其连接到网站 |

## 先决条件

参加本工作坊前，请确保已具备以下条件：

- [ ] 拥有 GitHub 账户，并已启用 **Copilot Student、Pro、Pro+、Business 或 Enterprise** 计划
- [ ] 对终端/命令行操作有基本了解
- [ ] 有权创建存储库和 Codespace
- [ ] 基本熟悉终端或命令行操作

> [!TIP]
> 没有付费计划？已验证学生可通过 [GitHub Education][student-plan] 免费使用 GitHub Copilot。**Copilot Student** 计划包含本工作坊使用的代理、MCP、代码审查和 Copilot CLI 功能。

> [!NOTE]
> 如果使用 Copilot Business 或 Copilot Enterprise，请确认管理员已为 Copilot CLI 启用相应权限。

## 开始

**[从练习 0：先决条件开始 →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-cli-power-tools/
[ex10]: 10-review/
[foundry]: 8-foundry-agent/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[student-plan]: https://github.com/education/students
