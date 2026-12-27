---
title: "レッスン 5 - quality-checks skill をカスタマイズして使用する"
description: "既存の quality-checks skill を確認し、レポート形式をカスタマイズしてフィルタリングを検証します。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

コードを書くことだけが開発ではありません。コードが動作することは手動で確認し、instruction ファイルを使って規約に沿うことも確認しました。しかし、テストや lint、継続的インテグレーション (CI) のほかの処理はどうでしょうか。

このようなタスクには、**agent skill** が適しています。Skill を使うと、Copilot がテストや lint を適切に実行する方法を理解できます。

このレッスンでは、次のことを行います。

- 既存の `quality-checks` skill を確認する。
- 結果のレポート形式をカスタマイズする。
- skill を再読み込みして実行する。

## シナリオ

Tailspin Toys は、単体テスト、lint、型チェックに `quality-checks` skill を使用します。チームは結果を読みやすくするため、レポートを改善したいと考えています。

## Instruction、script、リソース

Agent skill は、再利用可能なタスク instruction、実行可能な script、サポート リソースをまとめ、エージェントが必要に応じて読み込みます。中心には、skill 名のフォルダーと `SKILL.md` という Markdown ファイルがあります。Markdown には、skill の目的を定義する `name` と `description`、概要、呼び出すべき状況を示す frontmatter が含まれます。フォルダーには、skill が使用する script やリソース用のサブフォルダーを含められます。

> [!NOTE]
> 追加フォルダーやファイルは必須ではありません。Tailspin Toys の `quality-checks` skill は、プロジェクトの既存コマンドを使用するため、`SKILL.md` だけで構成されています。

Skill は、チームで共有・再利用できるリポジトリ資産としてプロジェクトの `.github/skills` フォルダーに配置するか、`~/.copilot/skills` にあるユーザー skill フォルダーへ配置できます。

## skill を確認する

単体テスト、lint、型チェックを実行するために Tailspin Toys チームが作成した `quality-checks` skill を確認します。

1. Codespace に戻り、Codespaces エディターで `.github/skills/quality-checks/SKILL.md` を開きます。
2. 先頭の `name` と `description` を確認します。`description` は、Copilot に skill を呼び出すタイミングを判断させます。
3. instruction を読み、テストと lint のプロセスを Copilot にどう案内しているか確認します。
4. skill にまだ **Results output formatting** セクションがないことを確認します。

## 変更前に skill を実行する

Skill は、Copilot CLI から直接呼び出すか、自然言語を使って呼び出せます。Copilot に 3つのチェックの実行を依頼します。

1. Interactive モードのフィルタリング会話へ戻ります。
2. 次のプロンプトを使用します。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後のレポートを確認します。

## レポートをカスタマイズする

実行した内容、成功または失敗、ツールが実際に報告した内容がわかるレポートに改善しましょう。

1. `.github/skills/quality-checks/SKILL.md` に戻ります。
2. ファイルの末尾に次のセクションを追加します。

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. ファイルは自動的に保存されます。

## 更新した skill を実行する

変更を加えたので、実際の動作を確認します。Copilot CLI は、会話を再起動せずに編集済み skill を再読み込みできます。

1. 次を入力します。

   ```plaintext
   /skills reload
   ```

2. 前と同じプロンプトを送ります。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後のレポートを確認し、最初のレポートと比較します。

## まとめと次のステップ

既存の agent skill をカスタマイズして使用できました。このレッスンでは、次を行いました。

- 単体テスト、lint、型チェック用の `quality-checks` skill を確認しました。
- 結果のレポート形式をカスタマイズしました。
- skill を再読み込みして実行しました。

この変更はフィルタリングとともに機能 PR に含まれます。次は、[Playwright MCP サーバー経由][next-lesson]で Copilot にサイトへ直接操作させます。

## その他の skill例

次は追加タスクではなく、コミュニティの参考例です。

- [Agent Skills specification][skill-spec]
- [コントリビューション ワークフロー: `make-repo-contribution`][contribution-example]
- [要件ドキュメント: `prd`][prd-example]
- [図とバンドルされたエクスポート script: `drawio`][drawio-example]
- [ブラウザー テスト: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
