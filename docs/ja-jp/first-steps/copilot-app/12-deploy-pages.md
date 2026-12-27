---
title: "レッスン 12 - GitHub Pages でサイトを公開する"
description: "GitHub Copilot app を使って Pages ワークフローを設定し、プル リクエストをレビューして、公開された Space Quiz を確認します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

GitHub Pages を使って、Space Quiz を公開します。Copilot はワークフローの準備とデプロイ手順を案内できますが、変更をレビューし、サイトが公開されていることを確認する責任は、引き続き利用者側にあります。

このレッスンでは、次のことを行います。

- Copilot に GitHub Pages デプロイを設定するよう依頼します。
- マージ前にワークフローとプル リクエストをレビューします。
- デプロイを確認し、公開されたサイトを検証します。

## シナリオ

Space Quiz はすでに GitHub リポジトリにありますが、簡単に利用できる公開方法が必要です。GitHub Pages に公開すると、サーバーやランタイムを追加せずに、単一ファイルのサイトを公開 URL で提供できます。

## Copilot にデプロイを準備させる

> [!WARNING]
> プル リクエストを作成すると、コードがコミットおよびプッシュされる場合があります。このプロンプトを送る前に、承認設定とマージ先のリポジトリを確認してください。**Approve all** を使用している場合、個別の確認プロンプトは表示されません。

Copilot app の `space-quiz` セッションで、次のプロンプトを送ります。

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## ワークフローとプル リクエストをレビューする

1. README は、リポジトリにまだ存在しない場合にのみ追加されることを確認します。
2. プル リクエストの変更で、ワークフローのビルド手順、デプロイ手順、トリガー、権限を確認します。
3. ワークフローが、未マージのプル リクエストではなくデフォルト ブランチからデプロイすることを確認します。
4. 必要な修正を依頼し、更新された差分をレビューします。マージを承認する前に、必要なプル リクエスト チェックがすべて通過するまで待ちます。

## マージとデプロイを承認する

> [!WARNING]
> 次のプロンプトを送ると、エージェントはプル リクエストのマージ、リポジトリの Pages 設定変更、サイトの公開を実行できます。レビューが完了し、対象リポジトリとプル リクエストを確認してから送ってください。承認設定により、追加の確認なくこれらの操作が実行される場合があります。

レビューしたプル リクエスト番号を `<PR_NUMBER>` に入力し、別のプロンプトを送ります。

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![マージされた space-quiz のプル リクエスト、Build website、Upload artifact、Deploy to Pages のステップを含む GitHub Actions の Deploy website 実行の成功、公開された yourname.github.io/space-quiz/ の Space Quiz を示す 3 準備図。](../../../_images/first-steps-app-pages-deploy.svg)

## デプロイを確認する

1. GitHub Actions のデプロイ実行が成功するまで確認します。
2. 報告された URL を開き、Space Quiz が読み込まれることを確認します。

エージェントが Pages の有効化やプル リクエストのマージを実行できない場合は、指示された手順に従ってください。デプロイが成功し、公開サイトが読み込まれるまで、タスクは完了したとはみなさないでください。

## まとめと次のステップ

Space Quiz が公開サイトとして利用可能になり、エージェントの報告だけでなく、実際のデプロイも確認できました。[レッスン 13: レビューと次のステップ][next-lesson]に進みます。

[next-lesson]: ../13-review/
