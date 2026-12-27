---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム instruction][previous-lesson] |
|:--|

技術的負債に苦効果している組織はほとんどありません。未解決のセキュリティ問題、更新が必要なレガシーコード、実装する時間がないためバックログに残る機能リクエストなどが該当します。GitHub Copilot cloud agent は、コード更新や機能追加などのタスクを自律的に実行できます。エージェントが作業を完了すると、レビュー用の draft PR を作成します。これにより、定型的な作業を委任して開発を加速し、開発者はより大きな課題に集中できます。

Copilot cloud agent で次の内容を確認します。

- コード生成用の環境をカスタマイズする。
- 操作を安全に実行する。
- Issue のスコープを明確にする重要性。
- Issue を Copilot に割り当てる。

## シナリオ

Tailspin Toys にも解決が必要な技術的負債があります。最初のサイト作成を担当した請負業者がドキュメントを適切な状態に残さず、内容がほぼありません。まずは、アプリケーションのエクスポート関数すべてに TSDoc コメントを追加することを検討しています。

また、デザイン チームはゲームの発見体験を改善する準備を進めています。各ゲームの詳細ページに、同じカテゴリの関連ゲームを表示し、利用者がほかのゲームも閲覧できるようにしたいと考えています。まだ完成度の高い実装は不要で、UX の受け入れテストに使えるプロトタイプで十分です。これは当面のブロッカーですが、ほかに優先度の高い Issue もあります。

これらは、優先度が下がりやすい典型的な作業で、Copilot cloud agent に割り当てるのに適しています。Copilot cloud agent は非同期に作業するため、開発者はほかの作業に集中し、完了後に Copilot の成果をレビューして期待どおりか確認できます。

## GitHub Copilot cloud agent の概要

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同じようにバックグラウンドでタスクを実行できます。[GitHub Issue を Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)など、複数の方法で作業を任せられます。割り当てられると、Copilot は進捗を追跡する draft pull request を作成し、環境をセットアップして作業を開始します。作業中でも完了後でもセッションを確認できます。提案された解決策をレビューできる状態になると、PR で利用者をメンションします。

## スコープを明確にする instruction の重要性

GitHub Copilot に「考える」作業を省略するマジックはありません。見た目が簡単な操作でも、詳細を確認すると複雑になることがあります。[Copilot cloud agent のタスクのスコープを決める際は注意][cloud-agent-best-practices]してください。AI ペア プログラマーとして扱い、段階的に作業し、学び、試行し、必要に応じて調整します。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム instruction

前の演習で、カスタム instruction とそれによる Copilot のガイド方法を確認しました。カスタム instruction の演習を完了している場合は `.github/copilot-instructions.md` の動作をすでに確認しています。そうでない場合は、まず簡単に確認してください。作業を Copilot cloud agent に割り当てる前に、リポジトリに含まれる instruction ファイルを読み取り専用で確認し、後でその影響を確認できるようにします。

GitHub リポジトリの Web UI または、すでに起動している Codespaceで次のファイルを開きます。

- `.github/copilot-instructions.md` - **Code standards** セクション、特に TypeScript規約と TSDoc コメントの要件を確認します。
- `.github/instructions/unit-tests.instructions.md` - `applyTo` frontmatter に注目します。この instruction を `**/*.test.ts` ファイルへスコープします。

次のセクションで `Code lacks documentation` Issue を cloud agent に割り当てるとき、作成されたプル リクエストに TSDoc コメント、TypeScript規約、コメントヘッダーが含まれるか確認します。後の演習でも再度確認します。

## Copilot cloud agent の開発環境をセットアップする

コード作成には、関係者にかかわらず特定の環境とセットアップ スクリプトが必要になることが多く、作業が適切な状態で進められます。Copilot にタスクを割り当てる場合も同じです。Copilot は SWE と同様の方法で作業します。

Cloud agent は作業環境に [GitHub Actions][github-actions]を使用します。作業開始前に実行する特別なセットアップ ワークフローを作成して環境をカスタマイズできます。このワークフローは `.github/workflows/copilot-setup-steps.yml` に設定します。これにより、必要な開発ツールと依存関係にアクセスできます。ラボでは事前設定済みで、Node.js、プロジェクト依存関係、エンドツーエンド テスト用ブラウザー バイナリ、移行済みで初期データを投入した SQLite データベースを利用できます。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ手順をテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Copilot の操作に必要な権限だけを付与します。Copilot は専用トークンで操作します。
    permissions:
      # セットアップ手順でリポジトリを clone する場合（たとえば依存関係のインストール）は `contents: read` 権限が必要です。セットアップで cloneしない場合、手順完了後に Copilot が自動で cloneします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js（Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # ビルドとテストで使うローカル SQLite データベースを移行して初期データを投入します。
      - name: Set up the database
        run: npm run db:setup
