---
title: "実世界の開発"
slug: ja-jp/real-world-development
authors:
  - geektrainer
lastUpdated: 2026-09-16
---

現実的なシナリオ、完全なアプリケーション、共有バックログを使って、ソフトウェア開発ライフサイクル全体で GitHub Copilot を確認します。変更の計画、コード作成、動作テスト、pull request のレビュー、エージェントによる作業管理を反復的に行います。

## シナリオ

あなたは、ボードゲーム向けクラウドファンディングを提供する架空の企業 Tailspin Toys の開発者です。チームのバックログは GitHub Issue として登録済みで、フィルターやページネーションなどの機能追加に加え、アクセシビリティやコーディング標準などの品質改善を選択できます。

## 環境を選択する

GitHub Copilot は、作業場所に応じて利用できます。構築方法に合った環境を選択してください。各ワークショップは独自のセットアップから始まり、共有の Tailspin Toys シナリオを使用します。

### [GitHub Copilot CLI][cli]

ターミナルでエージェント型アシスタントを使用します。Plan モードと Autopilot モード、指示、スキル、カスタムエージェント、Playwright MCP、Agent Merge、便利な slash command を扱います。

### [GitHub Copilot app][app]

並列エージェントセッションを実行し、セッションモードを切り替え、キャンバスで共同作業し、デスクトップアプリで GitHub Issue と pull request を管理します。

### [GitHub Copilot cloud agent][cloud]

GitHub Issue を非同期エージェントに割り当て、作業をガイドし、進行状況を監視し、作成された pull request をレビューします。

### [Visual Studio Code][vscode]

Visual Studio Code と GitHub Codespaces で GitHub Copilot を使用します。エディターを離れずに、Copilot Chat のエージェントモード、MCP サーバー、カスタムエージェントを扱います。

[cli]: cli/
[app]: app/
[cloud]: cloud/
[vscode]: vscode/
