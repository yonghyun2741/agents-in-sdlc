---
title: "演習 3 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

[カスタムエージェント][custom-agents-concept]は、開発ワークフローの特定のタスクや領域に特化した AI アシスタントを作成できる GitHub Copilot の機能です。リポジトリの `.github/agents` フォルダーに Markdown ファイルを配置すると、対象作業に必要な指示、ベストプラクティス、コーディングパターン、専門知識を Copilot に提供できます。

カスタムエージェントは、プロジェクトの `.github/agents` またはグローバルな `~/.copilot/agents` にある Markdown ファイルで定義します。少なくとも `name` と `description` を持つ YAML フロントマターと、エージェントの動作を定義する Markdown プロンプトで構成します。

カスタムエージェントとエージェントスキルには重複があります。[エージェントスキル][agent-skills-concept]はツール、カスタムエージェントは作業を実行する worker と考えると分かれます。

> [!NOTE]
> カスタムエージェントを作成する正解は一つではありません。環境とシナリオに合わせて、テストと反復改善を行ってください。

この演習では、次のことを確認します。

- カスタムエージェントの定義方法
- タスクをカスタムエージェントに割り当てる方法

## シナリオ

Tailspin Toys は、視覚的な能力や設定に関係なく、すべてのユーザーが利用できるプラットフォームを目指しています。現在のダークテーマはテキストと背景のコントラスト不足で読みにくいというフィードバックがあります。デザインチームは、オン・オフを切り替えられるハイコントラストモードの実装を依頼しました。

アクセシビリティは重要な要件なので、カスタムエージェントを使って機能を実装します。

## アクセシビリティカスタムエージェントを確認する

アクセシビリティ用のカスタムエージェントがプロジェクトに用意されています。

1. Codespace に戻り、`.github/agents/accessibility.md` を開きます。
2. `name` と `description` を含む YAML フロントマターを確認します。
3. コア責務、アクセシビリティのベストプラクティス、HTML/CSS/JavaScript の例、よくある落とし穴を確認します。

> [!CAUTION]
> カスタムエージェントのフロントマターには `name` と `description` が必要です。

## Issue を作成して割り当てる

1. リポジトリに移動し、**Issues** タブを選択します。
2. **New issue**、続けて **Blank issue** を選択します。
3. タイトルを `Add high contrast mode to website` にします。
4. 説明を次の内容にします。

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

5. Issue を作成します。
6. 右側の **Assign to Copilot** を選択します。
7. カスタムエージェント一覧から **Accessibility agent** を選択します。
8. **Assign** を選択します。

## まとめと次のステップ

カスタムエージェントは、チームの専門知識と標準を再利用可能なエージェントとして定義できます。この演習では、アクセシビリティエージェントに高コントラストモードの実装を任せました。

次に、[mission control からエージェントセッションを監視し、方向付け][next-lesson]します。

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