```

このファイルは通常の GitHub Actions ワークフローです。

- `copilot-setup-steps` というジョブが 1つ含まれます。Copilot が PR の作業を開始する前に、このジョブを GitHub Actions が実行します。
- `workflow_dispatch` により、リポジトリの **Actions** タブからワークフローを手動実行できます。Copilot 実行を待たずにセットアップの成功を確認できるため便利です。

## ドキュメントを追加する

ドキュメントの重要性は誰もが理解していますが、多くのプロジェクトでは情報が古いか、ドキュメントがありません。これは放置されがちな技術的負債で、生産性を下げ、コードベースの保守や新規開発者の参加を難しくします。Copilot はドキュメント作成に優れているため、Copilot cloud agent に割り当てるのに適した Issue です。バックグラウンドで必要なドキュメントを作成します。

1. 新しいブラウザー タブで github.com のリポジトリへ移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択して新しい Issue ダイアログを開きます。
4. **Blank issue** を選択します。
5. Title に `Code lacks documentation` を設定します。
6. Description に次を設定します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択して Issue を作成します。
8. 右側で **Assign to Copilot** を選択します。

  ![IssueへのCopilot割り当て](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

  ![Copilot割り当ての詳細](../../../_images/ex4-assign-copilot-details.png)

10. **Pull Requests** タブを選択します。
11. `[WIP]: Code lacks documentation` のようなタイトルの新しく生成された PR を開きます。一覧に表示されない場合は、しばらく待ってブラウザーを更新します。
12. 数分後、Copilot が todo リストを作成したことを確認します。

> [!NOTE]
> PR に todo リストが表示されるまで数分かかる場合があります。Copilot は環境を作成し（前述のワークフローを実行し）、プロジェクトを分析して、問題への最適なアプローチを判断します。

13. リストと実行予定のタスクを確認します。
14. PR のタイムラインをスクロールし、Copilot が作業を開始したという更新を確認します。
15. **View session** ボタンを選択します。

  ![Copilotセッション画面](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された状態を確認するにはブラウザーの更新が必要な場合があります。

16. live session をスクロールできること、Copilot がコードを調査し、状態を理解し、計画を考えて決定し、コードを作成する様子を確認します。

これには数分かかる場合があります。Copilot cloud agent の主な目的は、タスクを非同期に実行し、利用者をほかの作業に集中させることです。この機能を活用して、ほかのタスクを cloud agent に割り当て、アプリケーションに機能を追加する作業へ進みます。

## ゲームの詳細ページに関連ゲーム セクションを追加する

Copilot cloud agent の利点は、作業を分担できることです。利用者は一方のタスクに集中し、エージェントは別のタスクに集中できます。デザイン チーム向けに関連ゲーム セクションを追加する作業は時間がかかるとは限りませんが、その時間をほかの作業に使えるかもしれません。Copilot cloud agent に割り当てましょう。

1. github.com のリポジトリへ戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して新しい Issue ダイアログを開きます。
4. **Blank issue** を選択します。
5. Title を `Show related games on the game details page` に設定します。
6. Description に次を設定します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. **Create** を選択して Issue を作成します。
8. 右側で **Assign to Copilot** を選択します。

  ![IssueへのCopilot割り当て](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

しばらくすると、最初のコメントに Copilot が作業中を示す 👀 が表示されます。

![Copilotが作業中を示す目の絵文字](../../../_images/ex4-issue-eyes-emoji.png)

Copilot が 2つ目のリクエストを作業中です。Copilot cloud agent は SWE と同様に動作するため、常時監視する必要はありません。完了後にレビューします。次はカスタム エージェントの作成と使用へ進みます。

## まとめと次のステップ

このレッスンでは [Copilot cloud agent][copilot-agents]を確認しました。Cloud agent では、Copilot に Issue を割り当てて非同期に作業させます。技術的負債への対応、新機能の作成、フレームワーク移行の支援に使用できます。

次の概念を確認しました。

- コード生成用の環境をカスタマイズする。
- 操作を安全に実行する。
- Issue のスコープを明確にする重要性。
- Issue を Copilot に割り当てる。

Cloud agent がバックグラウンドで作業する間、カスタム エージェントの作成と使用へ進めます。[Copilot cloud agent は MCP サーバーも使用でき][cloud-agent-mcp]、前の演習で確認したカスタム instruction を利用できます。

## リソース

- [Copilot cloud agent の概要][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent セットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタム エージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
