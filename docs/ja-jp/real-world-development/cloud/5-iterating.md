---
title: "演習 5: GitHub Copilot の作業を反復改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、GitHub Copilot にドキュメントの追加、関連ゲーム機能、ハイコントラストモードとライトモードの切り替えなど、ユーザー体験の改善と機能追加を任せてきました。次にコード変更を確認し、必要に応じてフィードバックを返します。

生成 AI を使っても、ソフトウェア設計と DevOps の基本は変わりません。生成されたコードはレビューし、通常の DevOps プロセスで確認する必要があります。

## セキュリティと GitHub Copilot cloud agent

Copilot cloud agent は監督なしで非同期に作業するため、セキュリティ制約が設けられています。

- Copilot はリポジトリへの読み取り権限を持ち、コードを記述するブランチへの書き込み権限だけを持ちます。
- cloud agent は GitHub Actions 内で一時的な環境を作成します。
- GitHub Actions のワークフローは、人間の承認が必要です。
- 外部リソースへのアクセスは、MCP サーバーを含めてデフォルトで制限されています。

## 生成されたドキュメントを確認する

GitHub Copilot cloud agent が生成したドキュメント追加の PR を確認します。

1. GitHub のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add missing documentation** に類似したタイトルの PR を開きます。

> [!NOTE]
> Copilot がファイアウォールでブロックされたという警告が表示される場合があります。これは想定された動作です。外部リソースへのアクセスはデフォルトで制限されています。必要に応じて、[cloud agent のファイアウォール設定][agent-firewall]を変更できます。

4. **Files changed** タブを選択し、変更を確認します。
5. 新しく追加された TSDoc コメント、TypeScript の慣例、コメントヘッダーを確認します。これらは演習開始時に確認したカスタム指示から適用されています。
6. 問題がなければ、**Conversation** タブに戻り、承認待ちのワークフローを確認します。
7. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

## Copilot に変更を依頼する

Pull request では、チームメンバーと同じように Copilot をコメントでタグ付けできます。Copilot はコメントを受け取り、新しいセッションを開始します。

依頼例：

- 各コードファイルの先頭に目的を説明するコメントヘッダーを追加する。
- TypeScript と Astro ファイルに TSDoc コメントを追加する。
- Astro app の構造を説明する README を作成する。

1. 生成されたドキュメントに対する変更を依頼し、`@copilot` をタグ付けします。
2. **View Session** を選択して Copilot の作業を確認します。
3. 完了後に新しいコミットが PR に追加されるので、**Files changed** タブで確認します。
4. 問題がなくなるまで反復し、PR をドラフトから Ready に変更して `main` にマージします。

   ![PR を Ready に変更する](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能を確認する

関連ゲームの Issue に対して Copilot が生成した PR を確認します。

1. リポジトリの **Pull Requests** タブを開きます。
2. **Show related games on the game details page** に類似したタイトルの PR を選択します。
3. **Files changed** タブで生成されたコードをレビューします。
4. 問題がなければ承認待ちワークフローを実行します。
5. 任意で、Codespace で Copilot のブランチをチェックアウトし、関連ゲーム機能を手動テストします。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot の作業に対して、表示件数の調整やドキュメントコメントの追加など、追加のフィードバックを依頼できます。

## アクセシビリティ機能を確認する

アクセシビリティカスタムエージェントで実装された機能を確認します。ハイコントラストモードと、mission control で依頼したライトモードが含まれているはずです。

1. リポジトリの **Pull Requests** タブを開きます。
2. **Add high contrast mode to website** に類似したタイトルの PR を選択します。
3. **Files changed** タブで実装を確認し、次の点を特に確認します。
   - モード切り替えのトグル UI
   - ユーザー設定を保存するローカルストレージ
   - ハイコントラストモードとライトモードの CSS またはスタイル
   - ARIA ラベルやキーボードナビゲーションなどのアクセシビリティ属性
   - モード切り替えを管理する JavaScript/TypeScript

4. 問題がなければ承認待ちワークフローを実行します。
5. 任意でブランチを Codespace にチェックアウトし、ブラウザーでハイコントラストモードとライトモードをテストします。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

アクセシビリティ上の懸念があれば、`@copilot` をタグ付けして改善を依頼できます。

## 省略可能な演習

cloud agent に実際のバックログ項目を任せ、ほかの作業を進める習慣を作ります。

- ゲーム詳細ページに支援者向けフォームを作成する。
- ゲーム一覧ページにページネーションを実装する。
- データアクセスヘルパーに入力検証とエラー処理を追加する。

## まとめ

Cloud agent コースを完了しました。次のことを行いました。

- リポジトリに含まれるカスタム指示を確認した。
- Issue を Copilot cloud agent に割り当てた。
- アクセシビリティ用カスタムエージェントを作成して使用した。
- agents ページでセッションを監視し、方向付けした。
- cloud agent の PR をレビューし、反復改善した。

## 振り返りと次のステップ

ほかのコースでも関連するシナリオを確認できます。

- 🖥️ **[VS Code コース](../../vscode/)**: IDE から Copilot Chat のエージェントモードと MCP を確認します。
- 💻 **[CLI コース](../../cli/)**: Plan モード、Autopilot モード、エージェントスキル、QA エージェント、Playwright MCP、Agent Merge を使って変更を提供します。

自分のリポジトリでは、リファクタリング、テストカバレッジ、別ドメインのカスタムエージェント、スタック別の `copilot-setup-steps.yml` を試せます。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agentsについて][copilot-agents]
- [Issue を Copilot に割り当てる][assign-issue]
- [cloud agent セットアップワークフローのベストプラクティス][cloud-agent-best-practices]
- [cloud agent ファイアウォールの設定][agent-firewall]

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
