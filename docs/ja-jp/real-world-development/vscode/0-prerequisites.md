---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Code の演習を始める前に、必要な環境を準備します。Tailspin Toys リポジトリのコピーを作成し、作業に使用する [codespace][codespaces]を起動し、エディターで GitHub Copilot Chat を利用できることを確認します。

## ラボ リポジトリをセットアップする

作成したコード用のリポジトリを用意するため、[テンプレート][template-repository]から独自のコピーを作成します。作成されたインスタンスにはラボに必要なファイルが含まれます。

1. 新しいブラウザー ウィンドウで、[Tailspin Toys テンプレート][tailspin-template]を開きます。
2. ラボ リポジトリ ページで **Use this template** ボタンを選択し、リポジトリのコピーを作成します。次に **Create a new repository** を選択します。

    ![Use this template button](../../../_images/ex0-use-template.png)

3. GitHub または Microsoft が主催するイベントの一部として受講している場合は、メンターの指示に従います。それ以外の場合は、GitHub Copilot にアクセスできる組織にリポジトリを作成します。

    ![リポジトリ テンプレート設定の入力](../../../_images/ex0-repository-settings.png)

4. 作成したリポジトリ パス（**organization-or-user-name/repository-name**）をメモします。

> [!NOTE]
> **バックログは準備済みです**
>
> テンプレートからリポジトリを作成すると、GitHub Issue のバックログが自動的に作成されます。このワークショップでは、その Issue を基に作業します。

## Codespace を作成する

続いて、演習を完了するための codespace を作成します。

[GitHub Codespaces][codespaces] は、ブラウザーからコードの作成、実行、デバッグを行えるクラウドベースの開発環境です。

1. 作成したリポジトリへ移動します。
2. 緑色の **Code** ボタンを選択します。
3. **Codespaces** タブを選択し、**+** ボタンを選択して新しい Codespace を作成します。

作成には数分かかる場合があります。手動で開発環境を構築するよりも高速です。

> [!CAUTION]
> 今後の演習でも codespace を使用します。今はブラウザーのタブで開いたままにしてください。

> [!NOTE]
> このワークショップは codespace またはローカル [dev container][dev-containers]で実行できます。どちらも必要な前提条件を揃えています。ローカルで実行する場合は、クローンしたリポジトリを VS Codeで開き、求められたら **Reopen in Container** を選択してください。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## GitHub Copilot Chat と agent mode を使用する

VS Codeで GitHub Copilot Chat の agent mode を利用するには、Copilot Chat 拡張機能が必要です。GitHub Codespaceでは、通常はすでにインストールされています。

> [!TIP]
> Copilot Chat 拡張機能がインストールされていない場合は、[Visual Studio Marketplaceからインストール][copilot-chat-extension]できます。VS Code の拡張機能ビューを開き、**GitHub Copilot Chat** を検索して **Install** を選択します。

拡張機能をインストールしたら、GitHub アカウントで認証します。

1. Codespace に戻ります。
2. エディターの右側に Copilot Chat が表示されていない場合は、Codespace上部の Copilot Chat アイコンを選択します。
3. Copilot Chat ウィンドウに「Hello world」などのメッセージを入力し、Enter を押します。
4. 認証していない場合は、GitHub アカウントへのサインインを求められます。指示に従って認証します。

    ![Copilot Chat認証画面](../../../_images/ex1-copilot-authentication.png)

5. 認証後、Copilot Chat ウィンドウが表示されます。

## まとめ

ラボ リポジトリのコピーを作成し、コード作成を始めるための Codespace を準備できました。

## 次のステップ

次は Copilot を使った作業を開始します。[演習 1 - カスタム instruction][next-lesson]で、プロジェクトの規約を Copilot に学習させます。

## リソース

- [GitHub Codespacesの概要][codespaces]
- [テンプレートからリポジトリを作成する][template-repository]
- [Codespaces の概要][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
