---
title: "练习 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义指令][previous-lesson] |
|:--|

几乎没有组织不受技术债务困扰：可能是未解决的安全问题、需要更新的遗留代码，也可能是因时间不足而长期搁置在待办事项中的功能请求。GitHub Copilot cloud agent 可以自动更新代码和添加功能。代理完成工作后，会创建供人类开发者审查的草稿 PR。这样可以卸下繁琐任务，加快开发过程，并让开发者专注于更宏观的事项。

你将与 Copilot cloud agent一起探索：

- 自定义生成代码的环境；
- 确保操作安全；
- 明确定义任务范围的重要性；
- 将 issue 分配给 Copilot。

## 场景

Tailspin Toys 希望处理一些技术债务。最初的承包商在创建首版网站时没有留下理想的文档，实际上文档几乎完全缺失。团队希望先为应用中所有导出函数添加 TSDoc 文档注释。

另外，设计团队希望改进游戏发现体验，希望每款游戏的详情页显示相关游戏，也就是同一类别中的其他游戏，以便用户继续浏览。此时无需完美实现，只需可用于接受性测试的版本即可。

这些任务很容易被延后，非常适合交给 Copilot cloud agent异步处理。开发者可以先处理其他任务，稍后再审查 Copilot 的工作。

## GitHub Copilot cloud agent简介

[GitHub Copilot cloud agent][cloud-agent]可以在后台执行任务，方式与人类开发者类似。与人类协作一样，也可以通过多种方式工作，例如[将 GitHub issue 分配给 Copilot][assign-issue]。分配后，Copilot 会创建草稿拉取请求跟踪进度，设置环境并开始工作。可在任务进行中或完成后查看 Copilot 的会话；准备好供你审查时，它会在拉取请求中提及你。

## 明确定义任务范围的重要性

GitHub Copilot没有魔法，不会省去思考。即使看似简单的操作，在深入后也可能包含复杂性，因此[应谨慎限定交给 Copilot cloud agent 的任务范围][cloud-agent-best-practices]。可将其视为 AI结对编程伙伴：分阶段工作、学习、试验并不断调整。生成式 AI不会改变软件开发的基本原则。

## 仓库中的自定义指令

先前练习介绍了自定义指令及其对 Copilot 的指导作用。如果已完成自定义指令练习，应已了解 `.github/copilot-instructions.md`的效果；若尚未完成，先快速查看。

在 GitHub Web UI 或已运行的 Codespace中打开：

- `.github/copilot-instructions.md`——审查 **Code standards**部分，尤其是 TypeScript约定和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md`——留意将指令限定到 `**/*.test.ts`的 `applyTo` frontmatter。

下一节将 issue分配给 cloud agent后，可留意 PR 中的 TSDoc 文档注释、TypeScript约定和注释头。

## 为 Copilot cloud agent设置开发环境

无论谁来编写代码，通常都需要特定环境和设置脚本，以确保环境处于可用状态。将任务分配给 Copilot时也是如此。

Cloud agent 使用 [GitHub Actions][github-actions]搭建工作环境。可通过 `.github/workflows/copilot-setup-steps.yml`中的[专用设置工作流][setup-workflow]自定义环境。该工作流会在代理开始工作前运行。实验环境已预配置，以确保 Copilot 能访问 Node.js、项目依赖、端到端测试所需浏览器，以及迁移并填充后的 SQLite 数据库。

```yaml
name: "Copilot Setup Steps"

on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"
      - name: Install JavaScript dependencies
        run: npm ci
      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium
      - name: Migrate + seed the local SQLite database
        run: npm run db:setup
```

这个工作流只有一个关键任务：在 Copilot 开始处理拉取请求前，于 GitHub Actions 中运行 `copilot-setup-steps`任务。`workflow_dispatch`触发器允许在仓库的 **Actions**标签页中手动运行，以便先验证工作流。

## 添加文档

所有人都理解文档的重要性，但大多数项目要么文档过时，要么完全缺失。这类技术债务常常无人处理，会降低生产力，增加维护代码库和接纳新开发者的难度。Copilot 适合创建文档，因此可将这个问题分配给 cloud agent。

1. 在新浏览器标签页中打开仓库 github.com 页面。
2. 选择 **Issues**标签页。
3. 选择 **New issue**。
4. 选择 **Blank issue**。
5. 将标题设为 `Code lacks documentation`。
6. 将描述设为：

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. 选择 **Create**。
8. 在右侧选择 **Assign to Copilot**。
9. 选择 **Assign**。
10. 打开生成的拉取请求（PR），标题可能类似于 `[WIP]: Code lacks documentation`。
11. 几分钟后，Copilot 应会在 PR 中创建待办事项。

在 PR 时间线中找到 Copilot开始工作的更新，并选择 **View session**查看实时会话。

## 在游戏详情页添加相关游戏

Copilot cloud agent的一大优势是可以分担工作：你专注于一组任务时，它可以处理另一组任务。下面将相关游戏任务交给它！

1. 返回仓库 github.com 页面。
2. 选择 **Issues**标签页。
3. 选择 **New issue**。
4. 选择 **Blank issue**。
5. 标题设为：`Show related games on the game details page`
6. 描述设为：

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. 选择 **Create**，然后在右侧选择 **Assign to Copilot**并确认分配。

Copilot 开始处理第二项请求！Cloud agent的工作方式类似软件工程师，无需持续监控，而应在完成后审查。下面转向创建和使用自定义代理。

## 总结和后续步骤

本课程探索了 [GitHub Copilot cloud agent][copilot-agents]。通过 cloud agent，可将 issue 异步分配给 Copilot，处理技术债务、创建新功能或迁移框架。

你探索了：

- 自定义生成代码的环境；
- 确保操作安全；
- 明确定义 issue 范围的重要性；
- 将 issue 分配给 Copilot。

Cloud agent在后台工作时，你可以转向[创建和使用自定义代理][next-lesson]。

## 资源

- [关于 Copilot cloud agent][copilot-agents]
- [将 GitHub issue 分配给 Copilot][assign-issue]
- [Copilot cloud agent 设置工作流最佳实践][cloud-agent-best-practices]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-agent-environment
[cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
