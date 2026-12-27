---
title: "演習 5: GitHub Copilot の作業を反復改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー エクスペリエンスの改善と機能追加に関する複数のタスクで GitHub Copilot と作業しました。コードへのドキュメント追加、デザイン チーム向けの関連ゲーム機能、アクセシビリティ機能として高コントラスト モードとライト モード切り替えの実装を Copilot に依頼しました。コードの変更を確認し、必要に応じてフィードバックを Copilot に返して改善を依頼します。

### シナリオ

前述したように、生成 AI を導入しても、ソフトウェア設計と DevOps の基本は変わりません。生成されたコードは常にレビューし、通常の DevOps プロセスを実行します。ここでは、チーム全体へのレビューを有効にする前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能に関する GitHub Copilot の提案を確認します。

## セキュリティと GitHub Copilot cloud agent

Copilot cloud agent は監督なしで非同期にタスクを実行するため、安全性を確保するセキュリティ制約があります。

- Copilot にリポジトリへの読み取り権限が与えられ、コード用ブランチへの書き込み権限のみが与えられます。
- Cloud agent は GitHub Actions 内で、作業用の一時的な独立環境で実行されます。
- GitHub Actions ワークフローを実行する前には、人間の承認が必要です。
- 外部 MCP サーバーへの呼び出しを含む[外部リソースへのアクセスは、既定で制限][agent-firewall]されています。

## 生成されたドキュメントをレビューする

まず、GitHub Copilot cloud agent が生成した最初の PR、コードへのドキュメント追加を確認します。github.com の標準的な PR インターフェースを使用します。

> [!NOTE]
> PR を確認すると、Copilot がファイアウォールによりブロックされたという警告が表示される場合があります。これは想定された動作です。既定では、外部 MCP サーバーへの呼び出しを含む外部リソースへのアクセスが制限されています。[Copilot cloud agent のファイアウォールをカスタマイズまたは無効化][agent-firewall]できます。

1. リポジトリの github.com ページへ戻ります。
2. **Pull Requests** を選択して PR 一覧を開きます。
3. **Add missing documentation** または内容を表す別のタイトルの PR を開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR に **[WIP]** フラグがあります。この場合は作業完了まで待ちます。数分かかることがあります。

4. 準備ができたら、**Files changed** タブを選択して変更をレビューします。

    ![Files changedタブ](../../../_images/shared-pr-files-changed.png)

5. 新しく作成された TSDoc コメントやほかのドキュメントを含む更新コードを確認します。正確な変更はタスクごとに異なります。

    変更を確認する際は、TSDoc コメント、TypeScript規約、コメントヘッダーに注目してください。これらは演習 2 の冒頭で確認したカスタム instruction ファイルに由来します。

6. 更新内容を確認して問題がなければ、**Conversation** タブへ戻りスクロールします。
7. 一部のワークフローが承認待ちになっている場合があります。
8. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

   ![ワークフロー承認画面](../../../_images/shared-approve-workflows.png)

9. ワークフローが PR の checks セクションにキューされます。問題がなければ、単一の Astro アプリのプロジェクト チェックが通過します。完了まで数分かかる場合があります。

## GitHub Copilot に変更を依頼する

Copilot の PR では、一方的に進める必要はありません。チーム メンバーと同様に、PR のコメントやコードのインライン コメントで Copilot をメンションできます。Copilot がコメントを検知し、新しいセッションを開始して対応します。結果は確率的であるため、依頼内容を一律に指定することはできません。たとえば、次のような更新を依頼できます。

- 各コード ファイルの先頭に、役割を簡潔に説明するコメントヘッダーを追加する。
- TypeScript と Astro ファイルに TSDoc コメントを追加する。
- Astro アプリの構造を説明する README を作成する。

1. ドキュメントへの変更を依頼するコメントを追加し、ほかの利用者と同様に **@copilot** をメンションします。上記の案を使うか、コードベースで確認したいドキュメント改善を提案します。
2. **View Session** を選択し、Copilot が更新を実行する様子を確認します。Copilot が新しいセッションを開始して更新します。
3. **Back to pull request** を選択して PR に戻れます。

    ![PRに戻るボタン](../../../_images/ex7-back-to-pr.png)

4. Copilot が変更を完了すると、PR に新しいコミットが追加されます。
5. **Files changed** タブを選択して変更をレビューします。

満足するまで反復改善できます。問題がなければ、PR を ready にして main ブランチへマージします。

