---
title: "レッスン 8 - 機能の PR を作成してマージする"
description: "フィルター機能、指示、スキル、QA プロファイル、テストをレビューし、Agent Merge を使って 2 件目の PR をマージします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルター機能の変更、指示の更新、スキルのカスタマイズ、QA レビュー、ブラウザー検証を完了しました。次に、変更全体を pull request (PR) としてまとめ、マージ前にレビューします。

## 機能の PR を作成する

1. Copilot CLI のフィルター会話に戻ります。
2. 次のプロンプトで変更をコミットし、PR を作成します。

   ```plaintext
   Commit the reviewed filtering, instructions, skill, QA profile, and test changes with an appropriate commit message. Create a pull request for the game-filters-cli branch and include the filtering issue in the PR description.
   ```

3. Copilot が PR の URL を報告したら開きます。
4. PR の **Files changed** タブで、すべての変更を確認します。
5. 必要な CI チェックがすべて成功したことを確認します。

## Agent Merge を使用する

1. Agent Merge が利用可能な場合は、PR ページの **Merge** または Agent Merge のオプションを選択します。
2. ブランチが最新であり、必須チェックが成功していることを確認します。
3. レビューコメントや失敗したチェックを解決してからマージを承認します。
4. マージ後に `main` を更新します。

   ```bash
   git checkout main
   git pull --ff-only
   ```

> [!CAUTION]
> Agent Merge は変更のマージ、再ベース、CI 修正を支援できますが、マージの承認はあなたの責任です。実際の差分と証拠を確認し、必要なチェックが成功してから承認してください。

## まとめと次のステップ

フィルター機能の変更全体をレビューし、PR を作成してマージできました。次に、コンテキスト、モデル、共有、任意のクラウド委任に役立つ[便利な CLI コマンド][next-lesson]を確認します。

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
