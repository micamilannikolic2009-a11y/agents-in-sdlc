---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 件のプル リクエスト、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使い、Tailspin Toys の一連のワークフローを進めました。具体的には、次を行いました。

- Codespace を準備し、Copilot CLI をインストールしてプロジェクトを確認し、フィルタリング Issue を見つけました。
- 星評価を追加し、転送されたブラウザーで結果をレビューし、最初のプル リクエストを手動でマージしました。
- フィルタリング Issue を出発点に、Plan モードでアプローチを定義し、Autopilot モードで作成し、Interactive モードでレビューしました。
- カスタム instruction でエージェントをガイドし、既存の `quality-checks` skill をカスタマイズして、単体テスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーでフィルタリングを確認しました。
- 品質保証 (QA) カスタム エージェントを作成して選択し、要件、カバレッジ、skill の結果、ブラウザーの証跡を評価しました。
- フィルタリング変更全体をレビューし、フィルタリング PR の Agent Merge を承認しました。
- コンテキスト、モデル、共有、オプションの cloud agent 委任に関するスラッシュ コマンドを確認しました。

## 提供した内容

ワークショップには、更新した `main` から作成する 2 件の PR マイルストーンがあります。

1. **星評価:** ゲーム カードに既存の `starRating` と明示的な未評価状態を表示します。
2. **フィルタリングと品質ワークフロー:** フィルタリングを実装し、instruction を更新して機能に適用し、`quality-checks` レポートをカスタマイズし、QA プロファイルを作成し、関連テストを追加します。

フィルタリングの計画から PR 作成まで、同じ会話とブランチを使用しました。ワークショップを簡素化するため、その作業を 1つの PR にまとめました。

## 検証の種類

コードは複数の方法で確認しました。自動テスト、自分自身によるブラウザー確認、MCP を介した Copilot のブラウザー確認です。`quality-checks` skill は単体テスト、lint、型チェックを実行し、新しい形式で結果を報告しました。QA はその結果を要件とテスト カバレッジのレビューと組み合わせ、PR 前に確認しました。

追加したテストは本当に不足している部分を埋めるべきです。新しいテストが不要な QA 実行でも正しい場合があります。マージを承認する前に、コードと証跡をレビューし、変更後は影響を受ける証跡を更新してください。

## ベスト プラクティス

Copilot に与えるコンテキストとツールが作業を左右します。このワークショップでは、instruction を更新し、skill をカスタマイズし、QA プロファイルを作成し、MCP サーバーを設定しました。チームのニーズに合わせて、これらのカスタマイズを会話間で再利用し、調整してください。instruction は規約を設定し、skill は繰り返し可能なタスクを記述し、カスタム エージェントは専門ロールを定義し、MCP サーバーは外部ツールを接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合わせて**モードとモデル**を選択してください。作成前にアプローチを考える場合は **Plan**、集中した変更に介入を続ける場合は **Interactive**、範囲を明確にしたタスクには **Autopilot** を使用します。定型的な編集には高速なモデル、複雑な作業には高性能なモデルを選択します。

インフラストラクチャと同じくらい、コンテキストも重要です。作成するもの、理由、方法を明確に説明すると、出力に大きく影響します。

## さらに確認できる機能

中心的なワークフローは完了しました。確認するとよい CLI 機能をいくつか紹介します。

- `/review` を使ってコードレビュー エージェントに変更の分析を依頼します。
- `/rubber-duck` を使って問題を整理し、別の視点を得ます。
- `/fleet` を使って独立したサブタスクを並列に調整します。
- `/worktree` を使って別タスクを隔離します。
- `/delegate` を使ってタスクを Copilot cloud agent に送ります。

## 次のステップ

ツールを上達させる最良の方法は、継続して使うことです。本番コード、趣味のコード、長い間構想していた小さなアプリに活用してください。チームで学びを共有し、チームから学びましょう。また、ドキュメントも確認してください。

ターミナルから Tailspin Toys を拡張する場合は、オプションの [Foundry Backer Conciergeシリーズ][foundry]へ進んでください。ほかの環境との違いを確認するには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、[Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI の概要][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [プル リクエストを Copilot CLI で管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
