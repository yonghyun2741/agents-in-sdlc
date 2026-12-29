---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Copilot cloud agent の演習を始める前に、必要な準備を整えます。Tailspin Toys リポジトリの自分用コピーを作成し、指示ファイルの編集と cloud agent の作業レビューに使用する [Codespace][codespaces] を起動します。

## ラボ用リポジトリを設定する

[テンプレートリポジトリ][template-repository]から、作成するコード用リポジトリのコピーを作成します。新しいリポジトリにはラボに必要なファイルがすべて含まれます。

1. 新しいブラウザーウィンドウで [Tailspin Toys テンプレート][tailspin-template] を開きます。
2. ラボリポジトリページの **Use this template** ボタンを選択し、**Create a new repository** を選択して自分用のコピーを作成します。
3. GitHub または Microsoft が主催するイベントの一環として受講している場合は、メンターの指示に従ってください。それ以外の場合は、GitHub Copilot にアクセスできる organization に新しいリポジトリを作成します。
4. 後で参照するリポジトリパス（**organization-or-user-name/repository-name**）を控えておいてください。

    ![Use this template ボタン](../../../_images/ex0-use-template.png)

    ![リポジトリテンプレート設定の入力画面](../../../_images/ex0-repository-settings.png)

## Codespace を作成する

Codespace を使ってラボの演習を進めます。

[GitHub Codespaces][codespaces] はブラウザーからコードの作成、実行、デバッグを行えるクラウドベースの開発環境です。複数のプログラミング言語、拡張機能、ツールを利用できます。

1. 新しく作成したリポジトリに移動します。
2. 緑色の **Code** ボタンを選択します。
3. **Codespaces** タブを選択し、**+** ボタンを選択して新しい Codespace を作成します。

    ![Code ボタンを選択する](../../../_images/ex0-code-button.png)
    ![新しい Codespace を作成する](../../../_images/ex0-create-codespace.png)

Codespace の作成には数分かかりますが、すべてのサービスを手動でインストールするよりも速く完了します。

> [!CAUTION]
> 後続の演習で Codespace に戻ります。いまはブラウザーのタブで開いたままにしてください。

> [!NOTE]
> このワークショップは、Codespace またはローカルの [dev container][dev-containers] 内で実行できます。どちらも必要な前提条件を備え、スムーズな利用を支援します。ローカルで実行する場合は、クローンしたリポジトリを VS Code で開き、求められたら **Reopen in Container** を選択します。

## まとめ

Tailspin Toys リポジトリのコピーを作成し、Copilot cloud agent と連携する Codespace を準備できました。

## 次のステップ

cloud agent が従うカスタム指示を追加します。[演習 1 - カスタム指示][next-lesson]に進んでください。

## リソース

- [GitHub Codespaces の概要][codespaces]
- [テンプレートからリポジトリを作成する][template-repository]
- [Codespaces クイックスタート][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
