---
title: "演習 2 - Copilot エージェントモードで新機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションへの小さな更新でも、複数ファイルの変更、テスト実行、デバッグなどが必要になります。Copilot エージェントモードは、プロジェクト構造を探索し、必要な更新を行い、テストを実行し、発見した問題を修正する作業を支援します。

> [!NOTE]
> エージェントモードと cloud agent は異なる体験を提供します。エージェントモードは IDE 内で素早いフィードバックを得ながら作業し、cloud agent は Issue と pull request を介して非同期に作業します。

この演習では、次のことを学びます。

- エージェントモードがプロジェクトを探索し、関連ファイルを特定して変更を連携させる仕組み
- エージェントモードが UI とデータ層全体に機能を実装する方法
- マージ前に生成された変更とテストをレビューする方法

## シナリオ

ゲーム数が増えるため、ユーザーはカテゴリと発行元でフィルターできる必要があります。前の演習で publishers helper を追加済みなので、エージェントモードで残りのデータ層、UI、テストを実装します。

## Tailspin Toys サイトを実行する

変更前に、現在のサイトを確認します。

1. 前の演習の後は `main` ブランチに戻っているはずです。
2. Codespace 内でターミナルを開きます。
3. フィルター作業用のブランチを作成します。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドでサイトを起動します。

   ```bash
   npm run dev
   ```

5. Astro サーバーがポート `4321` を利用可能にしたら、ブラウザーで `http://localhost:4321` を開きます。

> [!NOTE]
> Codespaces で localhost リンクを選択すると、`https://<your-codespace-name>-4321.app.github.dev/` に転送される場合があります。

### サイトの機能を確認する

- **Home Page**: タイトル、画像、説明を含むボードゲーム一覧を表示します。
- **Game Details Page**: ゲームを選択すると、タイトル、説明、発行元、カテゴリなどの詳細を表示します。

## Copilot でバックログを確認する

テンプレートからプロジェクトを作成すると、Issue のバックログが自動生成されています。Copilot に内容を確認させます。

1. Copilot Chat のエージェントピッカーから **Agent** を選択します。
2. モデルとして **Claude Sonnet 4.5** を選択します。
3. 次のプロンプトを送信します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. コマンドの実行を承認し、生成された Issue 一覧を確認します。

> [!CAUTION]
> Copilot は確率的なツールなので、提案はワークショップの例と完全には一致しない場合があります。これは想定された動作です。

## 指示ファイルを確認する

エージェントを使う前に、`.github/instructions/ui.instructions.md` を確認します。このファイルには、機能追加のアーキテクチャ、コンポーネント設計、テスト、アクセシビリティに関するガイダンスがあります。

指示ファイルはほかの指示ファイルやプロジェクトファイルを参照できます。パスは指示ファイルの場所を基準に解決されるため、再利用しやすくなります。

## フィルター機能を実装する

フィルター機能には、次の更新が必要です。

- データ層（`src/lib/`）のフィルター処理を追加または改善する。
- フィルター動作のテストを追加または更新する。
- ゲーム一覧ページにフィルター UI を追加する。

1. 現在の会話を続けるか、**New Chat** を選択します。
2. **Add Context**、**Instructions**、`ui` を選択して指示ファイルを追加します。
3. エージェントピッカーで **Agent** を選択します。
4. モデルで **Claude Sonnet 4.5** を選択します。
5. 次のプロンプトを送信します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを探索し、関連ファイルを特定し、変更を加えてテストを実行する様子を確認します。
7. テスト実行を求められたら **Continue** を選択します。
8. 生成されたコードとテストを確認します。
9. ブラウザーでフィルター機能を確認します。
10. 問題がなければ、Copilot Chat の **Keep** を選択します。

> [!CAUTION]
> AI が生成したコードは必ずレビューしてください。

## まとめと次のステップ

Copilot エージェントモードを使って、Tailspin Toys にフィルター機能を追加しました。

次に、[Playwright MCP サーバーで機能をテスト][next-lesson]し、pull request を作成します。

## リソース

- [Copilot ask、edit、agent モード][choose-mode]
- [VS Code のエージェントモード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
