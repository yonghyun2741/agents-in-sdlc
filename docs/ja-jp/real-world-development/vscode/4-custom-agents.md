---
title: "演習 4 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

[カスタムエージェント][custom-agents]は、特定のタスクや領域に特化した AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown ファイルを配置すると、対象作業に必要な指示、ベストプラクティス、コーディングパターン、専門知識を Copilot に提供できます。

カスタムエージェントは、プロジェクトの `.github/agents` またはグローバルな `~/.copilot/agents` にある Markdown ファイルで定義します。少なくとも `name` と `description` を持つ YAML フロントマターと、エージェントの動作を定義する Markdown プロンプトで構成します。

カスタムエージェントとエージェントスキルには重複があります。カスタムエージェントは作業を実行する worker、スキルはツールと考えると分かれます。

> [!NOTE]
> カスタムエージェントの正しい作成方法は一つではありません。環境とシナリオに合わせてテストし、反復改善してください。

## シナリオ

Tailspin Toys は、視覚的な能力や設定に関係なく、すべてのユーザーが利用できるプラットフォームを目指しています。現在のダークテーマはコントラスト不足で読みにくいというフィードバックがあります。デザインチームは、オン・オフを切り替えられるハイコントラストモードの実装を依頼しました。

アクセシビリティは重要な要件なので、カスタムエージェントを使って機能を実装します。

## アクセシビリティカスタムエージェントを確認する

アクセシビリティ用カスタムエージェントがプロジェクトに用意されています。

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` を含む YAML フロントマターを確認します。
3. アクセシブルな Web サイトを生成する際の責務、ベストプラクティス、HTML/CSS/JavaScript の例、よくある落とし穴を確認します。

> [!CAUTION]
> カスタムエージェントのフロントマターには `name` と `description` が必要です。

## Issue を作成してエージェントに割り当てる

1. リポジトリの **Issues** タブを選択します。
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

Copilot はバックグラウンドでタスクを開始します。

## まとめと次のステップ

カスタムエージェントは、チームの専門知識と標準を再利用可能なエージェントとして定義できます。アクセシビリティエージェントにハイコントラストモードの実装を任せました。

次に、[エージェントセッションを監視し、方向付け][next-lesson]します。

## リソース

- [カスタムエージェントについて][custom-agents]
- [組織でカスタムエージェントを準備する][org-custom-agents]
- [エンタープライズでカスタムエージェントを準備する][enterprise-custom-agents]

| [← 前のレッスン: Playwright MCP][previous-lesson] | [次のレッスン: エージェントの管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
