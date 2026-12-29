---
title: "练习 3 - 自定义代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义代理？

[GitHub Copilot中的自定义代理][custom-agents-concept]允许你创建专门的 AI助手，以支持开发工作流中的特定任务或领域。通过在仓库的 `.github/agents`文件夹中使用 Markdown 文件定义代理，可以为 Copilot 提供聚焦的指令、最佳实践、编码模式和领域知识，使其更有效地执行特定类型的工作。团队可以将专业知识封装为可复用代理，例如强制遵守 [WCAG][wcag]的无障碍代理、遵循安全编码实践的安全代理，或维持一致测试模式的测试代理。

自定义代理也可存放在项目的 `.github/agents`文件夹或全局 `~/.copilot/agents`目录中。每个文件使用 YAML frontmatter 定义至少 `name`和 `description`，后面是定义代理行为、专业知识和指令的 Markdown提示。

### 自定义代理与 Agent Skills的比较

自定义代理和 [Agent Skills][agent-skills-concept]存在逻辑重叠：两者主要通过 Markdown文件定义，并告诉 AI如何执行操作。最清晰的区分是：**自定义代理是执行者**，**技能是工具**。

自定义代理拥有自己的上下文窗口，并可在工作中编排技能，甚至其他代理。本实验中的无障碍自定义代理会根据无障碍准则审查并更新网站；执行时可调用拉取请求工作流技能或运行并管理测试的技能。

> [!NOTE]
> 编写自定义代理没有唯一正确方式。与所有 AI功能一样，应进行测试和迭代，以找到适合环境和场景的方案。

在本练习中，你将探索：

- 如何定义自定义代理；
- 如何将任务分配给自定义代理。

## 场景

Tailspin Toys 致力于让众筹平台对所有用户无障碍，不论其视觉能力或偏好。用户反馈指出，当前深色主题因文字和背景对比度不足而难以阅读。为解决此问题，设计团队希望实现可切换的高对比度模式。

由于无障碍至关重要，希望尽快实现该功能，下面使用自定义代理生成实现。

## 审查无障碍自定义代理

仓库已包含一个无障碍自定义代理。先审查其内容，以理解它如何引导 Copilot。

1. 返回 Codespace，打开 `.github/agents/accessibility.md`。
2. 留意包含 `name`和 `description`字段的 YAML frontmatter。

> [!CAUTION]
> 自定义代理的 `name`和 `description`frontmatter 是必需项。

3. 浏览其后各节，包括：
   - 为无障碍网站生成代码时的核心职责；
   - 无障碍最佳实践；
   - HTML、CSS 和 JavaScript代码示例；
   - 常见陷阱和错误列表。

## 创建并分配 issue

Mission control 是管理环境中所有代理的中心位置。你可以向 Copilot cloud agent分配任务、监控任务，并提供新的指导。下面先分配创建高对比度模式的任务。

1. 打开仓库。
2. 选择 **Issues**标签页。
3. 选择 **New issue**。
4. 选择 **Blank issue**。
5. 标题设为 `Add high contrast mode to website`。
6. 描述设为：

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

7. 选择 **Create**。
8. 在右侧选择 **Assign to Copilot**。
9. 在自定义代理列表中选择 **Accessibility agent**。
10. 选择 **Assign**。
11. Copilot开始在后台处理任务！

## 总结和后续步骤

本课程探索了 GitHub Copilot中的[自定义代理][custom-agents]：为特定任务和领域定制的专门 AI助手。通过自定义代理，可以把团队专业知识和标准封装为可复用代理，更有效地引导 Copilot完成特定工作。

你探索了：

- 如何定义自定义代理；
- 如何将任务分配给自定义代理。

Copilot正在实现高对比度模式，下面可以在 Mission control中[监控并引导代理会话][next-lesson]。

## 资源

- [关于自定义代理][custom-agents]
- [在组织中准备使用自定义代理][org-custom-agents]
- [在企业中准备使用自定义代理][enterprise-custom-agents]

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
