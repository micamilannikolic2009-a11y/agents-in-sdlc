---
title: "レッスン 3 - エージェント モード: Plan と Autopilot"
description: "Plan モードでアプローチを合意し、Autopilot モードで Issue からフィルタリングを作成し、Interactive モードで結果をレビューします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

最初に、小さな機能をプロジェクトへ追加しました。しかし、大きな変更には、より堅牢なプロセスが必要です。GitHub Copilot CLI は組織の既存の開発フローに沿って作業できるため、必要なものを適切な方法で作成できます。このレッスンから複数回にわたり、Issue を使って機能を作成し、コードが正しいこと、機能が意図どおり動作すること、最終的に安全にマージできることを確認する、一般的なエージェント主導の開発プロセスを進めます。

> [!NOTE]
> 機能ワークフローを続ける間は、同じ会話とブランチを使用します。通常はファイルの種類ごとに別々のブランチや PR を使用しますが、このワークショップでは、基本概念に集中できるよう作業を簡略化します。

このレッスンでは、次のことを行います。

- GitHub Issue を出発点に新しい Copilot 会話を開始する。
- Plan モードで要件を定義する。
- Autopilot モードで新しい機能を実装する。
- コードをレビューする。
- 転送されたブラウザーで機能を手動検証する。

フィルタリング機能を進める間、リポジトリの instruction を更新し、既存の `quality-checks` skill をカスタマイズし、MCP による検証を追加し、QA エージェントを作成して、機能 PR を開きます。

## シナリオ

Tailspin Toys のカタログが拡大し、訪問者はゲームをカテゴリや出版社で絞り込める必要があります。バックログ Issue に機能の概要はありますが、カテゴリの組み合わせ方などの詳細について、コーディング前に合意が必要です。Plan モードで判断を整理し、Autopilot モードで範囲を限定した実装を承認します。

## バックグラウンド

開発フローに AI コーディング エージェントを導入しても、基本は変わりません。むしろ、重要性が高まります。多くの開発者は、次のような流れに沿って作業します。

1. 実施内容を説明する Issue から開始する。
2. 作成する内容の計画を立てる。
3. コードを作成してレビューする。
4. テストを実行してコードを検証する。
5. 新しい機能を手動で検証する。
6. プル リクエスト (PR) を作成する。
7. コードをレビューし、継続的インテグレーションが成功したらマージする。

> [!NOTE]
> チームや組織によって具体的な手順は異なりますが、上記の基本的な流れは共通しています。

この標準的な方法に従うことで、AI が生成したコードを要件に照らして確認し、手作業で作成したコードと同じ検証プロセスを通せます。

## 会話モード

**会話モード**は、エージェントに与える自律性の度合いを制御します。<kbd>Shift</kbd>+<kbd>Tab</kbd> を押してモードを切り替えます。

- **Interactive**: 利用者とエージェントが協力します。エージェントは変更案を提示し、次の操作を進める前に利用者の入力を待ちます。
- **Plan**: エージェントが先に計画を作成し、プロジェクト ファイルの編集は行えません。
- **Autopilot**: エージェントがコード作成、テスト、反復を行い、タスクの完了を目指して自律的に作業します。

まず Plan モードで開始し、計画をレビューしてから、Autopilot モードで実装します。

## Issue から開始する

フィルタリング作業を開始する前に、Codespace に戻ってリポジトリとターミナルが使用可能か確認します。

1. Codespace に戻ります。停止している場合は、続行前に再起動します。
2. 星評価の PR がマージ済みであることを確認します。
3. ターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押します。
4. `main` を更新し、フィルタリング作業用のブランチを作成します。

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Copilot CLI を起動します。

   ```bash
   copilot --yolo
   ```

