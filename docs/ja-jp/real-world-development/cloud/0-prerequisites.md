---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Copilot cloud agent の演習を始める前に、必要な環境を準備します。Tailspin Toys リポジトリのコピーを作成し、instruction ファイルを編集して cloud agent の成果を確認できる [codespace][codespaces]を起動します。

## ラボ リポジトリをセットアップする

作成したコード用のリポジトリを用意するため、[テンプレート][template-repository]から独自のコピーを作成します。作成されたインスタンスにはラボに必要なファイルが含まれます。

1. 新しいブラウザー ウィンドウで、[Tailspin Toys テンプレート][tailspin-template]を開きます。
2. ラボ リポジトリ ページで **Use this template** ボタンを選択し、リポジトリのコピーを作成します。次に **Create a new repository** を選択します。

    ![Use this template button](../../../_images/ex0-use-template.png)

3. GitHub または Microsoft が主催するイベントの一部として受講している場合は、メンターの指示に従います。それ以外の場合は、GitHub Copilot にアクセスできる組織にリポジトリを作成します。

    ![リポジトリ テンプレート設定の入力](../../../_images/ex0-repository-settings.png)

4. 作成したリポジトリ パス（**organization-or-user-name/repository-name**）をメモします。

## Codespace を作成する

続いて、演習を完了するための codespace を作成します。

[GitHub Codespaces][codespaces] は、ブラウザーからコードの作成、実行、デバッグを行えるクラウドベースの開発環境です。複数のプログラミング言語、拡張機能、ツールをサポートする完全な IDE を提供します。

1. 作成したリポジトリへ移動します。
2. 緑色の **Code** ボタンを選択します。
3. **Codespaces** タブを選択し、**+** ボタンを選択して新しい Codespace を作成します。

Codespace の作成には数分かかる場合があります。手動で開発環境を構築するよりも高速です。作成中は、このワークショップで確認する GitHub Copilot の機能を確認しておくとよいでしょう。

> [!CAUTION]
> 今後の演習でも codespace を使用します。今はブラウザーのタブで開いたままにしてください。

> [!NOTE]
> このワークショップは codespace またはローカル [dev container][dev-containers]で実行できます。どちらも必要な前提条件を揃えています。ローカルで実行する場合は、クローンしたリポジトリを VS Codeで開き、求められたら **Reopen in Container** を選択してください。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## まとめ

ラボ リポジトリのコピーを作成し、Copilot cloud agent と作業する Codespace の作成プロセスを開始できました。

## 次のステップ

次は、cloud agent が従うカスタム instruction を追加します。[演習 1 - カスタム instruction][next-lesson]へ進んでください。

## リソース

- [GitHub Codespacesの概要][codespaces]
- [テンプレートからリポジトリを作成する][template-repository]
- [Codespaces の概要][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
