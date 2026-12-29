---
title: "演習 1 - カスタム指示（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: エージェントモード →][next-lesson]

生成 AI を使う場合、タスクを特定の方法で行う必要があるときは、Copilot に参照できるコンテキストを渡す必要があります。[指示ファイル][instruction-files]は、コード生成のガイダンスです。

この演習では、次のことを行います。

- リポジトリのカスタム指示とパススコープ指示ファイルを確認します。
- リポジトリ全体のドキュメント標準を追加します。
- 同じプロンプトを再実行し、生成コードへの影響を確認します。

## シナリオ

Tailspin Toys には、次の開発ガイドラインがあります。

- データ層には単体テストが必要です。
- UI はダークモードでモダンな見た目にします。
- コードには TSDoc コメントを含めます。
- 各ファイルの先頭に目的を説明するコメントブロックを追加します。

指示ファイルを使うことで、Copilot にこれらの標準を適用させます。

## 指示ファイルの種類

- `.github/copilot-instructions.md`: リポジトリへのすべてのリクエストで使用されるプロジェクトレベルの指示です。
- `.github/instructions/*.instructions.md`: 特定の言語、ファイル形式、タスク向けの指示です。

> [!NOTE]
> VS Code の Copilot Chat はコード生成時に指示ファイルを使用します。ほかの標準として、AGENTS.md や CLAUDE.md をサポートする場合があります。

## プロジェクトの指示を確認する

1. `.github/copilot-instructions.md` を開き、プロジェクト概要、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** を確認します。
2. `.github/instructions` フォルダーを開き、Astro、Drizzle データ層、テスト向けの指示を確認します。
3. `.github/instructions/unit-tests.instructions.md` を開き、上部の `applyTo` フィールドを確認します。
4. `.github/instructions/drizzle.instructions.md` を開き、ほかの指示ファイルへの参照を確認します。

> [!NOTE]
> 現在の指示には、TSDoc コメントやファイルヘッダーの要件がまだ含まれていない場合があります。次の手順で追加します。

## 変更用ブランチを作成する

1. Codespace のターミナルを開きます。
2. 次のコマンドでブランチを作成します。

   ```bash
   git checkout -b custom-instructions
   ```

## 指示を更新する前に Copilot を使用する

1. Copilot Chat を開き、**New Chat** を選択します。
2. エージェントピッカーから **Agent** を選択します。
3. `src/lib/publishers.ts` を開き、次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. Copilot が生成したコードを確認します。データ層の慣例は適用されますが、TSDoc コメントやファイルヘッダーがないことがあります。

## 新しいリポジトリ標準を追加する

1. `.github/copilot-instructions.md` を開きます。
2. **Code formatting requirements** セクションを確認します。
3. 次の指示を Markdown の箇条書きとして追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. ファイルを保存します。

## プロンプトを再実行する

1. Copilot Chat の **New Chat** を選択し、新しい会話を開始します。
2. `src/lib/publishers.ts` を開き、更新前と同じプロンプトを送信します。
3. 生成されたファイル先頭とエクスポート関数に、コメントブロックと TSDoc コメントが追加されたことを確認します。

## 変更をコミットして push する

1. ターミナルで `git status` を実行します。
2. 指示ファイルと生成されたヘルパーをステージします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   git push -u origin custom-instructions
   ```

## まとめと次のステップ

Copilot が指示ファイルからコンテキストを読み取る仕組みを確認し、新しい標準を実際のコード生成に適用しました。

次に、[エージェントモードでフィルター機能を実装][next-lesson]します。

## リソース

- [GitHub Copilot のカスタム指示][instruction-files]
- [カスタム指示のベストプラクティス][instructions-best-practices]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-tasks
