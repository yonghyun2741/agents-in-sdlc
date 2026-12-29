---
title: "演習 5 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

カスタムエージェントを使って高コントラストモードを実装させました。次に、セッションを監視し、必要に応じて追加の指示を与えます。

> [!NOTE]
> Cloud agent は非同期に動作しますが、進行状況を確認し、必要に応じて方向付けできます。

## エージェントセッションを確認する

1. GitHub のリポジトリに戻ります。
2. [Copilot agents ページ](https://github.com/copilot/agents)を開きます。
3. 高コントラストモードのタスクを選択します。
4. セットアップ、プロジェクト調査、変更作成、pull request の更新などの操作を確認します。

## セッションを方向付けする

1. 高コントラストモードのセッションを選択します。
2. セットアップが完了し、作業が始まるまで待ちます。
3. **Steer active session while Copilot is working** ダイアログに、ライトモードの追加を依頼します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot が依頼を認識し、作業に反映することを確認します。

## 作業をレビューする

セッションが完了したら、生成された pull request を開きます。

1. **Files changed** タブで変更を確認します。
2. トグル UI、ローカルストレージ、CSS、アクセシビリティ属性、モード切り替えコードを確認します。
3. 問題があれば PR コメントで `@copilot` をタグ付けし、修正を依頼します。

## まとめと次のステップ

エージェントのセッションを監視し、ライトモードの追加を依頼し、作業結果をレビューしました。

次に、[GitHub Copilot の作業を反復改善して PR を完成させます][next-lesson]。

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: 反復改善 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
