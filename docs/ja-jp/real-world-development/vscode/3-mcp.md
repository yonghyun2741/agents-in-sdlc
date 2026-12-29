---
title: "演習 3 - Playwright MCP サーバーでフィルター機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: エージェントモード][previous-lesson] · [次のレッスン: カスタムエージェント →][next-lesson]

エージェントモードでフィルター機能を構築しました。pull request を作成する前に、ブラウザーで実際に動作することを確認します。Playwright MCP サーバーを接続し、Copilot にブラウザーを操作させて機能をテストします。

この演習では、次のことを行います。

- Model Context Protocol (MCP) と MCP サーバーが Copilot に追加するツールを理解します。
- Playwright MCP サーバーをワークスペースに追加します。
- Copilot にブラウザーでフィルター機能を手動テストさせます。
- ブランチを公開し、フィルター作業の pull request を作成します。

## Model Context Protocol (MCP) とは

[Model Context Protocol (MCP)][mcp-blog-post] は、Copilot がエディター外のツールやサービスに接続する標準的な方法です。MCP サーバーは、エージェントと外部ツールやサービスの橋渡しを行います。

代表的な MCP サーバーには次のものがあります。

- **[GitHub MCP Server][github-mcp-server]**: GitHub リポジトリ、Issue、pull request を管理する API にアクセスします。
- **[Playwright MCP Server][playwright-mcp-server]**: Playwright を使ってブラウザーを操作します。

> [!CAUTION]
> MCP サーバーはほかの依存関係と同じように扱ってください。ソースコードを確認し、公開元を検証し、セキュリティへの影響を考慮してください。

## MCP 設定を確認する

`.vscode/mcp.json` に、ワークスペースで利用できる MCP サーバーが設定されています。

1. `.vscode/mcp.json` を開きます。
2. 次のように `github` サーバーが設定されていることを確認します。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

この `github` エントリにより、Copilot はバックログの Issue を読み取れます。

## Playwright MCP サーバーを追加する

1. `.vscode/mcp.json` に `playwright` エントリを追加します。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. ファイルを保存します。

`playwright` はローカルサーバーなので、VS Code は `npx @playwright/mcp@latest` を実行して起動します。`--headless` はブラウザーを画面表示せずに実行します。

> [!NOTE]
> ブラウザーがないと報告された場合は、`npx playwright install chromium` を実行してください。

## サーバーを起動して信頼する

VS Code は MCP サーバーを必要時に起動します。

1. `.vscode/mcp.json` の `playwright` エントリ上部に表示される **Start** を選択します。
2. 信頼確認が表示されたら、設定をレビューして信頼を選択します。

## フィルター機能をテストする

次のプロンプトで、Playwright MCP サーバーを使ったテストを依頼します。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot がブラウザーを起動し、各手順を実行し、観察結果を報告します。Issue の受け入れ基準と照合し、問題があれば修正を依頼します。

## ブランチを公開して pull request を作成する

1. VS Code の **Source Control** で変更を確認します。
2. **+** アイコンで変更をステージします。
3. **Sparkle** ボタンでコミットメッセージを生成します。
4. **Publish** を選択してブランチを push します。
5. Copilot Chat を開き、GitHub Issue に関連付けられた PR 作成を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

6. 表示された PR リンクを開きます。いまはマージしないでください。

## まとめと次のステップ

この演習では、Playwright MCP サーバーを使ってフィルター機能をブラウザーでテストし、pull request を作成しました。次に、アクセシビリティ作業用の[カスタムエージェントを作成][next-lesson]します。

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp-server]: https://github.com/github/github-mcp-server
