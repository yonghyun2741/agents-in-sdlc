---
title: "レッスン 7 - QA エージェントの作成と使用"
description: "要件とカバレッジをレビューし、検証証拠を収集する QA カスタムエージェントを作成して選択します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルター機能を構築し、指示とスキルを更新し、ブラウザーで検証しました。次に、専門的な品質保証 (QA) プロファイルを作成し、要件、テストカバレッジ、検証証拠をまとめてレビューさせます。

このレッスンでは、次のことを行います。

- `.github/agents` に QA カスタムエージェントを作成します。
- Copilot にエージェントを選択させ、最終的な変更をレビューさせます。
- エージェントの報告をソースコードとブラウザー結果と照合します。

## シナリオ

Tailspin Toys は、フィルター機能の変更をマージする前に要件、テストカバレッジ、品質結果を確認したいと考えています。QA エージェントはテストレポートとスキルを使い、問題、ギャップ、証拠不足を明確にします。

## QA エージェントを作成する

1. Codespace に戻り、エディターで `.github/agents/` フォルダーを開きます。
2. 新しい Markdown ファイルを作成します。たとえば `qa.md` です。
3. エージェント名と説明を含むフロントマターを追加します。
4. エージェントに、要件と実装、テストカバレッジ、ブラウザー証拠をレビューさせる指示を記述します。

   ```markdown
   ---
   name: qa
   description: Review requirements, tests, and verification evidence for a feature.
   ---

   Review the implementation against the issue requirements and workshop decisions.
   Do not mark a check as passed unless it ran successfully and its evidence is available.
   Report missing tests, skipped checks, failures, blockers, and the next action.
   ```

5. ファイルを保存します。

## QA レビューを実行する

1. Copilot CLI のフィルター会話に戻ります。
2. QA エージェントを選択するか、次の内容をプロンプトに入力します。

   ```plaintext
   Use the QA agent to review this feature before we create the pull request.
   Check the issue requirements, implementation, tests, quality-checks output, and Playwright evidence.
   Report gaps and provide a pass/fail verdict for each requirement.
   ```

3. エージェントが依頼する追加情報やテストの実行を許可します。
4. 報告を実際のコード、テスト、ブラウザーの観察と照合します。
5. 不備がある場合は修正を依頼し、証拠を更新します。

> [!CAUTION]
> エージェントの要約だけをマージ根拠にしないでください。実際の変更、テスト結果、ブラウザー検証を確認してください。スキップされたチェックや失敗を成功として扱わないでください。

## まとめと次のステップ

QA カスタムエージェントを作成し、要件、カバレッジ、検証証拠のレビューに使用しました。次に、フィルター機能の変更全体をレビューし、[機能の pull request を作成してマージ][next-lesson]します。

## リソース

- [Copilot CLI のカスタムエージェントについて][custom-agents]
- [カスタムエージェントの作成][create-custom-agents]
- [エージェントスキルの使用][agent-skills]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/coding-agent/about-custom-agents
[create-custom-agents]: https://docs.github.com/copilot/how-tos/use-copilot-agents/coding-agent/create-custom-agents
[agent-skills]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
