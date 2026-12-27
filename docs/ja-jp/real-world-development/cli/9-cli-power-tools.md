---
title: "レッスン 9 - GitHub Copilot CLI のスラッシュ コマンド"
description: "コンテキスト管理、モデル選択、セッション共有、オプションの cloud agent 委任に関するスラッシュ コマンドを確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

優れた CLI ツールと同様に、GitHub Copilot CLI には操作用のスラッシュ コマンドが多数用意されています。これらのコマンドは高度な機能、内部情報、追加の設定オプションを提供します。すでに `/diff`、`/mcp`、`/skills`、`/agent`、`/pr` を使用しました。ここでは、ほかの便利なコマンドを確認します。

このレッスンでは、次のことを行います。

- `/context` と `/compact` を使って、Copilot の会話コンテキスト管理を確認する。
- `/model` を使って利用可能なモデルを確認する。
- `/share` を使ってセッションをエクスポートまたは共有する方法を学ぶ。
- 並列作業、worktree、cloud agent への委任を行うオプション コマンドを確認する。

## シナリオ

CLI の中心的なワークフローは完了しました。ここでは、コンテキスト管理、モデル切り替え、セッション共有、必要に応じた [Copilot cloud agent][about-cloud-agent]への委任など、追加の機能を確認します。

## Copilot CLI のコンテキストを確認する

大規模または複雑なタスクでは、モデルの最大コンテキスト ウィンドウに達する場合があります。Copilot CLI は必要に応じて会話を自動圧縮し、スラッシュ コマンドで確認または手動圧縮できます。

1. Codespace に戻り、Copilot CLI が開いていない場合はリポジトリ ルートから起動します。
2. 次を入力します。

   ```plaintext
   /context
   ```

3. モデル、現在のトークン使用量、システム instruction、ツール、メッセージ、空き領域によるコンテキストの分割を確認します。
4. 会話を圧縮します。

   ```plaintext
   /compact
   ```

5. 再度 `/context` を入力して結果を比較します。会話が小さい場合は大きな変化がないことがあります。

> [!NOTE]
> Copilot CLI はコンテキスト ウィンドウが埋まると自動的に圧縮します。圧縮タイミングを選びたい場合は `/compact` を使用します。無関係なタスクへ切り替えて新しい会話を開始する場合は、`/clear` または `/new` を使用します。

## モデルを選択する

モデルごとに得意分野や特性が異なり、開発者ごとの好みもあります。Copilot CLI では、利用可能なモデルを一覧表示し、使用するモデルを選択できます。

1. 次を入力します。

   ```plaintext
   /model
   ```

2. 利用可能なモデルと使用量情報を確認します。
3. 現在のモデルを維持するか、別のモデルを選択するか、<kbd>Esc</kbd> を押して一覧を閉じます。

## セッションを共有する

チームで協力し、学びを共有することは、AI ツールの活用を向く上で役立ちます。`/share` コマンドでは、セッションを Markdown または HTML ファイルにエクスポートし、共有リンクを作成し、GitHub gist として公開できます。

1. `/help` を入力し、使用中のバージョンで利用できる `/share` オプションを確認します。
2. セッションを共有する場合は、目的に合う保存先を選択します。たとえば、ローカルへの Markdown エクスポートには `/share file` を使用します。
3. 誰かに送ったり公開したりする前に、エクスポート内容を確認します。セッションのエクスポートには、プロンプト、応答、プロジェクト情報が含まれる場合があります。

リンクや gist の公開は任意です。チームが共有を意図していないリポジトリや会話の内容は公開しないでください。

## オプション: スケールアウトまたは委任

このワークショップの中心的な内容は完了しました。Copilot CLI は、大規模なタスク向けのコマンドも提供しています。

- `/fleet` は独立したサブタスクをサブエージェントに分割し、並列実行できます。
- `/worktree` は別タスク用の隔離された Git worktree を作成できます。
- `/delegate` はタスクを Copilot cloud agent に送信し、非同期で作業させて、プル リクエストを作成させる場合があります。

これらのコマンドは、追加の worktree やリモート作業を作成する場合があるため任意です。試す前に、新しく範囲を明確にしたタスクを用意し、通常のワークフローで結果を確認してください。非同期エージェント作業をさらに詳しく確認する場合は、[cloud agent ワークショップ][cloud-workshop]へ進んでください。

## まとめと次のステップ

Copilot CLI のスラッシュ コマンドを使うと、設定、セッション共有、内部の進行状況確認ができます。このレッスンでは、次を行いました。

- `/context` と `/compact` を使って、Copilot の会話コンテキスト管理を確認しました。
- `/model` を使って利用可能なモデルを確認しました。
- `/share` を使ってセッションをエクスポートまたは共有する方法を学びました。
- 並列作業、worktree、cloud agent への委任を行うオプション コマンドを確認しました。

Copilot CLI にはほかにもスラッシュ コマンドがあり、確認できる内容も多数あります。[学んだことを振り返る][next-lesson]ことで、学習の旅を締めくくり、次のステップを確認しましょう。

## リソース

- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI のコンテキスト管理][context-management]
- [Copilot cloud agent の概要][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
