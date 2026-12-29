---
title: "练习 1 - 自定义指令（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：代理模式 →][next-lesson]

使用生成式 AI时，上下文至关重要。如果任务必须以特定方式完成，或 Copilot应了解背景信息，就应确保相关上下文可用。[指令文件][instruction-files]是向 Copilot提供代码生成指导的主要方式。

在本练习中，你将：

- 探索仓库自定义指令和按路径限定的指令文件如何向 Copilot提供项目上下文、编码准则和文档标准；
- 在现有指令下生成筛选功能的第一块数据切片（publishers helper）；
- 在 `.github/copilot-instructions.md`中添加新的全仓库标准；
- 再次运行相同提示并观察生成代码采用新标准；
- 提交指令更新和筛选切片，以便下一练习使用新指导。

> [!CAUTION]
> 生成的代码可能与部分标准不完全一致。Copilot具有概率性。本练习的重点是观察更新指令后行为变化的趋势，而不是逐字符匹配输出。

## 指令文件

### 场景

优秀的开发团队通常有一套开发实践准则和要求，例如：

- 数据层始终需要单元测试；
- UI应采用深色模式并具有现代感；
- 应以 TSDoc文档注释的形式为代码添加文档；
- 每个文件顶部应有注释块说明用途。

通过指令文件，可以确保 Copilot获得正确的信息并按照上述实践完成任务。

### 自定义指令

自定义指令允许你向 Copilot提供上下文和偏好，帮助其理解编码风格与需求。你可以指定编码约定、库，以及希望包含的注释类型。既可以为整个仓库创建指令，也可以为特定文件类型创建任务级上下文。

指令文件有两类：

- `.github/copilot-instructions.md`：针对仓库的单个指令文件，Copilot的**每次**请求都会读取。它应包含项目级信息。
- `.github/instructions/*.instructions.md`：为特定语言、文件类型或任务提供指导。

> [!NOTE]
> 在 IDE中工作时，指令文件只用于 Copilot Chat的代码生成，不用于代码补全或下一次编辑建议。
>
> Copilot Chat、Copilot CLI和 Copilot cloud agent在生成代码时都会使用仓库级指令和带 `applyTo`frontmatter的 `*.instructions.md`文件。
>
> Copilot还[支持其他标准的指令文件][custom-instructions-support]，包括 `AGENTS.md`和 `CLAUDE.md`。

### 管理指令文件的最佳实践

- 在 `copilot-instructions.md`中保留项目级指导，如构建内容、项目结构和全局编码标准；
- 使用 `*.instructions.md`为文件类型或特定任务提供具体指令；
- 使用自然语言保持指导清晰，并提供代码应当和不应当如何编写的示例。

创建指令没有唯一正确方式。可通过试验找到最适合项目的方案。

> [!TIP]
> 每个使用 GitHub Copilot的项目都应维护完善的指令文件。项目中已有面向 [UI更新][ui-instructions]和 [Astro][astro-instructions]的指令。
>
> 可让 Copilot帮助生成指令文件；不同界面的操作方式不同。
>
> 可在 [awesome-copilot][awesome-copilot]中寻找模板或起点。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 探索项目中的自定义指令文件

1. 打开 `.github/copilot-instructions.md`。
2. 浏览该文件，留意项目简介以及 **Agent notes**、**Code standards**、**Scripts**和 **Repository Structure**等部分。
3. 打开 `.github/instructions`文件夹并浏览。
4. 打开 `.github/instructions/unit-tests.instructions.md`，留意顶部的 `applyTo`字段。
5. 留意其中针对为本项目创建单元测试的具体指令。
6. 最后打开 `.github/instructions/drizzle.instructions.md`并滚动到底部，留意指向其他指令文件和项目文件的链接。

> [!NOTE]
> `copilot-instructions.md`中的 **Code formatting requirements**部分记录了编码标准，但尚未要求代码内文档。下一步将添加 TSDoc文档注释和文件注释头规则。

## 创建变更分支

1. 从上一练习返回 Codespace。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开新终端。
3. 创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 更新指令前使用 Copilot Chat

先在当前指令生效的情况下发送提示，以观察影响。

1. 关闭前一练习的编辑器标签页。
2. 打开 `src/lib/publishers.ts`。
3. 在聊天视图的代理下拉列表中选择 **Agent**。

   ![聊天视图中的代理选择器截图](../../../_images/shared-chat-mode-selector.png)

4.发送：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot探索项目并应用更新。
6. 生成的 helper应是接收 `db`客户端并返回带类型 publishers数组的函数。
7. 留意生成代码是否缺少 TSDoc文档注释和文件级注释头。

## 添加新的仓库级标准

重新打开 `.github/copilot-instructions.md`，找到 **Code formatting requirements**部分（通常在第 27 行附近），在现有标准下方添加：

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

保存 `copilot-instructions.md`。

## 再次运行提示并观察变化

1. 返回 Copilot Chat并选择 **New Chat**清空对话。
2. 再次打开 `src/lib/publishers.ts`。
3.发送相同提示：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 留意生成文件顶部的注释块以及函数的 TSDoc注释。

## 提交指令并推送分支

1. 在终端运行：

   ```bash
   git status
   ```

2. 暂存指令和 helper更新：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

3. 推送分支：

   ```bash
   git push -u origin custom-instructions
   ```

## 创建并合并拉取请求

请 Copilot查找相关 issue、从当前分支创建 PR，并合并到 main：

```plaintext
Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
```

合并后，请 Copilot返回本地 main并拉取最新代码：

```plaintext
Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
```

## 总结和后续步骤

你已探索 Copilot如何从指令文件获取上下文，并使用 VS Code中的 Copilot Chat：

- 发送代码生成提示并观察现有指令的效果；
- 在 `.github/copilot-instructions.md`中添加全仓库标准；
- 再次运行提示并观察代码采用新标准；
- 提交指令更新和 helper基础。

接下来将在[代理模式][next-lesson]中应用这些指令，让 Copilot跨代码库添加新功能。

## 资源

- [GitHub Copilot自定义指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更好的 Copilot自定义指令的 5个技巧][copilot-instructions-five-tips]
- [个人自定义指令][personal-instructions]
- [Awesome Copilot——指令文件及其他资源][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
