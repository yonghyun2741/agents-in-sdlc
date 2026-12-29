---
title: "演習 1 - カスタム指示"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson]

生成 AI を使う場合、タスクを特定の方法で行う必要があるときは、そのガイダンスを Copilot に利用できる形で渡す必要があります。[カスタム指示][custom-instructions]は、Copilot がコードを生成する方法とプロジェクトの慣例を理解するためのコンテキストを提供します。

この演習では、次のことを行います。

- リポジトリ全体の指示とパススコープの指示ファイルを確認します。
- リポジトリのドキュメント標準を更新します。
- cloud agent に指示を利用させます。

## シナリオ

Tailspin Toys の開発プラクティスには、次のガイドラインがあります。

- コメントはコードの反復ではなく、意図と重要な判断を説明する。
- `db/` と `src/lib/` にあるエクスポート関数は、目的、パラメーター、戻り値を TSDoc/JSDoc で文書化する。
- 再利用可能な Astro コンポーネントは `Props` の契約を文書化する。
- 既存のフォーマットと lint ガイダンスを維持する。

指示ファイルを使うことで、Copilot にこれらの標準を適用させます。

## 指示ファイルを確認する

1. Codespace を開きます。
2. `.github/copilot-instructions.md` を開き、プロジェクト概要とコーディングガイダンスを確認します。
3. `.github/instructions` フォルダーを開き、Astro、Drizzle、テスト向けの指示ファイルを確認します。
4. `.github/instructions/unit-tests.instructions.md` の `applyTo` フィールドを確認します。指示を適用するファイルを決定します。
5. `.github/instructions/drizzle.instructions.md` を確認し、ほかの指示ファイルやプロジェクトファイルへの参照を確認します。

> [!NOTE]
> 他の指示形式やサポート状況は環境によって異なります。特定の形式に依存する前に、[カスタム指示のサポートリファレンス][custom-instructions-support]を確認してください。

## 指示を更新する

1. `.github/copilot-instructions.md` を開きます。
2. **Code formatting guidance** セクションを確認します。
3. 新しい TypeScript に TSDoc コメントを追加する指示を追加します。

   ```markdown
   - All new TypeScript should contain TSDoc comments for documentation purposes.
   ```

ファイルを保存します。

## cloud agent に指示を読み込ませる

カスタム指示は、cloud agent が開始するセッションに適用されます。次の演習では、Issue を Copilot cloud agent に割り当てます。作業結果から、この指示が適用されたかを確認します。

## まとめと次のステップ

リポジトリの指示とパススコープ指示ファイルを確認し、ドキュメント標準を追加しました。次に、[Copilot cloud agent に Issue を割り当てます][next-lesson]。

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[custom-instructions]: https://docs.github.com/copilot/concepts/prompting/response-customization
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
