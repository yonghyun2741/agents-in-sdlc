---
title: "レッスン 5 - quality-checks スキルのカスタマイズと使用"
description: "既存の quality-checks スキルを確認し、レポート形式をカスタマイズして、フィルター機能の検証に使用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

コードを記述するだけが開発ではありません。コードが動作することを手動で確認し、指示ファイルで標準への準拠を確認してきました。テスト、lint、その他の継続的インテグレーション (CI) はどうすればよいでしょうか。

こうしたタスクには **エージェントスキル**が適しています。スキルは、テストや lint などの操作を適切に実行する方法を Copilot に伝えます。

このレッスンでは、次のことを行います。

- 既存の `quality-checks` スキルを確認します。
- 結果のレポート形式をカスタマイズします。
- スキルを再読み込みして実行します。

## シナリオ

Tailspin Toys は `quality-checks` スキルを使って、単体テスト、lint、型チェックを実行します。チームは結果を読みやすくするためレポート形式を改善したいと考えています。

## 指示、スクリプト、リソース

エージェントスキルは、再利用可能なタスク指示、実行可能なスクリプト、関連リソースをパッケージ化し、エージェントが必要時に読み込みます。基本的には、スキル名のフォルダーと、その中の `SKILL.md` です。Markdown には、スキルの名前と説明、概要、呼び出すタイミングを示すフロントマターが含まれます。

スキルはプロジェクトの `.github/skills` に置くとチームで共有できるリポジトリ資産になり、`~/.copilot/skills` に置くとユーザー専用になります。

## スキルを確認する

1. Codespace に戻り、エディターで `.github/skills/quality-checks/SKILL.md` を開きます。
2. 上部の `name` と `description` を確認します。
3. 指示を読み、テストと lint の手順を確認します。
4. スキルに **Results output formatting** セクションがまだないことを確認します。

## 変更前にスキルを実行する

1. Interactive モードのフィルター会話に戻ります。
2. 次のプロンプトを使用します。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後に表示されるレポートを確認します。

## レポートをカスタマイズする

実行した内容、成功または失敗、ツールが実際に報告した内容を示すレポートが必要です。

1. `.github/skills/quality-checks/SKILL.md` に戻ります。
2. ファイルの末尾に次のセクションを追加します。

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

ファイルは自動保存されます。

## 更新したスキルを実行する

1. 次を入力します。

   ```plaintext
   /skills reload
   ```

2. 変更前と同じプロンプトを使用します。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後のレポートを確認し、最初のレポートと比較します。

## まとめと次のステップ

既存のエージェントスキルをカスタマイズして使用しました。

- 単体テスト、lint、型チェックのための `quality-checks` スキルを確認した。
- 結果のレポート形式をカスタマイズした。
- スキルを再読み込みして実行した。

この変更はフィルター機能の機能 PR に含まれます。次に、Playwright MCP サーバー経由で[サイトを直接操作][next-lesson]します。

## スキルのその他の例

- [Agent Skills specification][skill-spec]
- [Contribution workflow: `make-repo-contribution`][contribution-example]
- [Requirements documents: `prd`][prd-example]
- [Diagrams and a bundled export script: `drawio`][drawio-example]
- [Browser testing: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
