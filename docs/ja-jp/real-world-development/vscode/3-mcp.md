---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: Agent mode][previous-lesson] · [次のレッスン: カスタム エージェント →][next-lesson]

Agent modeでフィルタリング機能を作成しました。プル リクエストを開く前に、ブラウザーで実際に動作することを確認します。自分でアプリを操作する代わりに、**Playwright MCP サーバー**を接続し、Copilot に実際のブラウザーを操作させて機能をテストしてもらいます。

この演習では、次のことを行います。

- Model Context Protocol (MCP) と、MCP サーバーが Copilot のツールを拡張する仕組みを理解する。
- ワークスペースに Playwright MCP サーバーを追加する。
- Copilot にブラウザーでフィルタリング機能を手動テストさせる。
- ブランチを公開し、フィルタリング作業のプル リクエストを作成する。

## Model Context Protocol (MCP)とは

Agent modeはエディターの外へアクセスできることで、はるかに強力になります。Model Context Protocol (MCP) は、Copilot が外部ツールやサービスへ接続するための標準的な方法です。

![agent modeの内部構造と、MCP サーバーや VS Code 拡張機能のツールを含むコンテキスト、LLM、ツールとの対話を示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/)は、AI エージェントが外部ツールやサービスと通信する仕組みを提供します。MCP を使うと、AI エージェントはリアルタイムで外部ツールやサービスと通信でき、最新情報へアクセスし（リソース）、利用者に代わって操作を実行できます（ツール）。

ツールやリソースには MCP サーバー経由でアクセスします。MCP サーバーは、AI エージェントと外部ツールおよびサービスの橋渡しです。

代表的な MCP サーバーには次があります。

- **[GitHub MCP サーバー](https://github.com/github/github-mcp-server)**: GitHub リポジトリ管理 API へのアクセスを提供します。
- **[Playwright MCP サーバー](https://github.com/microsoft/playwright-mcp)**: Playwright を使ったブラウザー自動化機能を提供します。

GitHub はエコシステムの発見と貢献を促進する [MCP レジストリ](https://github.com/mcp)を提供しています。

> [!CAUTION]
> MCP サーバーは、プロジェクトのほかの依存関係と同様に扱ってください。使用前にソースコードを確認し、公開元を検証し、セキュリティ上の影響を検討してください。信頼できる MCP サーバーだけを使用し、機密リソースや操作へのアクセス許可には注意してください。

## MCP 設定を確認する

`.vscode/mcp.json` は、この VS Code ワークスペースで利用可能な MCP サーバーを設定します。

1. Codespaceで `.vscode/mcp.json` を開きます。
2. 次のように `github` サーバーが設定済みであることを確認します。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

この `github` エントリはプロジェクト テンプレートに含まれているため、前の演習で Copilot がバックログ Issue を読み取れました。[リモート GitHub MCP サーバー][remote-github-mcp-server]を使用し、ローカルにインストールする必要はありません。

## Playwright MCP サーバーを追加する

次に 2つ目のサーバーを追加します。[Playwright MCP サーバー][playwright-mcp-server]を使うと、Copilot はブラウザーを操作できます。

1. `.vscode/mcp.json` に、`github` と並べて `playwright` エントリを追加します。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. ファイルを保存します。

リモートの `github` サーバーとは異なり、`playwright` は**ローカル** サーバーです。VS Code が `npx @playwright/mcp@latest` を実行して起動します。`--headless` は可視ウィンドウなしでブラウザーを実行するため、デスクトップ画面がない Codespaceで必要です。

> [!NOTE]
> Tailspin Toys プロジェクトではすでにエンドツーエンド テストに Playwright を使用しているため、ブラウザーは通常インストール済みです。ブラウザーがない場合は、Copilot に `npx playwright install chromium` を実行させて再試行します。

## サーバーを起動して信頼する

VS Codeは MCP サーバーを**オンデマンド**で起動します。Copilot がサーバーのツールを初めて使うとき、VS Codeがサーバーを起動し、信頼確認を求めます。

1. `.vscode/mcp.json` の `playwright` エントリ上に表示される **Start** を選択して起動し、設定が正しいことを確認します。
2. サーバーを信頼するか確認されたら、設定をレビューして信頼します。

手動起動は任意です。スキップした場合は、次のステップで Copilot がツールを初めて必要としたときに起動して確認します。

## フィルタリング機能をテストする

[Playwright MCP サーバー][playwright-mcp-server]を使うと、Copilot は実際のブラウザーを操作できます。

サーバーを接続し、アプリを起動したら、作成したばかりのフィルタリング機能を確認するよう Copilot に依頼します。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot が Playwright MCP サーバー経由でブラウザーを起動し、各ステップを実行し、結果を報告します。Issue の受け入れ基準と照合し、問題があればフォローアップまたは修正を依頼します。

> [!NOTE]
> テストにはアプリが `http://localhost:4321` で実行されている必要があります。開発サーバーを停止している場合は、プロンプト送信前に再起動します。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開してプル リクエストを作成する

機能が動作することを確認できたら、チームがレビューできるようプル リクエスト (PR) を作成します。まず `filtering-vscode` ブランチを公開します。

1. Codespaceの **Source Control** パネルへ移動し、Copilot が行った変更を確認します。
2. **+** アイコンを選択して変更を stage します。
3. **Sparkle** ボタンを使ってコミット メッセージを生成します。

   ![変更を示す Source Control パネルのスクリーンショット](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択してブランチをリポジトリへ push します。

## プル リクエストを作成する

github.comや GitHub CLI など、PR を作成する方法はいくつかあります。ここでは GitHub Copilot を使って作成します。

1. Copilot Chat パネルへ移動し、**New Chat** を選択します。
2. エージェント ドロップダウンで **Agent** を選択します。
3. Copilot に PR 作成を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 必要に応じて **Continue** を選択し、Copilot が情報収集と操作を実行するのを許可します。
5. Copilot が Issue を検索し、正しい Issue を見つけて PR を作成する様子を確認します。
6. Copilot が生成したリンクを選択して PR を確認します。今は**マージしません**。

## まとめと次のステップ

この演習で、次を行いました。

- Model Context Protocol (MCP) と MCP サーバーによる Copilot の拡張方法を理解しました。
- Playwright MCP サーバーをワークスペースへ追加しました。
- ブラウザーでフィルタリング機能をテストしました。
- ブランチを公開し、フィルタリング作業の PR を作成しました。

MCP サーバーで機能を**テスト**しましたが、MCP は Copilot の拡張方法の一つです。次は、アクセシビリティ レビューなどの特定タスクを効率化する[カスタム エージェントを作成][next-lesson]します。

## リソース

- [MCPとは、なぜ注目されているのか][mcp-blog-post]
- [Microsoft Playwright MCP サーバー][playwright-mcp-server]
- [GitHub MCP サーバー][github-mcp-server]
- [GitHub MCP レジストリ][mcp-registry]
- [VS Code の MCP サーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
