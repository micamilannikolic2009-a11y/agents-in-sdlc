---
title: "演習 2 - Copilot Agent modeで新しい機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションへの最も簡単な更新でも、通常は複数ファイルの変更やテスト実行などの操作を必要とします。開発者は、必要なファイルを探し、変更し、テストを実行し、デバッグし、見落としたファイルを見つけて再び更新します。

ここで Copilot Agent modeが役立ちます。

Copilot Agent modeは、IDE 内でより自律的に作業します。既存のプロジェクト構造を調査し、必要な更新を行い、テストなどのタスクを実行し、検出した問題を自動修正するという、開発者に近い動きをします。Agent mode を使ってサイトに新しい機能を追加する方法を確認します。

> [!NOTE]
> Agent mode と cloud agent は似た名前ですが、異なるタイプの体験向けに作られています。Agent mode は IDE 内でタスクを実行し、短いフィードバック サイクルと対話を可能にします。Cloud agent はチーム メンバーのように非同期で作業するペア プログラマーとして、Issue とプル リクエストを介して利用者とやり取りします。

この演習で学ぶことは、次のとおりです。

- Copilot Agent modeがプロジェクトを調査し、関連ファイルを特定し、調整された変更を行う仕組み。
- GitHub Copilot Agent modeが UI とデータ レイヤーにまたがる新機能を実装する方法。
- マージ前に Copilot Agent modeが生成した変更とテストをレビューする方法。

## シナリオ

ゲーム数が増えるため、利用者がカテゴリと出版社で絞り込めるようにします。前の演習で publishers helper を追加済みなので、Copilot Agent modeを使って残りのデータ レイヤー、UI、テスト作業を完了します。

## Tailspin Toys Web サイトを実行する

変更前に、Tailspin Toys Web サイトを確認して現在の機能を理解します。

この Web サイトは、開発者向けテーマのボードゲームをクラウドファンディングするプラットフォームです。ゲーム一覧と詳細を表示します。単一の Astro アプリで、ビルド時に静的 HTML をレンダリングします。ページは Drizzle ORM を介して frontmatter 内からローカル SQLite データベースを直接照会します。別のバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータ アクセス helper は `src/lib/` にあり、インタラクティビティは標準 DOM API を使うスコープ付きの小さな Astro `<script>` で追加します。

### Web サイトを起動する

実行を簡単にするため、単一の Astro 開発サーバーを起動する `npm run dev` タスクがあります。GitHub Codespaceで次の手順を実行します。

1. Codespace に戻ります。前の演習の後は `main` にいるはずです。
2. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して新しいターミナルを開きます。
3. フィルタリング用の新しいブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドで Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーの準備ができると、URL を示すバナーが表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くダイアログが表示された場合は、**x** を選択して閉じます。

5. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、ターミナルの Astro サーバー アドレス `http://localhost:4321` を選択します。

> [!NOTE]
> Codespaceでは、ターミナルから localhost URL を選択すると、`https://<your-codespace-name>-4321.app.github.dev/` にリダイレクトされます。これは Codespace に接続するプライベート トンネルです。

### Web サイトを確認する

Web サイトが起動したら、機能を確認できます。

- **ホームページ**: タイトル、画像、説明を含むボードゲーム一覧を表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、出版社、カテゴリなどの詳細ページへ移動します。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。

Web サイトの初期実装は動作していますが、新しい機能を追加して拡張します。まずバックログを確認します。テンプレートからプロジェクトをセットアップすると、Issue のバックログが自動的に作成されています。

