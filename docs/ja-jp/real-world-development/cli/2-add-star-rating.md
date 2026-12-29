---
title: "レッスン 2 - 星評価の追加：小さな成果"
description: "Copilot CLI を使ってゲームカードに小さな変更を加え、転送されたブラウザーでレビューし、最初の pull request としてマージします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Copilot CLI をインストールして会話を試したら、プロジェクトへの最初の変更を行います。変更は小さく保ちます。ゲームにはデータ内の星評価がありますが、ホームページのゲームカードにはまだ表示されていません。エージェントに既存の評価を表示してもらい、変更をレビューし、最初の pull request としてマージします。

このレッスンでは、次のことを行います。

- 機能ブランチで対象を絞った Copilot の会話を開始します。
- プロジェクトに小さな変更を依頼します。
- `/diff` を使って変更をレビューします。
- 転送されたブラウザーでアプリを実行し、変更を確認します。
- 最初の pull request を作成してマージします。

## シナリオ

Tailspin Toys の各ゲームには星評価があり、すでにゲーム詳細ページに表示されています。一方、ホームページのゲームカードには、タイトル、カテゴリ、発行元、説明しか表示されていません。ウォームアップとして、エージェントに各カードへ既存の評価を表示させます。これは小さく独立した変更で、最初のセッションに適しています。

## 会話の構成

**会話**は、Copilot CLI にタスクを依頼する作業場所です。Copilot app と異なり、通常の CLI 会話では専用の worktree を作成せず、ターミナルで現在チェックアウトされているリポジトリと Git ブランチを使用します。保存された会話から後で再開できる一方、ファイルとブランチはディスク上の通常の Git 状態として残ります。

会話では、次の 3 種類の情報を確認できます。

- プロンプトとエージェントの回答
- プロジェクトを探索してファイルを編集するエージェントのツール操作
- `/diff` で確認できる変更

## 会話を開始して変更を依頼する

1. Codespace に戻ります。
2. ターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押します。
3. 次のコマンドで Copilot を起動します。

   ```bash
   copilot --yolo
   ```

4. スラッシュコマンド `/new` を入力し、<kbd>Enter</kbd> を押して新しいセッションを開始します。
5. 次のプロンプトで変更を依頼します。

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot はプロジェクトを探索し、ゲーム詳細の表示に使用するファイルを特定し、必要なコードを作成します。これで Copilot CLI を使って新しい機能を追加できました。

## 差分をレビューする

小さな変更でも、マージ前には AI が生成したすべての変更をレビューします。

1. `/diff` を入力し、変更されたファイルをすべて確認します。
2. 評価がある場合は数値として表示され、`starRating` が `null` の場合は `No rating yet` と表示されることを確認します。
3. テストが両方の状態をカバーしていることを確認します。
4. Copilot が実行したチェックの結果を確認し、失敗があれば修正を依頼します。
5. レビューが完了したら、<kbd>Esc</kbd> を押して差分画面を終了します。

> [!NOTE]
> Copilot を含む生成 AI は確率的で決定的ではないため、正確なコードは毎回変わる場合があります。特定の実装ではなく、期待どおりに動作するかをレビューしてください。

## 変更を確認する

コードを読むだけで動作を推測するのではなく、Codespaces が転送するブラウザーで更新された UI を確認します。

1. Copilot にアプリの起動を依頼します。

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces がポート `4321` を利用可能になったことを報告したら、**Open in Browser** を選択します。
3. ゲームカードに評価が 5 点満点で表示されることを確認します。
4. Copilot に、起動したサーバーの停止を依頼します。

   ```plaintext
   Stop the development server you started.
   ```

## 最初の pull request を作成してマージする

1. デフォルトエージェントに変更のコミットを依頼します。

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. `/pr create` を入力します。Copilot CLI は既存のコミットを push し、PR の URL を表示します。
3. 表示された URL を <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら選択して PR を開きます。
4. 変更されたファイルとチェックをレビューします。
5. 準備ができたら、**Merge pull request** を選択してマージを確定します。
6. Codespace に戻り、`/exit` で Copilot CLI を終了します。
7. ローカルの `main` を更新します。

   ```bash
   git checkout main
   git pull
   ```

## まとめと次のステップ

おめでとうございます。GitHub Copilot CLI を使って最初の変更を提供できました。次に、フィルター Issue から開始し、[Plan モードと Autopilot モード][next-lesson]を使って、より大きな機能を構築します。

## リソース

- [GitHub Copilot CLI について][about-copilot-cli]
- [Copilot CLI コマンドリファレンス][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
