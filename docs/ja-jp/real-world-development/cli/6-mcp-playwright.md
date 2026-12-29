---
title: "レッスン 6 - Playwright MCP を使って機能を検証する"
description: "Copilot CLI で Playwright MCP を確認または設定し、ブラウザーでフィルター機能を確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

コードを書くだけでは不十分です。データや外部サービスを扱い、Copilot が利用できる追加の自動化を用意する必要があります。ここで MCP サーバーが役立ちます。MCP サーバーにより、Copilot は CLI に組み込まれた機能だけでなく、外部のツールやサービスも利用できます。

このレッスンでは、次のことを行います。

- Model Context Protocol (MCP) と、Copilot CLI が MCP を使用する仕組みを理解します。
- Playwright MCP サーバーが利用できない場合は追加します。
- エージェントにブラウザーを操作させ、フィルター機能を確認します。

## シナリオ

単体テストや end-to-end テストは重要ですが、UI の更新を検証するには実際に UI を操作する必要があります。Copilot にユーザーと同じように作業中の Web サイトを操作させ、更新が期待どおりに動作するかを確認します。

## Model Context Protocol (MCP) とは

[Model Context Protocol (MCP)][mcp-blog-post] は、AI エージェントが外部ツールやサービスと通信する仕組みです。MCP を使うことで、AI エージェントはリアルタイムの外部ツールやサービスにアクセスし、ユーザーに代わって操作を実行できます。

ツールとリソースには MCP サーバー経由でアクセスします。MCP サーバーは、AI エージェントと外部ツールやサービスの橋渡しを行います。各 MCP サーバーは、エージェントが利用できるツールとリソースのセットを提供します。

代表的な MCP サーバーには次のものがあります。

- **[GitHub MCP Server][github-mcp]**: GitHub リポジトリ、Issue、pull request を管理する API へのアクセスを提供します。
- **[Playwright MCP Server][playwright-mcp-server]**: Playwright を使ったブラウザー自動化機能を提供します。

ほかにも多くの MCP サーバーがあります。GitHub はエコシステムの検索と利用を支援する [MCP registry][mcp-registry] を提供しています。

> [!CAUTION]
> MCP サーバーはプロジェクトのほかの依存関係と同様に扱ってください。使用前にソースコードを確認し、公開元を検証し、セキュリティへの影響を考慮してください。

## Playwright MCP サーバーを追加する

Playwright MCP サーバーが利用できない場合は追加し、Copilot がユーザーと同じように Web サイトを操作できるようにします。

> [!NOTE]
> Playwright MCP が Copilot CLI にすでに設定されている場合は、セットアップを省略して次のセクションに進んでください。

1. Codespace に戻ります。
2. Copilot CLI で次のコマンドを入力し、MCP サーバー追加ダイアログを開きます。

   ```plaintext
   /mcp add
   ```

3. 名前に `playwright` を入力し、<kbd>Tab</kbd> を押します。
4. サーバータイプ **STDIO** を確認し、<kbd>Enter</kbd> を押してから <kbd>Tab</kbd> を押します。
5. **Command** ダイアログに次を貼り付けます。

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. <kbd>Control</kbd>+<kbd>S</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) を押してサーバーを保存します。
7. <kbd>Esc</kbd> を押して MCP ダイアログを終了します。

## Playwright を使って Copilot に機能を確認させる

これまでフィルター機能を手動で確認しました。次は、Copilot に利用可能な Playwright MCP サーバーを使って確認します。

1. 次のプロンプトで、Playwright MCP サーバーを使った機能検証を依頼します。

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> Copilot は通常 MCP サーバーを自動的に判断できるため、明示的に指定する必要はありません。ただし、利用するツールを把握している場合は案内することで、より一貫した結果を得やすくなります。

2. Copilot がブラウザーで実行する手順を確認します。
3. レポートを読み、すべての動作が期待通りか確認します。

## まとめと次のステップ

おめでとうございます。Copilot CLI から Playwright MCP サーバーを使って、実際のブラウザーでフィルター機能を確認できました。次に、スキルとブラウザーツールを専門的な役割にまとめた[QA カスタムエージェントを作成][next-lesson]します。

## リソース

- [MCP とは、なぜ注目されているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [Copilot CLI に MCP サーバーを追加する][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
