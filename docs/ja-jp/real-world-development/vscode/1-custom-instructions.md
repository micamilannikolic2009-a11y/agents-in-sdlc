---
title: "演習 1 - カスタム instruction (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を使って作業する場合、コンテキストが重要です。タスクを特定の方法で進める必要がある場合や、Copilot に伝えるべき背景がある場合は、そのコンテキストに確実に到達できるようにします。Copilot とコンテキストを共有する方法は複数あり、主なものが[ instruction ファイル][instruction-files]です。これはコード生成のガイダンスを提供する仕組みです。

この演習では、次のことを行います。

- リポジトリのカスタム instruction とパス単位の instruction ファイルを通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント規約が Copilot に届く仕組みを確認する。
- 現在の instruction を使って、フィルタリング用の最初のデータ スライス（publishers helper）を生成する。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい規約を追加する。
- 同じプロンプトを再実行し、生成されたコードが新しい規約を採用する様子を確認する。
- instruction の更新とフィルタリング スライスを `main` にコミットし、次の演習で更新されたガイダンスを Copilot が使用できるようにする。

> [!CAUTION]
> 生成されたコードは、設定した規約と異なる場合があります。Copilot は確率的に動作します。この演習の目的は、instruction 更新後の振る舞いの傾向を確認することであり、出力を文字単位で一致させることではありません。

## Instruction ファイル

### シナリオ

優れた開発チームと同様に、Tailspin Toys にも開発プラクティスに関するガイドラインがあります。たとえば次のとおりです。

- データ レイヤーには常に単体テストが必要です。
- UI はダーク モードとモダンな外観にします。
- TSDoc コメントとしてコードにドキュメントを追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメント ブロックを追加します。

instruction ファイルを使うことで、これらのプラクティスに沿ってタスクを進めるために必要な情報を Copilot に確実に渡せます。

### カスタム instruction

カスタム instruction を使うと、Copilot にコンテキストや設定を渡し、コーディング スタイルや要件をより正確に理解させられます。好みのコーディング規約、ライブラリ、含めたいコメントの種類を指定できます。リポジトリ全体の instruction を作成することも、特定のファイル種別向けのタスク コンテキストを作成することもできます。

instruction ファイルには 2 種類あります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべて**のリクエストで Copilot に送られる単一の instruction ファイルです。プロジェクト レベルの情報を含めます。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種別向けに作成できます。TypeScript、Astro、UI コンポーネント、単体テストなどのガイドラインを提供できます。

> [!NOTE]
> IDE で作業する場合、instruction ファイルは Copilot Chat のコード生成にのみ使用されます。コード補完や next-edit suggestion には使用されません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリ レベルの instruction ファイルと `applyTo` frontmatter を持つ `*.instructions.md` ファイルの両方を使用します。
>
> Copilot は、AGENTS.md や CLAUDE.md など、ほかの規約を使う instruction ファイルも[サポート][custom-instructions-support]しています。

### instruction ファイル管理のベスト プラクティス

instruction ファイルの作成方法の詳細は、このワークショップの範囲外です。サンプル プロジェクトの例を参考にします。

- `copilot-instructions.md`には、作成内容、プロジェクト構造、グローバルなコーディング規約など、プロジェクト レベルのガイダンスを記載します。
- `*.instructions.md` を使い、ファイル種別（単体テスト、Astro コンポーネント、データ レイヤー）や特定タスク向けの具体的な instruction を提供します。
- 自然言語を使い、望ましいコードと望ましくないコードの例を示します。

> [!TIP]
> GitHub Copilot を使用するすべてのプロジェクトで、充実した instruction ファイル セットを用意することをお勧めします。このプロジェクトには、[UI 更新][ui-instructions]や [Astro][astro-instructions]など、多くのタスク向けファイルがあります。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム instruction ファイルを確認する

リポジトリに含まれる instruction ファイルを確認します。エディターまたは GitHub Web UIで開きます。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡潔な説明と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。
3. `.github/instructions` フォルダーを開き、Astro ファイル、Drizzle データ レイヤー、テストなどの instruction があることを確認します。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドに注目します。どのファイルへ instruction を適用するかを決める glob です。
5. このプロジェクトの単体テスト作成向け instruction を確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、一番下までスクロールします。ほかの instruction ファイルや既存ファイルへのリンクに注目してください。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはコーディング規約がありますが、コード内ドキュメントはまだ必須ではありません。次の手順で、TSDoc コメントとファイル コメントヘッダーの規約を追加します。

