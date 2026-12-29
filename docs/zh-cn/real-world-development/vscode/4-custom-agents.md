---
title: "练习 4 - 自定义代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义代理？

[GitHub Copilot中的自定义代理][custom-agents-concept]允许你创建专门的 AI助手，以支持开发工作流中的特定任务或领域。通过在仓库 `.github/agents`文件夹中使用 Markdown文件定义代理，可为 Copilot提供聚焦的指令、最佳实践、编码模式和领域知识。团队可以把专业知识封装为可复用代理，例如强制遵守 [WCAG][wcag]的无障碍代理、遵循安全编码实践的安全代理，或维持一致测试模式的测试代理。

自定义代理位于项目的 `.github/agents`或全局 `~/.copilot/agents`目录中。每个文件包含至少 `name`和 `description`的 YAML frontmatter，后接定义代理行为、专业知识和指令的 Markdown提示。

### 自定义代理与 Agent Skills的比较

自定义代理和 [Agent Skills][agent-skills-concept]都有逻辑重叠：两者主要通过 Markdown定义，并告诉 AI如何执行操作。可这样区分：**自定义代理是执行者**，**技能是工具**。

在本实验中，无障碍自定义代理会根据无障碍准则审查并更新网站；执行时可调用拉取请求工作流技能或运行测试的技能。

> [!NOTE]
> 编写自定义代理没有唯一正确方式。应进行测试和迭代，以找到适合环境和场景的方案。

## 场景

Tailspin Toys致力于让所有用户都能无障碍使用平台，不论视觉能力或偏好。用户反馈指出，当前深色主题因文字和背景对比度不足而难以阅读。设计团队希望实现可切换的高对比度模式。

由于无障碍至关重要，希望尽快实现。下面使用自定义代理生成功能。

在本练习中，你将：

- 审查现有无障碍自定义代理；
- 在 Copilot Chat中使用无障碍代理实现高对比度模式。

## 审查无障碍自定义代理

仓库已包含无障碍自定义代理。先审查其内容，以理解它如何引导 Copilot。

1. 返回 Codespace并创建独立的无障碍分支：

   ```bash
   git checkout main
   git pull
   git checkout -b accessibility-vscode
   ```

2. 打开 `.github/agents/accessibility.md`。
3. 留意包含 `name`和 `description`字段的 YAML frontmatter。

> [!CAUTION]
> 自定义代理的 `name`和 `description`frontmatter 是必需项。

4. 浏览后续章节，留意：
   - 为无障碍网站生成代码时的核心职责；
   - 无障碍最佳实践；
   - HTML、CSS和 JavaScript代码示例；
   - 常见陷阱和错误列表。

## 在 Copilot Chat中使用自定义代理

VS Code会在 Copilot Chat底部的代理下拉列表中显示 `.github/agents`中定义的代理。选择代理后，可让聊天会话遵循该代理的指令和工具。

1. 在聊天视图的代理下拉列表中选择 **Agent**（若尚未选择）。

   ![聊天视图中的代理选择器截图](../../../_images/shared-chat-mode-selector.png)

2.选择底部的代理下拉列表。
3. 在可用代理中选择 **Accessibility agent**。
4.发送：

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. Copilot Chat开始探索代码库、提出修改并编辑项目文件。
6. 随着修改落地，**Files changed**指示器会更新。

> [!NOTE]
> 此过程可能需要几分钟。Copilot会在仓库中实际修改 Astro组件、CSS和相关测试。

下一练习将审查并引导正在进行的工作。

## 总结和后续步骤

本课程探索了 GitHub Copilot中的[自定义代理][custom-agents]。通过自定义代理，可将团队专业知识和标准封装为可复用代理，使 Copilot更有效地完成特定工作。

接下来，[监控并引导代理工作][next-lesson]：审查实时变化，并在同一会话中添加浅色模式切换。

## 资源

- [关于自定义代理][custom-agents]
- [在 IDE中创建自定义代理][creating-custom-agents-ide]
- [VS Code中的自定义代理][custom-agents-vscode]
- [自定义代理配置][custom-agents-config]
- [awesome-copilot上的自定义代理][awesome-copilot-agents]

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
