---
title: "课程 9 - GitHub Copilot CLI 中的斜杠命令"
description: "探索用于管理上下文、选择模型、共享会话和可选云代理委派的斜杠命令。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

与优秀的 CLI 工具一样，GitHub Copilot CLI 提供许多斜杠命令用于交互。这些命令公开高级功能、后台信息和更多配置选项。你已使用过 `/diff`、`/mcp`、`/skills`、`/agent` 和 `/pr`，下面再探索几个实用命令。

在本课程中，你将：

- 使用 `/context`和 `/compact`了解 Copilot 如何管理对话上下文。
- 使用 `/model`了解可用模型。
- 了解 `/share`如何导出或共享会话。
- 探索用于并行工作、工作树和委派给云代理的可选命令。

## 场景

核心 CLI 工作流已经完成。现在了解几项附加能力：管理上下文、切换模型、共享会话，以及选择性地委派任务给 [Copilot cloud agent][about-cloud-agent]。

## 探索 Copilot CLI 上下文

处理大型或复杂任务时，可能会达到模型的最大上下文窗口。Copilot CLI 会在需要时自动压缩对话，也可通过斜杠命令自行检查或压缩。

1. 返回 Codespace；如果尚未打开，请从仓库根目录启动 Copilot CLI。
2. 输入：

   ```plaintext
   /context
   ```

3. 留意模型、当前令牌使用量，以及上下文如何划分为系统指令、工具、消息和空余空间。
4. 压缩对话：

   ```plaintext
   /compact
   ```

5. 再次输入 `/context`并比较结果。如果对话本就很短，变化可能不明显。

> [!NOTE]
> 上下文窗口填满时，Copilot CLI 会自动压缩。希望自行控制压缩时机，可使用 `/compact`。切换到不相关任务并希望重新开始时，可使用 `/clear`或 `/new`。

## 选择模型

不同模型各有优势，开发者也有不同偏好。Copilot CLI 允许列出并选择要使用的模型。

1. 输入：

   ```plaintext
   /model
   ```

2. 浏览可用模型及使用信息。
3. 保持当前模型、选择其他模型，或按 <kbd>Esc</kbd>关闭列表。

## 共享会话

团队协作和分享经验有助于大家更好地使用 AI 工具。`/share`可以将会话导出为 Markdown 或 HTML 文件、创建可共享链接，或发布 GitHub gist。

1. 输入 `/help`并查看当前版本中的 `/share`选项。
2. 如果希望共享此会话，请选择适合需求的目标，例如使用 `/share file`导出本地 Markdown 文件。
3. 发送或发布前，先审查导出的内容。会话导出可能包含提示词、回答和项目详情。

发布链接或 gist 是可选的。不要发布团队无意共享的仓库或对话内容。

## 可选：扩展或委派

核心研讨会已经完成。Copilot CLI还提供用于大型任务的命令：

- `/fleet`可以将独立子任务分配给多个子代理并并行运行。
- `/worktree`可以为独立任务创建隔离的 Git 工作树。
- `/delegate`可以将任务发送给异步工作的 Copilot cloud agent，该代理可能会创建拉取请求。

这些命令是可选的，因为它们可能创建额外工作树或远程工作。尝试前，请先开始一个范围明确的新任务，并通过常规工作流审查结果。如果希望深入了解异步代理工作，请继续学习[云代理研讨会][cloud-workshop]。

## 总结和后续步骤

在 Copilot CLI 中使用斜杠命令可以配置工具、共享会话并查看后台运行情况。在本课程中，你：

- 使用 `/context`和 `/compact`了解 Copilot 如何管理对话上下文。
- 使用 `/model`了解可用模型。
- 了解了 `/share`如何导出或共享会话。
- 探索了用于并行工作、工作树和委派给云代理的可选命令。

Copilot CLI 中还有更多斜杠命令可供探索！现在，先通过[回顾所学内容][next-lesson]和后续学习步骤结束旅程。

## 资源

- [Copilot CLI 命令参考][cli-reference]
- [Copilot CLI 中的上下文管理][context-management]
- [关于 Copilot cloud agent][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
