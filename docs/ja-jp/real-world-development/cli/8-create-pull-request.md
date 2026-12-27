---
title: "レッスン 8 - 機能 PR を作成してマージする"
description: "フィルタリング、instruction、skill の更新、QA プロファイル、テストをまとめてレビューし、PR を作成して Agent Merge を使用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルタリングの実装、instruction の更新、skill の更新、品質保証 (QA) プロファイル、テストは 1つのブランチに保存されています。これらをまとめてレビューし、プル リクエストを作成します。星評価のプル リクエストは利用者がマージしましたが、今回は **Agent Merge** にマージ処理を任せます。

> [!NOTE]
> 通常は、機能、instruction の更新、skill の更新、QA エージェントをいくつかの別々の PR に分けます。このワークショップでは、フィルタリングと品質に関する作業を 1つの会話とブランチにまとめ、この PR に含めています。

このレッスンでは、次のことを行います。

- Agent Merge とマージ ライフサイクルの自動化について理解する。
- 完全な機能変更と検証証跡を確認する。
- フィルタリング PR を作成する。
- レビュー後にのみ Agent Merge を有効にし、PR のマージを確認する。

## シナリオ

フィルタリング ワークフロー全体で、Copilot を使って計画、実装、検証を行いました。残りの PR 作業を自動化しながら、マージの承認は開発者が管理できる状態にします。

## Agent Merge の概要

**Agent Merge** は、プル リクエストをマージ可能な状態にする作業を自動化します。有効にすると、Copilot は失敗した継続的インテグレーション (CI) チェックの修正、レビュー コメントへの対応、必要に応じた rebase を進め、リポジトリで許可されている場合は GitHub の自動マージを有効にします。

これまで利用者は **Merge pull request** を直接選択していました。Agent Merge は、その作業を引き受けられます。作業が準備できていると判断してから Agent Merge を有効にしてください。

## Agent Merge を使って PR を管理する

すべてのコードを作成したら、まとめてレビューし、PR を作成して、残りの処理を Agent Merge に任せます。

1. Codespace に戻ります。
2. `/agent` を入力してエージェント ダイアログを開きます。
3. 一覧から **Default** を選択し、<kbd>Enter</kbd> を押します。
4. `/pr create` を使って新しい PR を作成します。
5. `/pr agentmerge` を使って agent merge を有効にします。
6. Copilot が PR の継続的インテグレーションを監視します。すべて成功すると、マージを実行します。
7. 「PR #14 was squash-merged successfully」のような Copilot のメッセージを確認します。

> [!IMPORTANT]
> Agent Merge は、必須承認、ブランチ保護、マージ キュー、リポジトリ設定、権限不足を回避しません。ブロックされた場合は報告された理由を確認し、リポジトリで許可されている場合はレビュー済みのマージを手動で完了します。

## まとめと次のステップ

コード生成、テスト、検証、プル リクエスト処理など、開発プロセスの多くを自動化しました。具体的には、次を行いました。

- Agent Merge とマージ ライフサイクルの自動化について理解しました。
- 完全な機能変更と検証証跡を確認しました。
- フィルタリング PR を作成しました。
- レビュー後に Agent Merge を有効にし、PR のマージを確認しました。

次は、コンテキスト、モデル、共有、オプションの cloud agent 委任に使える、より便利な [Copilot CLI スラッシュ コマンド][next-lesson]を確認します。

## リソース

- [Copilot CLI でプル リクエストを管理する][manage-prs]
- [Copilot CLI コマンド リファレンス][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
