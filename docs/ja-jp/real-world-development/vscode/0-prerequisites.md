---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Code の演習を始める前に、必要な準備を整えます。Tailspin Toys リポジトリの自分用コピーを作成し、[Codespace][codespaces] を起動し、GitHub Copilot Chat がエディターで動作することを確認します。

## ラボ用リポジトリを設定する

[テンプレートリポジトリ][template-repository]から、自分用のリポジトリコピーを作成します。

1. 新しいブラウザーウィンドウで [Tailspin Toys テンプレート][tailspin-template] を開きます。
2. **Use this template** を選択し、続けて **Create a new repository** を選択します。
3. イベント主催者の指示に従う場合はメンターの案内に従います。それ以外の場合は、GitHub Copilot にアクセスできる organization にリポジトリを作成します。
4. 後で参照するリポジトリパス（**organization-or-user-name/repository-name**）を控えておきます。

    ![Use this template ボタン](../../../_images/ex0-use-template.png)
    ![リポジトリテンプレート設定の入力画面](../../../_images/ex0-repository-settings.png)

> [!NOTE]
> テンプレートからリポジトリを作成すると、GitHub Issue のバックログが自動的に作成されます。ワークショップ全体を通してこのバックログを使用します。

## Codespace を作成する

1. 新しく作成したリポジトリに移動します。
2. 緑色の **Code** ボタンを選択します。
3. **Codespaces** タブを選択し、**+** ボタンを選択して Codespace を作成します。
4. Codespace の作成には数分かかります。

    ![Code ボタンを選択する](../../../_images/ex0-code-button.png)
    ![新しい Codespace を作成する](../../../_images/ex0-create-codespace.png)

> [!CAUTION]
> 後続の演習で Codespace に戻ります。いまはブラウザーのタブで開いたままにしてください。

> [!NOTE]
> このワークショップは、Codespace またはローカルの [dev container][dev-containers] 内で実行できます。ローカルで実行する場合は、リポジトリを VS Code で開き、求められたら **Reopen in Container** を選択します。

## GitHub Copilot Chat を確認する

GitHub Copilot Chat エクステンションがインストールされていることを確認します。Codespace の場合は通常、すでに有効になっています。

> [!TIP]
> エクステンションがない場合は、[Visual Studio Code Marketplace][copilot-chat-extension]からインストールできます。Extensions ビューで **GitHub Copilot Chat** を検索し、**Install** を選択します。

1. Codespace に戻ります。
2. エディターの右側に Copilot Chat が表示されていない場合は、上部の **Copilot Chat** アイコンを選択します。
3. `Hello world` のようなメッセージを入力し、<kbd>Enter</kbd> を押します。
4. 認証が必要な場合は、GitHub アカウントでサインインします。
5. Copilot Chat ウィンドウが表示されることを確認します。

## まとめ

Tailspin Toys リポジトリのコピーを作成し、Codespace を準備し、GitHub Copilot Chat を確認できました。

## 次のステップ

[演習 1 - カスタム指示][next-lesson]で、プロジェクトの慣例を Copilot に伝えます。

## リソース

- [GitHub Codespaces の概要][codespaces]
- [テンプレートからリポジトリを作成する][template-repository]
- [Codespaces クイックスタート][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
