---
title: "レッスン 3 - エージェントモード：Plan と Autopilot"
description: "Plan モードでアプローチを合意し、Autopilot モードで Issue からフィルターを構築し、Interactive モードで結果をレビューします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

小さな機能の追加から始めましたが、大きな変更にはより堅牢なプロセスが必要です。GitHub Copilot CLI は組織の既存ワークフローに沿って動作するため、適切なものを適切な方法で構築できます。このレッスンから、典型的なエージェント駆動の開発プロセスを扱います。Issue を使って新機能を生成し、コードの妥当性と機能の動作を確認し、最終的にプロジェクトへマージします。

> [!NOTE]
> この機能ワークフローでは、同じ会話とブランチを継続して使用します。通常はファイルの種類ごとにブランチや PR を分けますが、このワークショップではコア概念に集中できるよう作業を簡略化します。

このレッスンでは、次のことを行います。

- GitHub Issue から新しい Copilot 会話を開始します。
- Plan モードで要件を定義します。
- Autopilot モードで新機能を実装します。
- コードをレビューします。
- 転送されたブラウザーで機能を手動検証します。

その後、リポジトリの指示を更新し、既存の `quality-checks` スキルをカスタマイズし、MCP による検証を追加し、QA エージェントを作成し、機能の PR を作成します。

## シナリオ

Tailspin Toys のカタログは拡大中で、訪問者はカテゴリと発行元でゲームを絞り込める必要があります。バックログ Issue に機能の概要はありますが、カテゴリの組み合わせ方などの詳細についてはコーディング前に合意が必要です。Plan モードで判断を整理し、Autopilot モードで範囲を限定した実装を承認します。

## 基本的な開発フロー

AI コーディングエージェントを導入しても、基本的な流れは変わりません。むしろ重要性が高まります。多くの開発者は次の流れに従います。

1. 対処すべき内容を記した Issue から開始する。
2. 作成する内容の計画を立てる。
3. コードを構築してレビューする。
4. テストを実行してコードを検証する。
5. 新機能を手動で検証する。
6. pull request (PR) を作成する。
7. コードをレビューし、CI が成功したらマージする。

標準的な方法に従うことで、AI が生成したコードが要件を満たし、手作業のコードと同じ検証を受けられます。

## 会話モード

**会話モード**は、エージェントに与える自律性を制御します。<kbd>Shift</kbd>+<kbd>Tab</kbd> を押してモードを切り替えます。

- **Interactive**: ユーザーとエージェントが協力します。エージェントは変更案を提示し、次に進む前に入力を待ちます。
- **Plan**: エージェントはまず計画を作成し、プロジェクトファイルの編集を行いません。
- **Autopilot**: エージェントはコードの記述、テストの実行、完了までの反復を自律的に行います。

まず Plan モードで開始し、計画をレビューしてから Autopilot モードで実装します。

## Issue から開始する

1. Codespace に戻り、停止している場合は再起動します。
2. 星評価の PR がマージ済みであることを確認します。
3. ターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押します。
4. `main` を更新し、フィルター作業用のブランチを作成します。

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Copilot CLI を起動します。

   ```bash
   copilot --yolo
   ```

6. <kbd>Tab</kbd> を 2 回押して **Issues** タブを開きます。
7. <kbd>A</kbd> を押してすべての Issue を表示します。
8. 矢印キーで、**Allow users to filter games by category and publisher** という Issue を選択します。
9. <kbd>C</kbd> を押して Issue をプロンプトに追加し、**Session** タブに戻ります。

プロンプトは `#7` または類似の番号で始まります。`#` を使うと、GitHub の Issue または pull request (PR) をコンテキストに追加できます。

## フィルター機能を計画する

計画により、Copilot に実装を任せる前に機能やタスクのアプローチを定義できます。複雑な作業では計画に時間を使うことをお勧めします。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Plan モードに切り替えます。モード表示に **Plan** と表示されることを確認します。
2. 前の手順で追加した Issue の参照に続けて、次のプロンプトを入力します。

   ```plaintext
   Create a plan for implementing this feature.
   ```

3. フィルターの動作について Copilot が質問する場合があります。決定に基づいて回答します。
4. 計画が完成したら、<kbd>Control</kbd>+<kbd>E</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) を押して計画を展開します。
5. 計画を上から下まで確認します。
6. 決定と一致しない部分があれば、修正を依頼します。

## Autopilot を承認する

計画の作成とレビューが完了したら、実装を開始します。

1. **Accept plan and build on autopilot (recommended)** または、インストール済みバージョンの類似ラベルを選択します。
2. モード表示に **Autopilot** と表示されることを確認します。
3. Copilot が計画に沿って反復し、コードを生成し、テストを実行する様子を確認します。

> [!NOTE]
> 承認すると実装がすぐに開始される場合があります。先に計画を確認してください。依存関係不足やポート競合が報告された場合は、チェックが完了したものとして扱う前にセットアップを解決します。

## 実装をレビューして検証する

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Interactive モードに切り替えます。
2. `/diff` を入力し、フィルターの実装とテストを確認します。
3. 結果を Issue と計画時の判断と比較します。
4. レビューが完了したら、<kbd>Esc</kbd> を押して差分画面を終了します。
5. プロジェクトのチェック結果を確認し、失敗があれば Copilot に解決を依頼します。

## 新機能を確認する

1. Copilot にアプリの起動を依頼します。

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces がポート `4321` を利用可能になったことを報告したら、**Open in Browser** を選択します。
3. カテゴリフィルター、発行元フィルター、計画で決めた組み合わせを確認します。
4. リセットと結果なしの動作が Issue と決定に一致することを確認します。
5. Codespace に戻り、Copilot に起動した開発サーバーの停止を依頼します。

## まとめと次のステップ

このレッスンでは、[カスタム指示][next-lesson]を使って、コード生成がドキュメント化されたプラクティスに従う方法を確認します。

## リソース

- [GitHub Copilot CLI の Autopilot][autopilot]
- [Copilot CLI コマンドリファレンス][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
