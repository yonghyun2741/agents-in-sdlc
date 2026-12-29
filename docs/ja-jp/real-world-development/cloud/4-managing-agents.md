---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の演習では、Copilot cloud agent にユーザー体験の改善と機能追加という 3 件のタスクを任せました。Cloud agent は非同期かつ自律的に動作しますが、タスクを監視できることも重要です。

[GitHub の agents ページ][agents-page]などのツールを使うと、open な pull request を持つすべてのエージェントタスクを確認できます。実行内容を確認し、進行中のセッションを方向付けできます。

このレッスンでは、次のことを行います。

- agents ページで cloud agent のタスクを監視します。
- 実行中のセッションに追加機能を依頼します。

## シナリオ

ハイコントラストモードのタスクを割り当てた後、チームはライトモードも追加したいと考えました。スタイル更新と切り替え機能を実装しているため、ライトモードを同時に追加するのが合理的です。実行中のセッションに追加を依頼します。

## cloud agent のタスクを確認する

1. [Copilot agents ページ](https://github.com/copilot/agents)を開きます。
2. メインペインと左ペインのタスク一覧を確認します。割り当てたタスクとして、ドキュメント更新、ゲーム API の生成、高コントラストモードの追加などが表示されます。
3. 実行中のタスクを 1 件選択し、Copilot が実行した操作を確認します。リポジトリのチェックアウト、作業環境の作成、MCP サーバーのセットアップ、タスク完了などが含まれる場合があります。

> [!NOTE]
> 表示される手順は、Copilot の進行状況と採用した方法によって異なります。

4. 右側の pull request ペインで、PR と変更ファイルを確認できます。

## cloud agent を方向付けする

ハイコントラストモードの作業中に、ライトモードも追加するよう依頼します。

1. ハイコントラストモードを追加するセッションを選択します。

   ![Mission control のアクセシビリティセッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業が始まるまで数分間セッションを確認します。
3. **Steer active session while Copilot is working** ダイアログに、次のプロンプトを入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Steer active session ダイアログを表示した agents ページのタスク](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot が依頼を認識し、作業フローに反映することを確認します。

## Copilot に作業を続けさせる

Copilot は更新されたタスクの作業を続けます。依頼は、メッセージ送信時に進行中のステップが完了した後に作業フローへ組み込まれます。

## まとめと次のステップ

agents ページを使って、Copilot cloud agent のタスクを監視し、方向付けしました。次に、[Copilot が作成した pull request を反復改善][next-lesson]します。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
