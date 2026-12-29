---
title: "练习 1 - 自定义指令（Cloud agent）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：Copilot cloud agent →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务必须以特定方式完成，或 Copilot 应了解背景信息，就应确保相关上下文可用。[指令文件][instruction-files]正是提供此类指导的方式，让 Copilot 不只理解要做什么，还理解如何完成。

在本练习中，你将：

- 探索仓库自定义指令和按路径限定的指令文件如何向 Copilot 提供项目上下文、编码准则和文档标准；
- 在 `.github/copilot-instructions.md`中添加一项新的全仓库标准。

> [!NOTE]
> 与 VS Code 和 CLI 学习路径不同，此处不会运行前后对比提示。Copilot cloud agent 在 GitHub issue 上异步工作，因此难以实时并排展示影响。稍后审查 cloud agent 创建的拉取请求时，你会看到指令文件的影响。

## 指令文件

### 场景

优秀的开发团队通常有一套开发实践准则和要求。例如：

- 数据层始终需要单元测试。
- UI 应采用深色模式并具有现代感。
- 应以 TSDoc 文档注释的形式为代码添加文档。
- 每个文件顶部应有注释块说明文件用途。

通过指令文件，可确保 Copilot 获得正确的信息，并按照上述实践完成任务。

### 自定义指令

自定义指令允许你向 Copilot 提供上下文和偏好，帮助其理解编码风格和需求。你可以指定编码约定、库以及希望包含的注释类型。既可以为整个仓库创建指令，也可以为特定文件类型创建指令，以提供任务级上下文。

指令文件分为两类：

- `.github/copilot-instructions.md`：针对仓库的单个指令文件，Copilot 的**每次**请求都会读取。它应包含项目级信息。
- `.github/instructions/*.instructions.md`：为特定任务或文件类型提供指导。

> [!NOTE]
> 在 IDE 中工作时，指令文件只用于 Copilot Chat 的代码生成，不用于代码补全或下一次编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot cloud agent 在生成代码时都会使用仓库级指令和带 `applyTo` frontmatter 的 `*.instructions.md` 文件。
>
> Copilot还支持其他标准的指令文件，包括 [AGENTS.md 和 CLAUDE.md][custom-instructions-support]。

### 管理指令文件的最佳实践

创建指令文件的方法不止一种，也没有唯一的 AI 使用方式。示例项目展示了一种常见做法：

- 在 `copilot-instructions.md`中保留项目级指导，如构建内容、项目结构和全局编码标准。
- 使用 `*.instructions.md`为文件类型或特定任务提供具体指令。
- 使用自然语言保持指导清晰，并提供代码应当和不应当如何编写的示例。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应维护完善的指令文件。项目中已有面向 [UI 更新][ui-instructions]和 [Astro][astro-instructions]的指令。
>
> 也可让 Copilot 帮助生成指令文件。不同界面的操作方式不同，例如 VS Code 中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI 中的 `/init`。
>
> 可在 [awesome-copilot][awesome-copilot]中寻找模板或起点。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 探索项目中的自定义指令文件

花一点时间阅读仓库附带的指令文件：一个核心 `copilot-instructions.md`以及面向各类任务的 `*.instructions.md`文件。可在编辑器或 GitHub Web UI 中打开。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览该文件，留意项目简介以及 **Agent notes**、**Code standards**、**Scripts**和 **Repository Structure**等部分。
3. 打开 `.github/instructions`文件夹并浏览。
4. 打开 `.github/instructions/unit-tests.instructions.md`，留意顶部的 `applyTo`字段。
5. 留意其中针对为本项目创建单元测试的具体指令。
6. 最后打开 `.github/instructions/drizzle.instructions.md`并滚动到底部，留意它指向的其他指令文件和项目文件。

> [!NOTE]
> `copilot-instructions.md`中的 **Code formatting requirements**记录了项目编码标准，但尚未要求代码内文档。下一步将添加 TSDoc 文档注释和文件注释头规则。

## 添加新的仓库级标准

下面将编辑：添加一条项目级规则，要求文档以 TSDoc 文档注释和文件级注释头出现在代码中。稍后给 cloud agent 分配 issue 时，它会读取此规则。

1. 从 Codespace 终端创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

重新打开 `.github/copilot-instructions.md`，找到标题为 **Code formatting requirements**的部分（通常在第 27 行附近）。在现有标准下方添加：

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

保存 `copilot-instructions.md`。

> [!TIP]
> 仓库级文件适合放置项目级标准。特定语言、文件类型或任务则可使用 `*.instructions.md`文件。

## 提交、推送并合并指令更新

Cloud agent 从 issue 指向的分支读取指令。下一练习中将 issue 分配给 Copilot 时，它会从 `main`创建分支，因此指令更改必须先合并到 `main`。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud`到 `main`的拉取请求并合并。之后，cloud agent处理下一练习中分配的 issue 时会读取这些指令。

> [!TIP]
> 若希望在本研讨会直接使用 `main`，可跳过分支并直接提交。这里保留分支步骤，是为了贴近真实项目的处理方式。

## 总结和后续步骤

你已探索 Copilot 如何从本项目的指令文件获取上下文，并在 `.github/copilot-instructions.md`中添加了新的全仓库标准。本研讨会剩余部分，cloud agent创建的拉取请求也会应用该标准。

接下来，[将第一个 issue 分配给 Copilot cloud agent][next-lesson]。

## 资源

- [GitHub Copilot 自定义指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot——指令文件及其他资源][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
