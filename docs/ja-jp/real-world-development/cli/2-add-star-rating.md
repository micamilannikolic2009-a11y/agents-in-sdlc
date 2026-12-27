---
title: "レッスン 2 - 星評価を追加する: 最初の変更"
description: "Copilot CLI を使ってゲーム カードを変更し、転送されたブラウザーでレビューし、最初のプル リクエストとしてマージします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Copilot CLI をインストールして会話を試したら、プロジェクトへの最初の変更を行います。変更は小さくします。ゲームのデータには星評価があり、詳細ページにも表示されていますが、ホーム ページのゲーム カードにはまだ表示されていません。エージェントに表示を追加してもらい、変更をレビューして、最初のプル リクエストとしてマージします。

このレッスンでは、次のことを行います。

- 機能ブランチで Copilot との会話を開始する。
- エージェントにプロジェクトへの小さな変更を依頼する。
- `/diff` を使って変更をレビューする。
- 転送されたブラウザーでアプリを実行し、変更を確認する。
- 最初のプル リクエストを作成してマージする。

## シナリオ

Tailspin Toys の各ゲームには星評価があり、すでにゲームの詳細ページに表示されています。一方、ホーム ページのゲーム カードにはタイトル、カテゴリ、出版社、説明だけが表示されています。ウォームアップとして、エージェントに既存の評価を各カードへ表示させましょう。これは小規模で独立した変更なので、最初のセッションに適しています。

## 会話のしくみ

**会話**は、タスクに関して Copilot CLI と作業する場です。Copilot app と異なり、通常の CLI 会話では専用の worktree を作成せず、ターミナルで現在チェックアウトされているリポジトリと Git ブランチを使用します。保存した会話に戻って同じ議論を再開できますが、ファイルとブランチはディスク上の通常の Git 状態として残ります。

会話では、次の 3 種類の情報を確認できます。

- プロンプトとエージェントの応答
- プロジェクトを探索してファイルを編集するエージェントのツール操作
- `/diff` で確認できる変更

## 会話を開始して変更を依頼する

新しい会話を開始し、機能の実装を依頼します。

1. Codespace に戻ります。
2. ターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押します。
3. 開いていない場合は、次のコマンドで Copilot を起動します。

   ```bash
   copilot --yolo
   ```

4. スラッシュ コマンド `/new` を実行し、<kbd>Enter</kbd> を押して、新しいセッションを開始します。
5. 次のプロンプトで変更を依頼します。

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot がプロジェクトを調査し、ゲームの詳細を表示しているファイルを特定し、必要なコードを作成します。これで、Copilot CLI を使った新機能の追加が完了しました。

## 差分をレビューする

小さな変更でも、マージ前にはすべての AI 生成変更をレビューしてください。ここでは、Copilot CLI 内で変更を確認します。

1. `/diff` を入力し、変更されたファイルをすべて確認します。
2. 評価がある場合はゲーム カードに数値が表示され、`starRating` が `null` の場合は `No rating yet` と表示されることを確認します。
3. テストが両方の状態をカバーしていることを確認します。
4. Copilot が実行したチェックの結果を確認し、失敗があれば修正を依頼します。
5. レビューが完了したら、<kbd>Esc</kbd> を押して差分画面を終了します。

> [!NOTE]
> Copilot を含む生成 AI は確率的で決定論的ではないため、正確なコードは例と異なる場合があります。特定の実装ではなく、動作をレビューしてください。

## 変更を確認する

コードを読むだけで動作を推測するのではなく、Copilot にアプリを起動してもらい、Codespaces が転送するブラウザーで更新された UI を確認します。

1. アプリを起動するよう Copilot に依頼します。

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces がポート `4321` を利用可能として報告したら、**Open in Browser** を選択します。
3. ゲーム カードに評価が 5 点満点で表示されることを確認します。
4. Copilot に戻り、起動したサーバーの停止を依頼します。

   ```plaintext
   Stop the development server you started.
   ```

## 最初のプル リクエストを作成してマージする

機能を作成できたので、新しいコードをプロジェクトにマージするためのプル リクエストを作成します。

1. デフォルト エージェントに変更のコミットを依頼します。

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. `/pr create` を入力します。Copilot CLI が既存のコミットをプッシュして PR を作成し、PR の URL を表示します。
3. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、Copilot CLI が表示した URL を選択して PR を開きます。
4. 変更されたファイルとチェックを確認します。
5. 準備ができたら、**Merge pull request** を選択し、マージを確定します。
6. Codespace に戻り、`/exit` を使って Copilot CLI を終了します。
7. ローカルの `main` を更新します。

   ```bash
   git checkout main
   git pull
   ```

## まとめと次のステップ

GitHub Copilot CLI を使って、最初の変更を提供できました。具体的には、次の作業を行いました。

- 機能ブランチで Copilot との会話を開始しました。
- エージェントにゲーム カードへの小さな変更を依頼しました。
- `/diff` を使って変更をレビューしました。
- 転送されたブラウザーでアプリを実行し、星評価を確認しました。
- 最初のプル リクエストを作成してマージしました。

次は、[フィルタリング Issue を出発点に、Plan モードと Autopilot モードを使用][next-lesson]して、より大きな機能を作成します。

## リソース

- [GitHub Copilot CLI の概要][about-copilot-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
