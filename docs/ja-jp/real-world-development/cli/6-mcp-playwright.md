---
title: "レッスン 6 - Playwright MCP で機能を検証する"
description: "Copilot CLI で Playwright MCP を確認または設定し、ブラウザーでフィルタリング機能を確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

すでに説明したように、コードを書くことだけが開発ではありません。データや外部サービスを扱い、Copilot が利用できる追加の自動化も必要です。ここで MCP サーバーが役立ちます。MCP サーバーを使うと、Copilot は CLI の組み込み機能を超えて、より多くのツールやサービスを利用できます。

このレッスンでは、次のことを行います。

- Model Context Protocol (MCP) と、Copilot CLI が MCP を使う仕組みを理解する。
- Playwright MCP サーバーを追加する（まだ利用できない場合）。
- エージェントにブラウザーを操作させ、フィルタリング機能を確認してもらう。

## シナリオ

単体テストやエンドツーエンド テストは重要ですが、UI の更新を検証するには実際に UI を操作する必要があります。ユーザーと同じようにサイトを操作できるよう Copilot に権限を与えることで、変更の検証をさらに自動化し、更新が意図どおり動作するという確信を高めます。

## Model Context Protocol (MCP)とは

[Model Context Protocol (MCP)][mcp-blog-post]は、AI エージェントが外部ツールやサービスと通信する仕組みを提供します。MCP を使うと、AI エージェントはリアルタイムで外部ツールやサービスと通信できます。これにより、最新情報へアクセスし、利用者に代わって操作を実行できます。

これらのツールとリソースには MCP サーバー経由でアクセスします。MCP サーバーは、AI エージェントと外部ツールおよびサービスの橋渡しです。各 MCP サーバーは、AI エージェントが利用できる異なるツールやリソース セットを表します。

代表的な MCP サーバーには次のようなものがあります。

- **[GitHub MCP サーバー][github-mcp]**: GitHub リポジトリ、Issue、プル リクエストを管理する API へアクセスできます。
- **[Playwright MCP サーバー][playwright-mcp-server]**: Playwright を使ったブラウザー自動化機能を提供します。

利用可能な MCP サーバーは多数あります。GitHub はエコシステムの発見と貢献を促進する [MCP レジストリ][mcp-registry]を提供しています。

> [!CAUTION]
> MCP サーバーはプロジェクトの他の依存関係と同じように扱ってください。使用前にソースコードを確認し、公開元を検証し、セキュリティ上の影響を検討してください。

## Playwright MCP サーバーを追加する

Playwright MCP サーバーをまだ利用できない場合は、ユーザーと同じように Copilot がサイトを操作できるように追加します。

> [!NOTE]
> Copilot CLI にすでに Playwright MCP が設定されている場合は、セットアップ手順をスキップして次のセクションへ進んでください。

1. Codespace に戻ります。
2. Copilot CLI に次のコマンドを入力して、MCP サーバー追加ダイアログを開きます。

   ```plaintext
   /mcp add
   ```

3. name に `playwright` を入力し、<kbd>Tab</kbd> を押します。
4. サーバー種類が **STDIO** であることを <kbd>Enter</kbd> で確認し、<kbd>Tab</kbd> を押します。
5. **Command** ダイアログに次のコマンドを貼り付けます。

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. <kbd>Control</kbd>+<kbd>S</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) を押して、新しい MCP サーバーを保存します。
7. <kbd>Esc</kbd> を押して MCP ダイアログを終了します。

## Copilot に Playwright で機能を確認させる

前回は、手動で機能が期待どおり動作することを確認しました。今回は、Copilot で利用できる Playwright MCP サーバーを使って同じ確認を行います。

1. 次のプロンプトを使って、Copilot に Playwright MCP を使った機能検証を依頼します。

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> Copilot は通常 MCP サーバーを自動的に判断して使用するため、明示的に指示する必要はありません。ただし、使用すべきツールを把握している場合は、方向を示すのも効果的です。結果が安定しやすくなり、トークンの節約にもなります。

2. ブラウザー内で Copilot が実行する各手順を確認します。
3. レポートを読み、すべての動作が期待どおりか確認します。

Copilot はサーバーを起動し、Playwright でサイトを操作し、サーバーを停止し、レポートを返します。

## まとめと次のステップ

Copilot CLI から Playwright MCP サーバーを使い、実際のブラウザーで機能を確認できました。振り返ると、次を行いました。

- Model Context Protocol (MCP) と Copilot CLI での MCP の利用方法を理解しました。
- Playwright MCP サーバーを追加しました（必要な場合）。
- エージェントにブラウザーを操作させ、フィルタリング機能を確認させました。

次は、skill とブラウザー ツールを専門ロールに統合した [QA カスタム エージェントを作成][next-lesson]します。

## リソース

- [MCPとは、なぜ注目されているのか][mcp-blog-post]
- [Microsoft Playwright MCP サーバー][playwright-mcp-server]
- [Copilot CLI に MCP サーバーを追加する][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