![PRをreadyにする](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲームの詳細ページに関連ゲームを表示する Issue を解決するため、Copilot が生成した PR を確認します。

1. GitHub.com のリポジトリへ戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** または内容を表す別のタイトルの PR を選択します。
4. **Files changed** タブを選択して、生成されたコードをレビューします。
5. 更新内容を確認して問題がなければ、**Conversation** タブへ戻りスクロールします。
6. 一部のワークフローが承認待ちになっている場合があります。
7. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

   ![ワークフロー承認画面](../../../_images/shared-approve-workflows.png)

8. ワークフローが checks セクションにキューされます。問題がなければ、単一の Astro アプリのプロジェクト チェックが通過します。完了まで数分かかる場合があります。
9. **オプション:** Codespaceでこのブランチへ切り替え、関連ゲーム機能を手動テストできます。Codespace を開き、ターミナルで次のコマンドを実行します（`<branch-name>` を Copilot が作成したブランチ名、たとえば **copilot/fix-8** に置き換えます）。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot が関連ゲーム機能を作成しました。前と同様に、Copilot cloud agent と反復的に作業して更新を依頼できます。たとえば、表示する関連ゲーム数の調整や、コメントヘッダーと TSDoc コメントの追加を依頼できます（この Issue はカスタム instruction の更新前に割り当てられたことを思い出してください）。前と同様に、**Conversation** タブへコメントを追加すると Copilot が新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、カスタムアクセシビリティ エージェントを使って実装されたアクセシビリティ機能を確認します。この PRには、演習 3で割り当てた高コントラスト モードと、演習 4で mission control から依頼したライト モードの両方が含まれるはずです。

1. GitHub.com のリポジトリへ戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** または内容を表す別のタイトルの PR を選択します。

> [!NOTE]
> Copilot がまだ作業中の場合、PR に **[WIP]** フラグがあります。この場合は作業完了まで待ちます。

4. **Files changed** タブを選択して、生成されたコードをレビューします。
5. 次の点を特に確認します。
   - モード切り替え用のトグル UI コンポーネント
   - ユーザー設定の永続化に使う local storage
   - 高コントラスト モードとライト モードの CSS またはスタイル変更
   - アクセシビリティ属性（ARIA ラベル、キーボード ナビゲーションなど）
   - モード切り替えを管理する JavaScript/TypeScript コード

6. 更新内容を確認して問題がなければ、**Conversation** タブへ戻りスクロールします。
7. 一部のワークフローが承認待ちになっている場合があります。
8. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

   ![ワークフロー承認画面](../../../_images/shared-approve-workflows.png)

9. ワークフローが checks セクションにキューされます。問題がなければ、単一の Astro アプリのプロジェクト チェックが通過します。完了まで数分かかる場合があります。
10. **オプション:** Codespaceでブランチへ切り替え、アクセシビリティ機能を手動テストできます。Codespace を開き、ターミナルで次のコマンドを実行します（`<branch-name>` を Copilot が作成したブランチ名に置き換えます）。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    アプリケーションを起動し、ブラウザーで高コントラスト モードとライト モードの切り替えをテストし、期待どおり動作してページ再読み込み後も保持されることを確認します。

カスタムアクセシビリティ エージェントが、アクセシビリティのベスト プラクティスに沿って Copilot の機能実装をガイドする仕組みを確認できました。アクセシビリティ上の懸念や改善点があれば、前の PR と同様にコメントで **@copilot** をメンションして更新を依頼できます。

## オプション演習 — 委任を継続する

Cloud agent は、実際のバックログ項目を任せて利用者がほかの作業へ集中できる場合に効果的です。リポジトリに追加の Issue を作成し、Copilot に割り当てる習慣を作りましょう。たとえば次のような案があります。

- ゲームの詳細ページに支援申請フォームを作成する。
- ゲーム一覧にページネーションを実装する。
- データ アクセス helper に入力検証とエラー処理を追加する。

## まとめ

Cloud agent ワークショップを完了しました。これらのレッスンで次を行いました。

- このリポジトリに含まれるカスタム instruction ファイルを確認し、cloud agent の成果に与える影響を確認しました。
- Issue を Copilot cloud agent に割り当て、環境のセットアップ、計画、非同期実行を確認しました。
- アクセシビリティ用カスタム エージェントを作成して使用し、高コントラスト モードとライト モード切り替えを追加しました。
- Copilot エージェント ページを mission control として使い、アクセシビリティ セッションを監視し、進行中に操作しました。
- cloud agent の PR をレビューして反復改善し、`@copilot` をメンションして変更を依頼し、ワークフローを承認しました。

## レビューと次のステップ

Cloud agent ワークショップを完了しました。他のワークショップは、ここで実践した内容を補完します。

- 🖥️ **[VS Code ワークショップ](../../vscode/)** — IDE から Copilot Chat の agent mode と MCP 統合を確認します。
- 💻 **[CLI ワークショップ](../../cli/)** — ターミナルから 2件のレビュー済み変更を提供し、Plan モード、Autopilot モード、agent skill、QA カスタム エージェント、Playwright MCP、Agent Merge、オプションの `/delegate` による cloud agent 接続を使用します。

自分のリポジトリで次のアイデアを試してください。

- リファクタリングまたはテスト カバレッジの Issue を cloud agent に割り当てる。
- 別の領域向けカスタム エージェントを作成する。
- 別のスタック向けに `copilot-setup-steps.yml` を設定する。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot エージェントの概要][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent セットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]
- [Copilot cloud agent ファイアウォールの設定][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
