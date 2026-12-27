---
title: "演習 3 - カスタム エージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタム エージェントとは

[カスタム エージェント][custom-agents-concept]を使うと、開発ワークフロー内の特定タスクや領域向けに特化した AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown ファイルで定義すると、アクセシビリティを強制するエージェント、セキュリティ コーディング規約を守るエージェント、テスト パターンを統一するエージェントなど、チームの専門知識を再利用可能なエージェントとしてコード化できます。

カスタム エージェントは、プロジェクトの `.github/agents` フォルダーまたはグローバルな `~/.copilot/agents` に Markdown ファイルとして定義します。各ファイルには、少なくとも `name` と `description` を持つ YAML frontmatter と、エージェントの動作、専門性、instruction を定義する Markdown プロンプトがあります。

### カスタム エージェントと agent skill の比較

カスタム エージェントと [agent skill][agent-skills-concept]には、いくつかの共通点があります。どちらも主に Markdown ファイルで定義され、AI に操作方法を指示します。役割を分けると、**カスタム エージェント**は作業者、**skill**はツールです。

カスタム エージェントには独自のコンテキスト ウィンドウがあり、作業の一環として skill（またはほかのエージェント）を調整できます。このラボでは、アクセシビリティ カスタム エージェントがアクセシビリティ ガイドラインに照らしてサイトをレビューおよび更新します。その際に、プル リクエスト ワークフロー skill やテストの実行・管理を行う skill を呼び出す場合があります。

> [!NOTE]
> カスタム エージェントを作成する唯一の正解はありません。環境やシナリオに合うものを見つけるため、試して反復改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

カスタム エージェントで次の内容を確認します。

- カスタム エージェントの定義方法。
- カスタム エージェントにタスクを割り当てる方法。

## シナリオ

Tailspin Toys は、視覚的な能力や設定にかかわらず、すべての利用者がクラウドファンディング プラットフォームにアクセスできるよう、アクセシビリティを重視しています。最近の利用者フィードバックでは、テキストと背景のコントラストが不足しているため、現在のダーク テーマが読みにくい場合があると指摘されています。このアクセシビリティ上の懸念に対処するため、デザイン チームはオン・オフを切り替えられる高コントラスト モードの実装を依頼しました。

アクセシビリティは重要なため、可能な限り迅速に実装する必要があります。カスタム エージェントを使って機能を生成します。

## アクセシビリティ カスタム エージェントを確認する

アクセシビリティ向けのカスタム エージェントはすでに作成されています。内容を確認し、Copilot のガイド方法を理解しましょう。

Codespace に戻り、アクセシビリティ カスタム エージェントのファイルを確認します。

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` フィールドを含む YAML frontmatter を確認します。

> [!CAUTION]
> カスタム エージェントには `name` と `description` を含む frontmatter が必要です。

3. 次のセクションを確認します。
   - アクセシブルな Web サイトを作成する際の主要な責務。
   - アクセシビリティのベスト プラクティス。
   - HTML、CSS、JavaScript のコード例。
   - よくある落とし穴と問題。

## Issue を作成して割り当てる

Mission control は、環境内のすべてのエージェントを操作する中心的な場所です。Copilot cloud agent にタスクを割り当て、タスクを監視し、作業をリダイレクトして追加のガイダンスを提供できます。まず、高コントラスト モードを作成するタスクを割り当てます。

1. リポジトリへ移動します。
2. issues タブを選択します。
3. **New issue** を選択して新しい Issue ダイアログを開きます。
4. **Blank issue** を選択します。
5. Title に `Add high contrast mode to website` を設定します。
6. Description に次を設定します。

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

7. **Create** を選択して Issue を作成します。
8. 右側で **Assign to Copilot** を選択します。
9. カスタム エージェント一覧から **Accessibility agent** を選択します。

    ![カスタムエージェントとAccessibilityが強調されたcloud agent割り当て画面](../../../_images/ex5-select-custom-agent.png)

10. **Assign** を選択します。
11. Copilot がバックグラウンドでタスクを開始します。

## まとめと次のステップ

このレッスンでは、特定のタスクや領域に特化した AI アシスタントである [カスタム エージェント][custom-agents]を確認しました。カスタム エージェントを使うと、チームの専門知識と規約を再利用可能なエージェントとしてコード化し、特定の作業をより効果的に実行できます。

次の概念を確認しました。

- カスタム エージェントの定義方法。
- カスタム エージェントにタスクを割り当てる方法。

Copilot が高コントラスト モードを実装している間、mission control の [エージェント セッションの監視と操作][next-lesson]へ進みます。

## リソース

- [カスタム エージェントの概要][custom-agents]
- [組織でカスタム エージェントを使う準備][org-custom-agents]
- [エンタープライズでカスタム エージェントを使う準備][enterprise-custom-agents]

---

| [← 前のレッスン: GitHub Copilot cloud agent][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