6. <kbd>Tab</kbd> を 2 回押して **Issues** タブを開きます。
7. <kbd>A</kbd> を押して、すべての Issue を表示します。
8. 矢印キーで、**Allow users to filter games by category and publisher** という Issue を選択します。
9. <kbd>C</kbd> を押して Issue をプロンプトに追加し、**Session** タブに戻ります。

プロンプトが `#7`（またはそれに近い番号）から始まることを確認してください。`#` を使うと、GitHub の Issue またはプル リクエスト (PR) をコンテキストに追加できます。

## フィルタリング機能を計画する

計画では、Copilot に実装を任せる前に、機能やタスクの進め方を合意できます。複雑な作業では、計画に時間をかけるのが一般に良い方法です。Plan モードに切り替え、Copilot に計画を作成させましょう。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Plan モードに切り替えます。プロンプトの下に表示されるモード表示が **Plan** になったことを確認します。
2. 前の手順で追加した Issue 参照の後に、次のプロンプトを入力します。

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot が計画作成を始めます。まずプロジェクトを調査し、最適なアプローチを判断します。

3. フィルタリング機能の動作について Copilot が質問する場合があります。利用者の判断に基づいて回答します。正解は 1つではありません。
4. 計画が完了したら、<kbd>Control</kbd>+<kbd>E</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) を押して計画を展開します。
5. 上下にスクロールして計画を確認します。
6. 自分の判断と一致しない部分があれば、Copilot に修正を依頼します。

## Autopilot を承認する

計画を作成してレビューしたら、実装を進めます。Copilot に作業を任せるため Autopilot を使用します。

Autopilot はタスクが完了したと判断するまで反復作業を行います。

1. **Accept plan and build on autopilot (recommended)** または、インストール済みのバージョンで類似のラベルが付いたオプションを選択します。
2. プロンプトの下に表示されるモードが **Autopilot** になったことを確認します。
3. Copilot が計画に沿って反復し、コードを生成し、テストを実行する様子を確認します。

> [!NOTE]
> 承認すると実装がすぐに開始される場合があります。承認前に計画を確認してください。Copilot が依存関係の不足やポート競合を報告した場合は、チェックが完了したと判断する前にセットアップの問題を解決します。

## 実装をレビューして検証する

コードが生成されたら、ほかのコードと同様にマージ前のレビューが必要です。コードをレビューし、サイトを起動して動作を確認します。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Interactive モードに切り替えます。モード表示に **Plan** または **Autopilot** が表示されていないことを確認します。
2. `/diff` を入力し、フィルタリングの実装とテストを確認します。
3. 結果を Issue と計画中に決定した内容と照合します。
4. コードをレビューしたら、<kbd>Esc</kbd> を押して diff 表示を終了します。
5. プロジェクト チェックの出力を確認し、Copilot に失敗の解決を依頼します。

## 新しい機能を確認する

コードは問題ないように見えますが、実際には動作しますか。前回と同様にアプリを起動し、Codespaces の転送ポート経由でサイトを開きます。

1. アプリを起動するよう Copilot に依頼します。

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces がポート `4321` を利用可能として報告したら、**Open in Browser** を選択します。
3. カテゴリ フィルター、出版社フィルター、および計画で決定した組み合わせを試します。
4. リセット動作と結果なしの動作が Issue と決定内容に一致することを確認します。
5. Codespace に戻り、Copilot に起動した開発サーバーの停止を依頼します。

## まとめと次のステップ

さまざまな会話モードを使って機能を作成およびレビューしました。このレッスンでは、次を行いました。

- GitHub Issue を出発点に新しい Copilot 会話を開始しました。
- Plan モードで要件を定義しました。
- Autopilot モードで新しい機能を実装しました。
- コードをレビューしました。
- 転送されたブラウザーで機能を手動検証しました。

次は、[カスタム instruction を使用][next-lesson]して、文書化された実践に沿ったコード生成を確認します。

## リソース

- [Copilot CLI の Autopilot][autopilot]
- [Copilot CLI コマンド リファレンス][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
