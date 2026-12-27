---
title: "演習 1 - カスタム instruction (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使って作業する場合、コンテキストが重要です。タスクを特定の方法で行う必要がある場合や、Copilot に伝えるべき背景がある場合は、そのコンテキストに確実に到達できるようにします。[instruction ファイル][instruction-files]を使うことで、Copilot が実行内容だけでなく実行方法も理解できます。

この演習では、次のことを行います。

- リポジトリのカスタム instruction とパス単位の instruction ファイルを通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント規約が Copilot に届く仕組みを確認する。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい規約を追加する。

> [!NOTE]
> VS Code と CLI のワークショップとは異なり、ここでは before/after プロンプトを実行しません。Copilot cloud agent は GitHub Issue を使って非同期に作業するため、リアルタイムの並行比較は困難です。このワークショップで後ほど cloud agent が作成したプル リクエストをレビューするときに、instruction ファイルの影響を確認できます。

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

- `.github/copilot-instructions.md` は、リポジトリへの**すべて**のリクエストで Copilot に送られる単一の instruction ファイルです。ほとんどの Copilot リクエストに関係するプロジェクト レベルの情報を含めます。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種別向けに作成できます。TypeScript、Astro、UI コンポーネント、単体テストなどのガイドラインを提供できます。

> [!NOTE]
> IDE で作業する場合、instruction ファイルは Copilot Chat のコード生成にのみ使用されます。コード補完や next-edit suggestion には使用されません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリ レベルの instruction ファイルと `applyTo` frontmatter を持つ `*.instructions.md` ファイルの両方を使用します。
>
> Copilot は、AGENTS.md や CLAUDE.md など、ほかの規約を使う instruction ファイルも[サポート][custom-instructions-support]しています。

### instruction ファイル管理のベスト プラクティス

instruction ファイルの作成方法の詳細は、このワークショップの範囲外です。ただし、サンプル プロジェクトに含まれる例を参照できます。

- `copilot-instructions.md`には、作成内容、プロジェクト構造、グローバルなコーディング規約など、プロジェクト レベルのガイダンスを記載します。
- `*.instructions.md` を使い、ファイル種別（単体テスト、Astro コンポーネント、データ レイヤー）や特定タスク向けの具体的な instruction を提供します。
- 自然言語を使い、望ましいコードと望ましくないコードの例を示します。

> [!TIP]
> GitHub Copilot を使用するすべてのプロジェクトで、充実した instruction ファイル セットを用意することをお勧めします。このプロジェクトには、[UI 更新][ui-instructions]や [Astro][astro-instructions]など、多くのタスク向けファイルがあります。
>
> Copilot は instruction ファイルの作成にも利用できます。surface ごとに操作方法が異なります。たとえば VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init` が該当します。
>
> テンプレートや開始点が必要な場合は、instruction ファイル、カスタム エージェント、ほかのリソースを集めた [awesome-copilot][awesome-copilot]を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム instruction ファイルを確認する

リポジトリに含まれる instruction ファイルを確認します。中心となる `copilot-instructions.md` と、さまざまなタスク向けの `*.instructions.md` ファイルがあります。エディターまたは GitHub Web UIで開いて確認します。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡潔な説明と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の **GitHub Actions Workflows** ガイダンスにも注目してください。
3. `.github/instructions` フォルダーを開きます。Astro ファイル、Drizzle データ レイヤー、テストなどの instruction があることを確認します。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドは、instruction が適用されるファイルを決める glob（リポジトリ ルートからの相対パス）です。
5. このプロジェクトの単体テスト作成向け instruction を確認します。
6. 最後に `.github/instructions/drizzle.instructions.md` を開き、一番下までスクロールします。ほかの instruction ファイルや既存ファイルへのリンクに注目してください。これにより、大きな instruction を再利用しやすい小さな単位に分割し、コード生成時に Copilot が参照する例を指定できます。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはコーディング規約がありますが、コード内ドキュメントはまだ必須ではありません。次の手順で、TSDoc コメントとファイル コメントヘッダーの規約を追加します。

## 新しいリポジトリ規約を追加する

次に、ドキュメントを TSDoc コメントとファイル レベルのコメントヘッダーとしてコード内に記載するプロジェクト全体の規約を追加します。

1. Codespace ターミナルから新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

`.github/copilot-instructions.md` は、Copilot にプロジェクト レベルの情報を提供するためのファイルです。リポジトリのコーディング規約を文書化しましょう。

1. `.github/copilot-instructions.md` を再度開きます。
2. **Code formatting requirements** セクションを探します。およそ 27 行目付近にあります。このセクションにはコーディング規約がありますが、コード内ドキュメントの規約がないため、生成された helper に doc comment がありませんでした。
3. 次の Markdown 行を既存の規約の直下に追加し、ファイル コメントヘッダーと TSDoc コメントを追加するよう Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> instruction ファイルは、グローバル ガイダンス用のリポジトリ レベル（`.github/copilot-instructions.md`）と、特定の言語、ファイル種別、タスク向けの `*.instructions.md` の両方で作成できます。今回追加した doc comment 規約は、リポジトリ レベルのファイルに置くのが適切です。

## instruction の更新をコミット、プッシュ、マージする

Cloud agent は Issue が対象とするブランチから instruction ファイルを読み取ります。次の演習で Issue を Copilot に割り当てるとき、Copilot は `main` からブランチを作成するため、instruction の変更を `main` に反映する必要があります。

1. 変更を stage してコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチを push します。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプル リクエストを作成してマージします。その後、次の演習で割り当てる Issue に対して cloud agent がこの instruction を読み取ります。

> [!TIP]
> このワークショップでは `main` を直接変更しても構いません。その場合はブランチ作成をスキップし、変更を直接 `main` にコミットできます。ここでブランチを使用する手順は、実際のプロジェクトでの作業方法を再現するためのものです。

## まとめと次のステップ

このプロジェクトの instruction ファイルが Copilot にコンテキストをどう渡すかを確認し、リポジトリ全体の新しい規約を `.github/copilot-instructions.md` に追加しました。以降の演習では、cloud agent が作成するプル リクエストでこの規約を確認します。

次は、[最初の Issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot カスタマイズ用 instruction ファイル][instruction-files]
- [カスタム instruction 作成のベスト プラクティス][instructions-best-practices]
- [カスタム instruction を改善する 5つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot - instruction ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
