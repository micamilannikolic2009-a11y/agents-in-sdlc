---
title: "レッスン 7 - QA エージェントを作成して使用する"
description: "Issue の要件、quality-checks skill、Playwright MCP を組み合わせる QA カスタム エージェントを作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

`quality-checks` skill を使って自動チェックを実行し、Playwright MCP を使ってブラウザーでフィルタリングの動作を確認しました。ここから、明確に定義された QA プロセスを持つカスタム エージェントにこれらの機能を統合します。

このレッスンでは、次のことを行います。

- カスタム エージェントが instruction、skill、MCP ツールと連携する仕組みを理解する。
- 再利用可能な品質保証プロファイルを作成して確認する。
- QA エージェントを選択し、フィルタリング Issue に照らして結果をレビューする。

## シナリオ

Tailspin Toys は、プル リクエスト (PR) を作成する前に、要件、コード品質、自動チェック、テスト カバレッジ、ブラウザー動作を一貫してレビューしたいと考えています。カスタム エージェントはその QA プロセスを調整し、再利用可能なレポートを提供できます。

## カスタム エージェントとは

カスタム エージェントは、Markdown プロファイルで定義される Copilot の専門化されたバージョンです。プロファイルには、エージェントの目的、instruction、利用可能なツールを記述します。このワークショップでは、`.github/agents/qa.agent.md` に QA ロールを定義し、Copilot CLI で選択します。

これまで使用したカスタマイズには、異なる役割があります。リポジトリ instruction はチームの規約を定義します。`quality-checks` skill は繰り返し可能なチェックをまとめます。Playwright MCP はブラウザー ツールを提供します。QA プロファイルは、要件評価と結果レポートでこれらの機能をどう使うかを Copilot に指示します。これらを置き換えるものではなく、別の会話も必要ありません。

## QA プロファイルを作成する

機能 PR を作成する前に、再利用可能な QA プロファイルを作成します。プロファイルには、QA が実行するチェックと守るべき境界を定義します。

1. Codespace に戻り、フィルタリングの会話が Interactive モードになっていることを確認します。
2. デフォルト エージェントに新しいカスタム エージェントの作成を依頼します。

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## プロファイルを確認する

新しいエージェントを使用する前に、プロファイルを確認し、意図した QA ワークフローと境界が設定されていることを確認します。これにより、機能を検証するだけのつもりでも、不完全または範囲の広すぎるエージェントが機能を変更するのを防げます。

1. `/diff` を入力して `.github/agents/qa.agent.md` を開きます。
2. frontmatter を確認します。`description` は必須で、`name` は省略可能ですが、指定するとエージェントの表示名が明確になります。
3. プロファイルの instruction を読み、QA が要件から開始し、リポジトリの instruction に従い、`quality-checks` skill を実行し、Playwright MCP を使用することを確認します。
4. QA が証跡を示し、実装コードの変更前に確認し、コミットや PR 作成を行わないことを確認します。
5. プロファイルに責任や境界が不足している場合は、続行前にデフォルト エージェントへ修正を依頼します。

## Issue に対して QA を実行する

プロファイル作成後、Copilot CLI はプロジェクト エージェントを読み込みます。Issue と計画の判断がコンテキストにあるフィルタリングの会話を再開し、QA を選択します。

1. 次のプロンプトでエージェントを有効にします。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> エージェントを作成したばかりなので、利用可能なエージェント一覧に表示されない場合があります。ただし存在しているため、上記のコマンドで有効化できます。

2. 次のプロンプトを使って、QA エージェントに機能レビューを依頼します。

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA エージェントが作業を開始します。
4. 完了後に提示されるレポートを確認します。

## まとめと次のステップ

再利用可能な専門ロールをワークフローに追加し、成果をレビューしました。このレッスンでは、次を行いました。

- カスタム エージェントが instruction、skill、MCP ツールと連携する仕組みを理解しました。
- 再利用可能な品質保証プロファイルを作成して確認しました。
- QA エージェントを選択し、フィルタリング Issue に照らして結果をレビューしました。

実装、skill の更新、QA プロファイル、テスト、検証レポートがレビュー可能な状態になりました。次は、[機能 PR にまとめて Agent Merge を使用][next-lesson]します。

## リソース

- [Copilot CLI 用カスタム エージェントを作成する][create-agents]
- [カスタム エージェントの設定][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
