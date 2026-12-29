---
title: "レッスン 12 - GitHub Pages を使ってサイトをデプロイする"
description: "GitHub Copilot app を使用して Pages ワークフローを設定し、pull request をレビューし、公開された Space Quiz を確認します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

GitHub Pages を使って Space Quiz を公開し、誰でも利用できる場所に公開します。Copilot はワークフローの準備とデプロイ手順の案内を行いますが、変更のレビューとサイトの公開確認はあなたの責任です。

このレッスンでは、次のことを行います。

- GitHub Pages のデプロイを設定するよう Copilot に依頼します。
- マージ前にワークフローと pull request をレビューします。
- デプロイを確認し、公開されたサイトを検証します。

## シナリオ

Space Quiz はすでに GitHub リポジトリにありますが、簡単に利用できる方法が必要です。単一ファイルのサイトを GitHub Pages に公開すると、サーバーやランタイム依存関係を追加せずに公開 URL で利用できます。

## Copilot にデプロイの準備を依頼する

> [!WARNING]
> pull request の作成により、コードがコミットされてプッシュされる場合があります。送信前に承認設定と対象リポジトリを確認してください。**Approve all** を使用すると、個別の確認プロンプトは表示されない可能性があります。

`space-quiz` の Copilot app セッションで、次のプロンプトを送信します。

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## ワークフローと pull request をレビューする

1. README はリポジトリにまだ存在しない場合だけ追加されることを確認します。
2. ワークフローのビルド、デプロイ手順、トリガー、権限など、pull request の変更をレビューします。
3. ワークフローがマージされていない pull request ではなく、デフォルトブランチからデプロイすることを確認します。
4. 修正を依頼し、更新された差分をレビューします。マージを承認する前に、必要な pull request チェックがすべて成功するまで待ちます。

## マージとデプロイを承認する

> [!WARNING]
> 次のプロンプトは、レビュー済みの pull request のマージ、リポジトリの Pages 設定変更、サイトの公開をエージェントに承認するものです。レビューを完了し、リポジトリと pull request を確認してから送信してください。承認設定によっては、別の確認プロンプトなしで操作が実行される場合があります。

`<PR_NUMBER>` をレビューした pull request の番号に置き換えて、次の個別のプロンプトを送信します。

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![3段階の図：マージされた space-quiz の pull request、Build website、Upload artifact、Deploy to Pages の各ステップを含む成功した GitHub Actions の Deploy website 実行、公開された yourname.github.io/space-quiz/ の Space Quiz を示しています。](../../../_images/first-steps-app-pages-deploy.svg)

## デプロイを検証する

1. GitHub Actions のデプロイ実行が成功するまで確認します。
2. 報告された URL を開き、Space Quiz が読み込まれることを確認します。

エージェントが Pages の有効化や pull request のマージを行えない場合は、提示された手順に従ってください。デプロイが完了し、公開されたサイトが表示されるまで、タスクは完了したとみなさないでください。

## まとめと次のステップ

Space Quiz は公開サイトとして利用でき、エージェントの報告だけでなく、実際のデプロイを確認しました。[レッスン 13「レビューと次のステップ」][next-lesson]に進んでください。

[next-lesson]: ../13-review/
