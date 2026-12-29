---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

ほぼすべての組織には技術的負債があります。未解決のセキュリティ問題、更新が必要なレガシーコード、実装する時間がないためバックログに残った機能要求などです。GitHub Copilot cloud agent は、コード更新や機能追加を自律的に実行できます。作業完了後は、人間がレビューするためのドラフト PR を作成します。

この演習では、次のことを確認します。

- コード生成用環境のカスタマイズ
- セキュリティを考慮した操作
- 明確にスコープを定義した Issue の重要性
- Issue を Copilot に割り当てる方法

## シナリオ

Tailspin Toys は技術的負債に対処します。最初のサイト作成を担当した契約業者がドキュメントを十分に整備しなかったため、ドキュメントがほぼ存在しません。まず、アプリケーションのエクスポート関数すべてに TSDoc コメントを追加します。

また、デザインチームはゲーム発見体験を改善したいと考えています。各ゲーム詳細ページに、同じカテゴリの関連ゲームを表示し、ユーザーがほかのタイトルを確認できるようにします。今は UX の受け入れテストに使える程度の実装で十分です。

## GitHub Copilot cloud agent を利用する

[GitHub Copilot cloud agent][copilot-agents] は、人間の開発者と同じようにバックグラウンドでタスクを実行できます。[GitHub Issue を Copilot に割り当てる][assign-issue]と、進捗を追跡するドラフト PR を作成し、環境を準備して作業を開始します。セッションの進行中または完了後に内容を確認できます。

## Issue のスコープを明確にする

Copilot にタスクを任せる場合も、明確な要件とスコープが必要です。[cloud agent のタスクスコープを決めるベストプラクティス][cloud-agent-best-practices]を確認してください。作業を段階に分け、学び、実験し、必要に応じて調整します。

## リポジトリのカスタム指示

前の演習で、カスタム指示が Copilot の作業を導く仕組みを確認しました。Copilot cloud agent に作業を割り当てる前に、リポジトリに含まれる指示ファイルを読み、効果を確認できるようにします。

- `.github/copilot-instructions.md` の **Code standards** セクションで、TypeScript の慣例と TSDoc コメントの要件を確認します。
- `.github/instructions/unit-tests.instructions.md` の `applyTo` フィールドで、指示が `**/*.test.ts` に適用されることを確認します。

## cloud agent の開発環境

Copilot にタスクを割り当てる場合も、通常の開発と同様に特定の環境とセットアップスクリプトが必要です。cloud agent は [GitHub Actions][github-actions] を環境に使用します。

`.github/workflows/copilot-setup-steps.yml` のセットアップワークフローを使うと、作業前に必要なツールと依存関係を準備できます。ラボでは、Node.js、プロジェクト依存関係、end-to-end テスト用ブラウザー、移行済みかつ初期データを投入済みの SQLite データベースを準備できる設定を使用します。

```yaml
name: "Copilot Setup Steps"

on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"
      - name: Install JavaScript dependencies
        run: npm ci
      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium
      - name: Migrate + seed the local SQLite database
        run: npm run db:setup
```

## ドキュメントを追加する Issue を作成する

1. GitHub のリポジトリをブラウザーで開きます。
2. **Issues** タブを選択し、**New issue** を選択します。
3. **Blank issue** を選択します。
4. タイトルを `Code lacks documentation` にします。
5. 説明を次の内容にします。

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

6. Issue を作成し、右側の **Assign to Copilot** を選択して割り当てます。
7. **Pull Requests** タブで生成された draft PR を確認します。
8. セッションが完了するまで数分かかる場合があります。作業中はほかのタスクを進められます。

## 関連ゲームのセクションを追加する Issue を作成する

デザインチームのために、ゲーム詳細ページへ関連ゲームセクションを追加します。

1. 新しい Issue を作成し、タイトルを `Show related games on the game details page` にします。
2. 説明には次の要件を含めます。

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

3. Issue を作成し、Copilot に割り当てます。

## まとめと次のステップ

Copilot cloud agent に Issue を割り当てると、テクニカルデットや機能追加を非同期で進められます。次に、[カスタムエージェントの作成と使用][next-lesson]に進みます。

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