1. Chat viewのエージェント ドロップダウンから **Agent** を選択します。**Agent** はプロジェクト全体にわたる変更を計画・実装し、ターミナル コマンドを実行し、ツールを呼び出します。

   ![Chat viewのエージェント ピッカーを示すスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデル一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> ワークショップの作成者は特定のモデルを推奨しているわけではありません。作成時には Claude Sonnet 4.5 を使用したため、手順に含めています。提案が一貫して再現されることを期待していますが、LLM は確率的であるため、提案はワークショップと異なる場合があります。

> [!NOTE]
> LLM の確率的な性質により、Copilot がほかの MCP コマンドを使用する場合がありますが、タスクは完了できます。

3. 次のプロンプトを Copilot に送ります。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して、すべての Issue を一覧表示するコマンドを実行します。
5. 生成された Issue 一覧を確認します。

Copilot が利用者にとって有用度の高い順に項目を優先付けしたことを確認します。

## instruction ファイルを確認する

エージェントにコード生成を開始させる前に、Copilot のコンテキストとして使用する instruction ファイルを確認するとよいでしょう。[ユーザー インターフェイス (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)ファイルには、Web サイトへの機能追加方法に関するコンテキストがあります。

1. Codespaceで `.github/instructions/ui.instructions.md` に移動します。
2. 機能追加の全体的なガイダンスを確認します。
   - アーキテクチャの概要。
   - コンポーネント設計、テスト可能性、アクセシビリティの原則。
   - Astro、Tailwind CSS、Drizzle などのファイル種別向け instruction へのリンク。

> [!TIP]
> instruction ファイルからほかの instruction ファイルやプロジェクト ファイルを参照できます。パスは instruction ファイルの場所からの相対パスです。

## フィルタリング機能を実装する

フィルタリングを完了するには、少なくとも次の 3つの更新が必要です。

- データ レイヤー（`src/lib/`）のフィルタリングロジックを追加または改善する。
- フィルタリング動作のテストを追加または更新する。
- ゲーム一覧ページにフィルタリング UI を追加する。

テストはマージ前に実行してすべて成功させる必要があります。Copilot Agent modeがこれらのタスクを実行できます。

1. 現在の Copilot 会話を続けるか、**New Chat** を選択して新しい会話を開始します。
2. **Add Context**、**Instructions**、**ui** を選択します。

   ![UI instruction ファイルの選択例を示すスクリーンショット](../../../_images/ex3-select-instructions-file.png)

3. Chat viewのエージェント ドロップダウンで **Agent** を選択したままにします。
4. モデルとして **Claude Sonnet 4.5** を選択したままにします。
5. バックログの関連 Issue に基づいて機能を実装するよう依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調査し、機能に関連するファイルを特定する様子を確認します。データ レイヤー helper、UI、テストを見つけ、ファイル変更とテスト実行を開始します。

   ![Copilotがプロジェクト ファイルを調査するスクリーンショット](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクト調査、ファイル変更、テスト実行などを行います。タスクとコードベースの複雑さによって数分かかる場合があります。作業中にエディターへ **Keep** と **Undo** が表示される場合があります。完了時にはすべての変更について **Keep** または **Undo** を選択できます。

7. Copilot の指示に従い、**Continue** を選択してテストを実行します。

   ![テスト実行の確認ダイアログを示すスクリーンショット](../../../_images/ex3-agent-mode-run-tests.png)

8. 処理中にテストが失敗する場合がありますが、問題ありません。Copilot はコード生成とテストの間を反復し、エラーがなくなるまで作業を続けます。

   ![Copilot Agent modeの完了した Chat セッション](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに潜在的な問題がないか確認します。

> [!CAUTION]
> Copilot やほかの AIツール が生成したコードは、必ずレビューしてください。

10. 実行中の Web サイトをブラウザーで開き、新しい機能を確認します。
11. 動作とコードを確認したら、Copilot Chat で **Keep** を選択します。

## まとめと次のステップ

GitHub Copilot Agent modeを使って Tailspin Toys Web サイトに新しい機能を追加する方法を確認しました。

- Copilot Agent modeが UI とデータ レイヤーにまたがる新機能を実装できます。
- Agent modeがプロジェクトを調査し、関連ファイルを特定し、調整された変更を行えます。
- マージ前に Agent modeが生成した変更とテストをレビューできました。

次は、[Playwright MCP サーバーで機能をテスト][next-lesson]し、プル リクエストを作成します。

### ボーナス演習 - ページングを実装する

ゲーム数が増えると、ページングが必要になります。この演習で学んだスキルを使い、Copilot にページングの実装を依頼します。

- 既存の instruction ファイルを含むベスト プラクティスに従います。
- ページサイズを利用者に選択させるか、固定値にするかを決めます。
- 必要なガイダンスをプロンプトに含めます。
- GitHub Copilot に変更やコンテキストを求めながら反復改善します。

## リソース

- [Copilot の ask、edit、agent modeの違いと使い分け][choose-mode]
- [VS Code の Agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
