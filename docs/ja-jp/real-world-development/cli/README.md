---
slug: ja-jp/real-world-development/cli
title: "GitHub Copilot CLI"
description: "Copilot CLI のモード、カスタマイズ、MCP ツール、プル リクエスト自動化を学びながら、Tailspin Toys の変更を作成、検証、提供します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

**[GitHub Copilot CLI][about-copilot-cli]** は、ターミナルで GitHub Copilot をエージェント型のコーディング アシスタントとして利用できるようにします。コードベースの探索、コード生成、コマンド実行、外部ツールへの接続をコマンド ラインだけで行えます。

このワークショップでは、次の一連の Tailspin Toys ワークフローを進めます。

1. GitHub Codespacesでプロジェクトを準備し、Copilot CLI をインストールして基本操作を確認します。
2. 星評価の変更を行い、ブラウザーでレビューした後、最初のプル リクエストを手動でマージします。
3. フィルタリング Issue を出発点に、Plan モードでアプローチを決め、Autopilot モードで実装し、Interactive モードでレビューします。
4. リポジトリの instruction を更新し、フィルタリング作業に適用します。
5. 既存の `quality-checks` skill をカスタマイズし、プロジェクト チェックを実行します。
6. Playwright Model Context Protocol (MCP) サーバーを追加し、ブラウザーでフィルタリングを確認します。
7. 品質保証 (QA) カスタム エージェントを作成し、要件、カバレッジ、検証結果をレビューします。
8. フィルタリング変更全体をレビューし、フィルタリング PR に Agent Merge を使用します。
9. コンテキスト、モデル、共有、オプションの cloud agent 委任に関するスラッシュ コマンドを確認します。

ワークショップを集中させるため、星評価とフィルタリングの 2 件の PR を作成します。フィルタリングでは、instruction の更新、skill の更新、QA プロファイル、テストを 1つの会話とブランチで進めます。

## レッスン

| レッスン | トピック | 説明 |
| ------ | ----- | ----------- |
| [0. 前提条件][ex0] | セットアップ | リポジトリと Codespace を作成する |
| [1. Copilot CLI のインストール][ex1] | インストール | Copilot CLI をインストールして認証し、基本操作を確認する |
| [2. 星評価を追加する: 最初の変更][ex2] | 最初の変更 | 既存の評価と未評価の表示を追加し、最初の PR をマージする |
| [3. エージェント モード: Plan と Autopilot][ex3] | エージェント モード | Issue から機能を計画し、Autopilot で作成し、Interactive モードでレビューする |
| [4. カスタム instruction で Copilot をガイドする][ex4] | コンテキスト | instruction を確認して更新し、フィルタリングに適用する |
| [5. quality-checks skill をカスタマイズして使用する][ex5] | 繰り返し可能なチェック | 既存の skill を確認し、レポート形式を変更して実行する |
| [6. Playwright MCP で機能を検証する][ex6] | ブラウザー観察 | CLI に MCP を設定し、フィルタリングの動作を確認する |
| [7. QA エージェントを作成して使用する][ex7] | 要件とカバレッジ | 専門プロファイルを作成して選択し、最終検証の証跡を集める |
| [8. 機能 PR を作成してマージする][ex8] | レビューとマージ | 完成した変更をレビューし、PR を作成して Agent Merge を使用する |
| [9. GitHub Copilot CLI のスラッシュ コマンド][ex9] | CLI 機能 | コンテキスト、モデル、共有、cloud agent へのオプション委任を確認する |
| [10. まとめと次のステップ][ex10] | 概要 | ワークフロー、再利用可能なカスタマイズ、追加リソースを振り返る |
| [オプション: Foundry を組み込む][foundry] | ホスト型エージェント | モデルを準備し、カタログに基づくエージェントをデプロイし、サイトに接続する |

## 前提条件

このワークショップに参加する前に、次を準備してください。

- [ ] **Copilot Student、Pro、Pro+、Business、Enterprise** のいずれかの有効なプランがある GitHub アカウント
- [ ] ターミナル / コマンド ライン操作の基本的な知識
- [ ] インストール済みで設定済みの Git

> [!TIP]
> 有料プランがありませんか。認証済みの学生は [GitHub Education][student-plan] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使用する agent、MCP、code review、Copilot CLI の機能が含まれているため、すべてのワークショップを完了できます。

[student-plan]: https://github.com/education/students

> [!NOTE]
> Copilot Business または Copilot Enterprise を使用している場合は、管理者が Copilot CLI を有効にしていることを確認してください。

## はじめる

**[演習 0: 前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-cli-power-tools/
[ex10]: 10-review/
[foundry]: 8-foundry-agent/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
