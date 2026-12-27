---
title: "演習 4 - カスタム エージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタム エージェントとは

[カスタム エージェント][custom-agents-concept]を使うと、開発ワークフロー内の特定タスクや領域向けに特化した AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown ファイルで定義すると、Copilot に明確な instruction、ベスト プラクティス、コーディング パターン、ドメイン固有の知識を与えられます。チームの専門知識を再利用可能なエージェントとしてコード化できます。たとえば、[WCAG][wcag]準拠を強制するアクセシビリティ エージェント、セキュリティ コーディング規約に従うエージェント、テスト パターンを統一するエージェントがあります。

カスタム エージェントは、プロジェクトの `.github/agents` フォルダーまたはグローバルな `~/.copilot/agents` に Markdown ファイルとして定義します。各ファイルには、少なくとも `name` と `description` を持つ YAML frontmatter と、エージェントの動作、専門性、instruction を定義する Markdown プロンプトがあります。

### カスタム エージェントと agent skill の比較

カスタム エージェントと [agent skill][agent-skills-concept]には共通点があります。どちらも主に Markdown ファイルで定義され、AI に操作方法を指示します。役割を分けると、**カスタム エージェント**は作業者、**skill**はツールです。

カスタム エージェントには独自のコンテキスト ウィンドウがあり、作業の一環として skill（またはほかのエージェント）を調整できます。このラボでは、アクセシビリティ カスタム エージェントがアクセシビリティ ガイドラインに照らしてサイトをレビューおよび更新します。

> [!NOTE]
> カスタム エージェントを作成する唯一の正解はありません。環境やシナリオに合うものを見つけるため、試して反復改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚的な能力や設定にかかわらず、すべての利用者がクラウドファンディング プラットフォームにアクセスできるよう、アクセシビリティを重視しています。最近の利用者フィードバックでは、テキストと背景のコントラストが不足しているため、現在のダーク テーマが読みにくい場合があると指摘されています。デザイン チームは、利用者がオン・オフできる高コントラスト モードの実装を依頼しました。

アクセシビリティは重要なため、可能な限り迅速に実装する必要があります。カスタム エージェントを使って機能を生成します。

この演習では、次のことを行います。

- 既存のアクセシビリティ カスタム エージェントをレビューする。
- Copilot Chatでアクセシビリティ エージェントを使用して高コントラスト モードを実装する。

## アクセシビリティ カスタム エージェントを確認する

アクセシビリティ向けのカスタム エージェントはすでに作成されています。内容を確認し、Copilot のガイド方法を理解しましょう。

Codespace に戻り、ターミナルを開いて、アクセシビリティ作業用に `main` から新しいブランチへ切り替えます（演習 3のフィルタリング PR は別に保管します）。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` フィールドを含む YAML frontmatter を確認します。

> [!CAUTION]
> カスタム エージェントには `name` と `description` を含む frontmatter が必要です。

3. 次のセクションを確認します。
   - アクセシブルな Web サイトを作成する際の主要な責務。
   - アクセシビリティのベスト プラクティス。
   - HTML、CSS、JavaScript のコード例。
   - よくある落とし穴と問題。

## Copilot Chatでカスタム エージェントを使用する

VS Codeは、`.github/agents` に定義されたすべてのカスタム エージェントを Copilot Chat 画面下部のエージェント ドロップダウンに表示します。カスタム エージェントを選択すると、その instruction とツールにスコープされたチャット セッションになります。

> [!TIP]
> **Copilot Chat を開く**
>
> 演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。

1. Chat viewのエージェント ドロップダウンから **Agent** を選択します（まだ選択していない場合）。

   ![Chat viewのエージェント ピッカーを示すスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

2. チャット画面下部のエージェント ドロップダウンを選択します。
3. 利用可能なエージェント一覧から **Accessibility agent** を選択します。
4. アクセシビリティ エージェントへ次のプロンプトを送ります。

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chat が作業を開始します。コードベースを調査し、変更案を提示し、プロジェクト ファイルへ編集を適用します。
6. 編集が適用されると、**Files changed** インジケーターが更新され、エージェントが変更したファイル一覧を確認できます。

> [!NOTE]
> この処理には数分かかる場合があります。Astro コンポーネント、CSS、関連テストなど、リポジトリに実際の変更を加えます。

この進行中の作業は次の演習でレビューおよび操作します。

## まとめと次のステップ

このレッスンでは、特定のタスクや領域に特化した AI アシスタントである [カスタム エージェント][custom-agents]を確認しました。カスタム エージェントを使うと、チームの専門知識と規約を再利用可能なエージェントとしてコード化できます。

次の概念を確認しました。

- カスタム エージェントの定義方法。
- Copilot Chat の agent modeでカスタム エージェントを使用する方法。

次は、[エージェントの作業を監視・操作][next-lesson]し、変更をレビューしながらライト モード切り替えを追加します。

## リソース

- [カスタム エージェントの概要][custom-agents]
- [IDEでカスタム エージェントを作成する][creating-custom-agents-ide]
- [VS Code のカスタム エージェント][custom-agents-vscode]
- [カスタム エージェントの設定][custom-agents-config]
- [awesome-copilot のカスタム エージェント][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP サーバーで機能をテストする][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
