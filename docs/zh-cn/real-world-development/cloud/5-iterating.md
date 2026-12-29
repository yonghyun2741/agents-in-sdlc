---
title: "练习 5：迭代 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理代理][previous-lesson] |
|:--|

## 审查工作

在本实验中，你已让 GitHub Copilot处理多个改善用户体验和添加功能的任务，包括添加代码文档、为设计团队构建相关游戏功能，以及实现高对比度和浅色模式切换等无障碍功能。下面检查代码变更，并在必要时向 Copilot提供反馈以改进工作。

### 场景

多次强调过的原则仍然适用：生成式 AI不会改变软件设计和 DevOps的基本原则。始终应审查生成的代码，并遵循常规 DevOps流程。下面先审查 GitHub Copilot生成的文档、相关游戏功能和无障碍功能建议，再开放团队审查。

## 安全与 GitHub Copilot cloud agent

由于 Copilot cloud agent异步且无需监督地执行任务，因此设置了安全约束：

- Copilot对仓库只有读取权限，只能写入用于代码工作的分支；
- Cloud agent在 GitHub Actions中运行，并创建独立的一次性工作环境；
- 所有 GitHub Actions工作流都必须由人类批准后才能运行；
- 对外部资源的访问默认受限，包括 MCP服务器。

## 审查生成的文档

先查看 GitHub Copilot cloud agent生成的第一个拉取请求：为代码添加文档。此处使用 github.com上的标准 PR界面。

> [!NOTE]
> 查看 PR时可能看到防火墙警告。这是预期行为，因为 Copilot默认仅能有限访问外部资源，包括外部 MCP服务器。如需，可[为 Copilot cloud agent自定义或禁用防火墙][agent-firewall]。

1. 返回 github.com上的仓库。
2. 选择 **Pull Requests**。
3. 打开标题类似于 **Add missing documentation**或更完善名称的 PR。

> [!NOTE]
> 如果 Copilot仍在处理任务，PR会带有 **[WIP]**标记。此时等待任务完成，可能需要几分钟。

4. 准备就绪后，选择 **Files changed**标签页。
5. 审查新代码，包括新创建的 TSDoc文档注释等。具体变更可能有所不同。
6. 查看变更时，应留意 TSDoc文档注释、TypeScript约定和注释头。这些内容来自练习 2开始时审查的自定义指令文件。
7. 确信更新符合要求后，返回 **Conversation**标签页。
8. 如果部分工作流正在等待批准，请选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

工作流完成后应看到项目检查通过。

## 向 GitHub Copilot请求修改

在 PR中与 Copilot协作不是单向流程。你可以像标记团队成员一样，在 PR的评论或代码行内标记 Copilot。它会看到评论并启动新会话处理修改。由于结果具有非确定性，无法提供固定措辞；可请求：

- 在每个代码文件顶部添加简要说明用途的注释头；
- 为 TypeScript和 Astro文件添加 TSDoc文档注释；
- 创建说明 Astro应用结构的 README。

1. 添加请求变更的评论，并像标记普通用户一样标记 **@copilot**。
2. 选择 **View Session**观察 Copilot执行更新。
3. 修改完成后，在 PR中查看新的提交，并使用 **Files changed**审查变更。

满意后可将 PR从草稿改为可审查状态，并合并到 main分支。

![将 PR改为可审查状态](../../../_images/ex7-ready-for-review.png)

## 审查相关游戏功能

返回 Copilot为“在游戏详情页显示相关游戏”issue创建的 PR：

1. 在 GitHub.com上打开仓库。
2. 选择 **Pull Requests**。
3. 打开标题类似于 **Show related games on the game details page**的 PR。
4. 使用 **Files changed**审查生成的代码。
5. 确信无误后返回 **Conversation**。
6. 如工作流等待批准，选择 **Approve and run workflows**。
7. 所有检查通过后，可选择性地切换到该分支进行手动测试：

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot已构建相关游戏功能。可继续迭代，例如调整显示数量，或补充注释头和 TSDoc文档注释。

## 审查无障碍功能

最后审查由自定义无障碍代理实现的功能。该 PR应包括练习 3中的高对比度模式，以及练习 4中请求的浅色模式。

1. 返回仓库。
2. 选择 **Pull Requests**。
3. 打开标题类似于 **Add high contrast mode to website**的 PR。
4. 使用 **Files changed**审查生成的代码，重点检查：
   - 模式切换的切换 UI；
   - 使用本地存储保存用户偏好；
   - 高对比度和浅色模式的 CSS；
   - 无障碍属性，如 ARIA标签和键盘导航；
   - 管理模式切换的 JavaScript/TypeScript代码。
5. 审查后批准必要的工作流。
6. 可选择切换到分支并手动测试：

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

   然后启动应用，在浏览器中测试高对比度和浅色模式切换及页面重载后的持久化。

## 可选练习：持续委派

Cloud agent最适合处理真实待办事项。可在仓库中再创建几个 issue并分配给 Copilot，例如：

- 在游戏详情页创建支持者兴趣表单；
- 在游戏列表页实现分页；
- 为数据访问助手添加输入验证和错误处理。

## 总结

你已完成 Cloud agent学习路径。在这些课程中，你：

- **检查了仓库附带的自定义指令文件**，并观察它们对 cloud agent输出的影响；
- **将 issue分配给 Copilot cloud agent**，观察其设置环境、规划并异步执行；
- **创建并使用了无障碍自定义代理**，添加高对比度和浅色模式；
- **使用 Copilot代理页面作为 Mission control**监控并引导无障碍会话；
- **审查并迭代 cloud agent的拉取请求**，标记 `@copilot`请求修改并批准工作流。

## 后续步骤

如果希望继续探索，其他学习路径可以补充你在这里实践的内容：

- **[VS Code学习路径](../../vscode/)**：直接在 IDE中探索 Copilot Chat 代理模式和 MCP集成。
- **[CLI学习路径](../../cli/)**：从终端交付两项已审查的变更。

在自己的仓库中，还可尝试：

- 将重构或测试覆盖率 issue分配给 cloud agent；
- 为其他领域创建自定义代理；
- 为不同技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot代理][copilot-agents]
- [将 GitHub issue分配给 Copilot][assign-issue]
- [Copilot cloud agent设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot cloud agent防火墙][agent-firewall]

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
