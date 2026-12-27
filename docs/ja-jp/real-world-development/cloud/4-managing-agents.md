---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の演習では、ユーザー エクスペリエンスの改善と機能追加という 3つのタスクを Copilot cloud agent に依頼しました。Cloud agent は非同期かつ自律的に動作しますが、タスクを監視できることも重要です。

cloud agent に割り当てたタスクを管理するツールには、GitHub.com の[エージェント ページ][agents-page]があります。この mission control から、open pull request を持つすべてのエージェント タスクを確認し、実行された操作を調査し、進行中のセッションを操作してガイダンスを与えられます。

このレッスンでは、次のことを行います。

- エージェント ページで cloud agent のタスクを監視する。
- 進行中のセッションに追加機能を指示する。

## シナリオ

高コントラスト モードの作成をエージェントに依頼した後、チームはライト モードも追加したほうがよいと判断しました。サイトのスタイル更新と切り替え機能の実装はすでに進行中なので、高コントラスト モードに加えてライト モードを追加するようエージェントへ指示します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの現在の状態を確認します。

1. [Copilot エージェント ページ](https://github.com/copilot/agents)へ移動します。
2. メイン ペインと左ペインのタスク一覧を確認します。割り当てたタスクには次のようなものがあります。
    - コードベースのドキュメント更新。
    - ゲーム変更用 API の生成。
    - Web サイトへの高コントラスト モード追加。
3. 実行中のタスクを 1つ選択し、Copilot が実行した操作を確認します。次のような操作が含まれます。
    - リポジトリのコードを checkout。
    - Copilot の作業環境を作成。
    - MCP サーバーをセットアップ。
    - 割り当てたタスクを完了するための各ステップを実行。

> [!NOTE]
> 表示される正確な手順は、Copilot の作業状態や採用したアプローチによって異なります。

4. 右側に表示される pull request (PR) ペインにも注目してください。監視のために PR と変更ファイルを確認できます。

## Cloud agent を操作する

アクティブなタスクを確認できたので、高コントラスト モードの作業中にライト モード切り替えの追加を Copilot に依頼します。

1. 高コントラスト モードの追加に関係するセッションを選択します。タイトルは Copilot が使用した名前や現在の状態によって異なります。

    ![mission controlのアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業を開始したことを示すまで数分間セッションを確認します。下のようなメッセージが表示されます。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![steer active session while copilot is working ダイアログを示すcloud agentタスク画面](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを認識し、作業フローへ組み込む様子を確認します。

## Copilot に作業を任せる

前と同様に、Copilot が更新されたタスクの作業を進めます。メッセージ送信時に進行中だったステップを完了した後、新しいリクエストを作業フローへ組み込みます。

完了には数分かかる場合があります。この間に、ここまで学んだことを振り返る良い機会です。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent タスクを監視・操作するための中心的なハブである Copilot エージェント ページを確認しました。この mission control では、アクティブなタスクと完了したタスクを追跡し、実行中の作業を確認し、進行中のタスクのスコープ変更や追加ガイダンスを指示できます。

次の概念を確認しました。

- mission control とエージェント ページで cloud agent タスクを監視する。
- 進行中のセッションをリダイレクトし、追加機能を依頼する。

Copilot がアクセシビリティ機能の実装を完了する間、[Copilot が作成したプル リクエストの反復改善][next-lesson]へ進みます。

## リソース

- [Copilot エージェント ページ][agents-page]
- [カスタム エージェントの概要][custom-agents]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