## 変更用ブランチを作成する

ベスト プラクティスに従い、変更用ブランチを作成します。

1. 前の演習の codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して新しいターミナルを開きます。
3. ブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## instruction を更新する**前**に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。

custom instruction の影響を確認するため、現在の instruction ファイルを使ってまずプロンプトを送ります。その後、instruction を更新し、同じプロンプトを再実行して違いを確認します。

1. 前の演習で開いたエディター タブを閉じ、Copilot に必要なコンテキストだけを渡します。
2. `src/lib/publishers.ts` を開き、Copilot に helper の配置場所を伝えます。
3. Chat のエージェント ドロップダウンから **Agent** を選択します。

   ![Chat viewのエージェント ピッカーを示すスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送ります。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot がプロジェクトを調査し、helper ファイルとテストにまたがるコード更新を適用します。
6. 提案された helper は、第一引数として `db` client を受け取り、出版社の型付き配列を返す型付き関数です。これは `src/lib/*.ts` に適用されるデータ レイヤー規約によるものです。
7. 提案されたコードに TSDoc コメントとファイル レベルのコメントヘッダーがないことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示しなくても doc comment を追加する場合があります。その場合でも問題ありません。instruction 更新後の一貫性向上がポイントです。

## 新しいリポジトリ規約を追加する

`.github/copilot-instructions.md` は、Copilot にプロジェクト レベルの情報を提供するためのファイルです。リポジトリのコーディング規約を文書化して、提案の質を高めます。

1. `.github/copilot-instructions.md` を再度開きます。
2. およそ 27 行目付近にある **Code formatting requirements** セクションを探します。コーディング規約はありますが、コード内ドキュメントの規約がないため、生成された helper に doc comment がありませんでした。
3. 既存の規約の直下に、次の Markdown 行を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

## プロンプトを再実行して変更を確認する

1. Copilot Chat に戻り、**New Chat** を選択してコンテキストをクリアします。
2. `src/lib/publishers.ts` を再度開きます。
3. 前と同じプロンプトを送ります。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルの先頭に、次のようなコメント ブロックが追加されていることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 提案された関数に、次のような TSDoc コメントが含まれることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

## instruction をコミットしてブランチをプッシュする

1. ターミナルで次を実行し、変更が存在することを確認します。

   ```bash
   git status
   ```

2. instruction の更新と helper の土台を stage してコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status に testなどの追加ファイルが表示された場合は、そのファイルも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

3. ブランチをリポジトリへ push します。

   ```bash
   git push -u origin custom-instructions
   ```

## プル リクエストを作成してマージする

ブランチを push したら、バックログのドキュメント規約 Issue に関連付けたプル リクエストを作成します。Copilot の GitHub ツールを使って Issue を検索し、PR を作成してマージできます。

1. Codespaceで Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat を開き、**Agent** を選択します。
3. instruction ファイル更新に関連する Issue を検索し、現在のブランチから PR を作成するよう依頼します。

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が Issue の検索と PR 作成を開始します。
5. GitHub 操作の許可が求められたら、コマンドを確認して **Allow** を選択します。
6. PR 作成後、PR をマージし、ローカル ブランチを main に戻すよう依頼します。

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. GitHub 操作とシェル コマンドの許可を求められたら、内容を確認して **Allow** を選択します。

GitHub Copilot を使って、プル リクエストを作成してマージできました。

## まとめと次のステップ

このプロジェクトの instruction ファイルが Copilot にコンテキストをどう渡すかを確認し、VS Code の Copilot Chat を使って次を行いました。

- 現在の instruction を使ったコード生成プロンプトを送り、Copilot の出力を確認しました。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい規約を追加しました。
- 同じプロンプトを再実行し、新しい規約を提案コードへ反映させました。
- instruction の更新と helper の土台を `main` にコミットしました。

次は、[agent mode][next-lesson]でこれらの instruction を活用し、Copilot にコードベース全体へ新しい機能を追加します。

## リソース

- [GitHub Copilot カスタマイズ用 instruction ファイル][instruction-files]
- [カスタム instruction 作成のベスト プラクティス][instructions-best-practices]
- [カスタム instruction を改善する 5つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人カスタム instruction][personal-instructions]
- [Awesome Copilot - instruction ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
