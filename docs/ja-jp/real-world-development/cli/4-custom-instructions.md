---
title: "レッスン 4 - カスタム指示で Copilot をガイドする"
description: "リポジトリの指示を確認し、ドキュメント標準を追加して、フィルターのコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使う場合、タスクを特定の方法で行う必要があるときは、そのガイダンスを Copilot に利用できる形で渡す必要があります。[指示ファイル][instruction-files]には、どのコードが必要かだけでなく、どのように構造化するかも記述します。フィルターを構築したところで、Copilot が使用した指示を確認し、ドキュメント標準を追加してコードに適用します。

このレッスンでは、次のことを行います。

- リポジトリの指示とパススコープ指示ファイルがエージェントに届く仕組みを確認します。
- 指示ファイルを更新し、コーディング標準に従わせます。
- 指示ファイルがコードに与える影響を確認します。

## シナリオ

優れた開発チームには、開発プラクティスに関するガイドラインと要件があります。Tailspin Toys のガイドラインには、次の内容が含まれます。

- コメントはコードの反復ではなく、意図と重要な判断を説明する。
- `db/` と `src/lib/` にあるエクスポート関数は、TSDoc/JSDoc で目的、パラメーター、戻り値を文書化し、該当する場合は注入可能な `db` 引数を含める。
- 再利用可能な Astro コンポーネントは `Props` の契約を文書化し、関連コードを変更する場合はコメントも更新する。
- 既存のフォーマットと lint ガイダンスを維持する。

指示ファイルを使うことで、Copilot にチームのプラクティスに沿った作業に必要な情報を提供できます。

## 指示ファイル

カスタム指示は、コーディングスタイルと要件を Copilot に伝えるコンテキストと設定です。これにより、関連性の高い提案やコードスニペットを得やすくなります。リポジトリ全体や特定のファイル形式に適用する指示を作成できます。

指示ファイルには主に 2 種類があります。

- `.github/copilot-instructions.md`: リポジトリへのすべてのリクエストで Copilot に送られる、単一の指示ファイルです。プロジェクト全体に関係する情報を記述します。
- `.github/instructions/*.instructions.md`: 特定の言語、ファイル形式、タスク向けのガイドラインを提供します。

> [!NOTE]
> 指示形式とサポート状況は環境によって異なります。特定の形式に依存する前に、[カスタム指示のサポートリファレンス][custom-instructions-support]を確認してください。

## プロジェクトのカスタム指示ファイルを確認する

スタータープロジェクトには、指示ファイルのセットが含まれています。変更前に内容を確認しましょう。

1. Codespace に戻ります。
2. Codespace エディターで `.github/copilot-instructions.md` を開きます。
3. プロジェクトの概要とコーディングガイダンスを確認します。このリポジトリで Copilot に与えるすべての対話に適用されます。
4. `.github/instructions` フォルダーを開き、Astro、Drizzle データ層、テストなどの指示を確認します。
5. `.github/instructions/unit-tests.instructions.md` を開き、上部の `applyTo` フィールドを確認します。指示を適用するファイルを決める glob です。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの指示ファイルや既存プロジェクトファイルへのリンクを確認します。これにより、大きな指示セットを再利用可能な小さなファイルに分割できます。

## チームのガイドラインに合わせて指示を更新する

既存の指示は出発点ですが、まだ不足があります。コアの `copilot-instructions.md` を更新し、新しく生成する TypeScript に TSDoc コメントを追加させましょう。

1. `.github/copilot-instructions.md` の **Code formatting guidance** セクションを確認します。このセクションは約 35 行目付近です。
2. 最後の箇条書きとして、次の行を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動保存されます。

## 更新したガイドラインを使用する

Copilot CLI は会話開始時にリポジトリの指示を読み込みます。指示を保存したら、フィルター会話を終了して再開し、機能のコンテキストを失わずに新しいガイダンスを読み込ませます。

1. フィルター会話が開いている場合は `/exit` を入力して終了します。Copilot CLI は会話を自動保存します。
2. `game-filters-cli` ブランチのリポジトリルートから、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   プロンプトが表示されたらフィルター会話を選択し、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. 更新したガイダンスの適用を依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。新しく生成された TSDoc コメントがコードの内容を正確に説明していることを確認します。

## まとめと次のステップ

Copilot CLI が指示ファイルからコンテキストを読み取る仕組みを確認し、新しい標準をフィルター機能に適用しました。

次に、lint とテストを継続的に実行できるよう、[再利用可能な quality-checks スキルをカスタマイズして実行][next-lesson]します。

## リソース

- [Copilot CLI 用のカスタム指示を追加する][instruction-files]
- [カスタム指示のサポート][custom-instructions-support]
- [カスタム指示作成のベストプラクティス][instructions-best-practices]
- [Awesome Copilot — リソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
