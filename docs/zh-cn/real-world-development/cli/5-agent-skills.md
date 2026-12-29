---
title: "课程 5 - 自定义并使用 quality-checks技能"
description: "探索现有 quality-checks技能，自定义报告格式，并用它验证筛选功能。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

编写代码只是工作的一部分。我们已经手动验证代码可用，并使用指令文件确保遵循标准，但还需要测试、lint和持续集成（CI）的其他检查。

对于这类任务，**Agent Skills**最合适！技能帮助 Copilot了解如何正确运行这些操作。

在本课程中，你将：

- 探索现有的 `quality-checks`技能；
- 自定义结果格式；
- 重新加载并运行技能。

## 场景

Tailspin Toys使用 `quality-checks`技能运行单元测试、lint和类型检查。团队希望改进报告，使结果更易阅读。

## 指令、脚本和资源

Agent Skills封装可复用的任务指令、可执行脚本和支持资源，并按需加载。每个技能是一个以技能名命名的文件夹，其中包含名为 `SKILL.md`的 Markdown文件。该文件使用 frontmatter中的 `name`和 `description`说明技能用途，并包含概述和调用时机。文件夹还可包含脚本和资源子目录。

> [!NOTE]
> 技能不要求包含额外文件夹或文件。Tailspin Toys的 `quality-checks`技能只包含 `SKILL.md`，因为它使用项目现有命令。

技能可存放在项目的 `.github/skills`中供团队共享，也可存放在用户技能目录 `~/.copilot/skills`中。

## 探索技能

下面探索 Tailspin Toys用于运行单元测试、lint和类型检查的 `quality-checks`技能。

1. 返回 Codespace，在编辑器中打开 `.github/skills/quality-checks/SKILL.md`。
2. 阅读顶部的 `name`和 `description`。描述帮助 Copilot判断何时调用技能。
3. 阅读指令，并留意它如何引导 Copilot完成测试和 lint流程。
4. 留意技能尚未包含 **Results output formatting**部分。

## 修改前运行技能

可直接通过 Copilot CLI或自然语言调用技能。下面请 Copilot运行三项检查：

1. 返回处于 Interactive模式的筛选对话。
2.发送：

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 留意结尾报告。

## 自定义报告

希望报告能清楚说明运行了什么、是否成功，以及工具实际报告了什么。下面更新技能：

1. 打开 `.github/skills/quality-checks/SKILL.md`。
2. 在文件末尾添加：

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. 文件会自动保存。

## 运行更新后的技能

修改完成后，无需重启对话，Copilot CLI即可重新加载技能。

1. 输入：

   ```plaintext
   /skills reload
   ```

2. 使用与之前相同的提示：

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 阅读结尾报告，并与第一次报告比较。

## 总结和后续步骤

你已自定义并使用现有 Agent Skill。在本课程中，你：

- 探索了用于单元测试、lint和类型检查的 `quality-checks`技能；
- 自定义了结果格式；
- 重新加载并运行了技能。

此修改会随筛选功能进入功能 PR。接下来，将通过 [Playwright MCP服务器][next-lesson]让 Copilot直接与网站交互。

## 更多技能示例

- [Agent Skills规范][skill-spec]
- [贡献工作流：make-repo-contribution][contribution-example]
- [需求文档：prd][prd-example]
- [图表和捆绑导出脚本：drawio][drawio-example]
- [浏览器测试：webapp-testing][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
