---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 件の PR マイルストーン、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

GitHub Copilot CLI を使って、Tailspin Toys のワークフローに取り組みました。

## リリースしたもの

1. **星評価**: ゲームカードに既存の評価と未評価状態を表示し、最初の PR をマージしました。
2. **フィルター機能と品質ワークフロー**: フィルター機能を実装し、指示を更新し、`quality-checks` スキルをカスタマイズし、QA プロファイルとテストを追加しました。

フィルター機能の計画から PR 作成まで、同じ会話とブランチを使用しました。

## 検証方法

単体テスト、手動ブラウザー確認、Playwright MCP を使ったブラウザー検証を組み合わせました。`quality-checks` スキルはテスト、lint、型チェックを実行し、明確なレポート形式で結果を返しました。

テストは実際の不足を補うものにします。スキップされたチェック、失敗、ツール不足を成功として扱わないでください。マージ前にコードと証拠を確認してください。

## ベストプラクティス

- 指示はプロジェクトの標準を定義します。
- スキルは繰り返し行うタスクを説明します。
- カスタムエージェントは専門的な役割を定義します。
- MCP サーバーは外部ツールを接続します。
- エージェントの要約だけでなく、実際の変更とツールの結果をレビューします。

タスクに合わせてモードとモデルを選びます。複雑な作業は計画から始め、明確で分離されたタスクには Autopilot を使用し、対象を絞った変更では Interactive モードで作業を続けます。

## 次のステップ

学んだことを実際のプロジェクトで継続的に利用してください。実稼働コード、趣味のプロジェクト、長年構想している小さなアプリに活用し、チームと学びを共有してください。

- [VS Code ハーネス][vscode-harness]
- [Copilot app ハーネス][app-harness]
- [Cloud agent ハーネス][cloud-harness]

## リソース

- [GitHub Copilot CLI について][about-copilot-cli]
- [Copilot CLI の使い方][using-copilot-cli]
- [Agent Skills][agent-skills]
- [MCP servers][mcp-servers]

[previous-lesson]: ../9-cli-power-tools/
[vscode-harness]: ../../vscode/
[app-harness]: ../../app/
[cloud-harness]: ../../cloud/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[using-copilot-cli]: https://docs.github.com/copilot/how-tos/use-copilot-agents/use-copilot-cli
[agent-skills]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[mcp-servers]: https://docs.github.com/copilot/customizing-copilot/using-model-context-protocol
