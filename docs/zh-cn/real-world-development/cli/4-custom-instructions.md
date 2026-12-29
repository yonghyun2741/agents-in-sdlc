---
title: "课程 4 - 使用自定义指令引导 Copilot"
description: "探索仓库指令，添加文档标准，并将其应用于筛选代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。如果任务必须以特定方式完成，应让 Copilot 获得相应指导。[指令文件][instruction-files]不仅说明需要什么代码，还说明代码应如何组织。筛选功能已经实现，下面将探索 Copilot 使用过的指令，添加文档标准，并将其应用于代码。

在本课程中，你将：

- 探索仓库指令和按路径限定的指令文件如何传递给代理。
- 更新指令文件以确保遵循编码标准。
- 查看指令文件对代码的影响。

## 场景

和优秀的开发团队一样，Tailspin Toys 为开发实践制定了一套准则和要求，其中包括：

- 注释应说明意图和非显而易见的决策，而不是复述代码。
- `db/` 和 `src/lib/` 中的导出函数应使用 TSDoc/JSDoc 说明用途、参数和返回值，并在适用时包含可注入的 `db` 参数。
- 可复用的 Astro 组件应说明其 `Props` 合约；相关代码变化时，注释应保持同步。
- 保留现有格式和 lint 指导。

通过指令文件，你可以确保 Copilot 获得正确信息，并按上述实践完成任务。

## 指令文件

自定义指令允许你向 Copilot 提供上下文和偏好，帮助其理解你的编码风格与需求。此功能可以引导 Copilot 提供更相关的建议和代码片段。你可以指定编码约定、库以及希望在代码中包含的注释类型。既可以为整个仓库创建指令，也可以为特定文件类型创建指令，以提供任务级上下文。

指令文件有两种：

- `.github/copilot-instructions.md`：针对仓库的单个指令文件，Copilot 的**每次**请求都会读取此文件。它应包含适用于大多数请求的项目级信息。
- `.github/instructions/*.instructions.md`：为特定语言、文件类型或任务提供指导。

> [!NOTE]
> 其他指令格式和支持程度因环境而异。依赖特定格式前，请查阅[自定义指令支持参考][custom-instructions-support]。

## 探索项目中的自定义指令文件

入门项目已包含一组指令文件。在修改前先进行探索，以便观察影响。

1. 返回 Codespace。
2. 在 Codespaces 编辑器（不是终端）中打开 `.github/copilot-instructions.md`。
3. 浏览该文件，留意项目简介和编码指导。这些指令适用于仓库中 Copilot 的每次交互。
4. 打开 `.github/instructions` 文件夹并浏览其中的文件。可看到包含 Astro 文件、Drizzle 数据层、测试等的指令。
5. 打开 `.github/instructions/unit-tests.instructions.md`。留意顶部的 `applyTo` 字段，它使用 glob 指定指令适用的文件。
6. 打开 `.github/instructions/drizzle.instructions.md`，留意其指向其他指令文件和现有项目文件的链接。这样可以将大型指令集拆分为较小、可复用的文件，并让 Copilot 遵循示例。

## 更新指令以符合团队指导

现有文件是良好的起点，但仍有缺口。修改核心的 `copilot-instructions.md`，确保新生成的 TypeScript 包含 TSDoc 注释。

1. 在 `.github/copilot-instructions.md` 中找到标题为 **Code formatting guidance** 的部分，通常位于第 35 行附近。
2. 将以下内容添加为最后一个项目：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

保存文件后，它会自动保存！

## 使用更新后的指导

对话开始时，Copilot CLI 会加载仓库指令。保存更新后的指令后，退出并恢复筛选对话，以便 Copilot 在保留功能上下文的同时使用新指导。

1. 如果筛选对话仍在运行，输入 `/exit`关闭它。Copilot CLI 会自动保存对话。
2. 在当前 `game-filters-cli` 分支的仓库根目录恢复保存的对话：

   ```bash
   copilot --resume
   ```

   如果出现提示，请选择筛选对话，并确认已检出 `game-filters-cli` 分支。
3. 请 Copilot 应用更新后的指导：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff`并浏览变更后的 TypeScript 文件。留意新生成的 TSDoc 注释，并确认其准确说明了代码。

## 总结和后续步骤

你已探索 Copilot CLI 如何从指令文件获取上下文，并将新标准应用到功能中，具体完成了：

- 探索仓库指令和按路径限定的指令文件如何传递给代理。
- 更新指令文件以确保遵循编码标准。
- 观察指令文件对代码的影响。

接下来，你将[自定义并运行可复用的 quality-checks 技能][next-lesson]，确保持续运行 lint 和测试。

## 资源

- [为 Copilot CLI 添加自定义指令][instruction-files]
- [自定义指令支持][custom-instructions-support]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [Awesome Copilot——指令文件及其他资源][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
