---
slug: ja-jp/real-world-development/cloud
title: "GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)** は、GitHub Copilot がクラウドで非同期に作業できるようにします。GitHub 上で作業を割り当てると、cloud agent がバックグラウンドでリポジトリを調査し、変更を行い、pull request を作成します。あなたはほかの作業を続けられます。

演習では、cloud agent が従うカスタム指示を追加し、GitHub Issue を割り当てて実装させます。その後、カスタムエージェントを使って作業方法を整え、agents ダッシュボードでセッションを監視・方向付けし、pull request をレビューして結果を反復改善します。

## 演習

| 演習 | トピック | 説明 |
|----------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリと codespace を作成します |
| [1. カスタム指示][ex1] | コンテキスト | cloud agent が従うカスタム指示を追加します |
| [2. Cloud Agent][ex2] | 非同期エージェント | Copilot cloud agent に Issue を割り当てます |
| [3. カスタムエージェント][ex3] | 専門エージェント | カスタムエージェントを確認して使用します |
| [4. エージェントの管理][ex4] | 監視 | エージェントセッションを監視し、方向付けします |
| [5. 反復改善][ex5] | レビュー | PR をレビューし、Copilot の作業を反復改善して次のステップを選びます |

## 前提条件

このワークショップに参加する前に、次のものを用意してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、Enterprise** のいずれかのプランが設定された GitHub アカウント
- [ ] アカウントまたは organization で Copilot cloud agent が有効になっていること

> [!TIP]
> 有料プランを利用していない場合、認証済みの学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。

> [!NOTE]
> Cloud agent は、**Copilot Student、Pro、Pro+、Business、Enterprise** の各プランで利用できます。Copilot Free を除きます。Copilot Business または Enterprise の場合は、管理者が organization で有効化する必要があります。

> [!NOTE]
> このコースでは MCP を扱いません。MCP サーバーについて確認するには、[CLI コース](../cli/)または [VS Code コース](../vscode/)を参照してください。

## はじめる

**[演習 0: 前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
[callout-student-plan-education]: https://github.com/education/students
