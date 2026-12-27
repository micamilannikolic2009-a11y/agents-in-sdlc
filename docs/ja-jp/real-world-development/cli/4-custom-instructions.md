---
title: "レッスン 4 - カスタム instruction で Copilot をガイドする"
description: "リポジトリの instruction を確認し、ドキュメント規約を追加して、フィルタリング コードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使って作業する場合、コンテキストが重要です。タスクを特定の方法で進める必要がある場合は、そのガイダンスを Copilot に利用させる必要があります。[instruction ファイル][instruction-files]は、Copilot に *何を* 作ってほしいかだけでなく、*どのように* 構造化するかを伝えます。フィルタリングを作成したので、Copilot が使用した instruction を確認し、ドキュメント規約を追加してコードへ適用します。

このレッスンでは、次のことを行います。

- リポジトリの instruction とパス単位の instruction ファイルがエージェントへ届く仕組みを確認する。
- コーディング規約が守られるよう instruction ファイルを更新する。
- instruction ファイルがコードに与える影響を確認する。

## シナリオ

優れた開発チームと同様に、Tailspin Toys にも開発プラクティスに関するガイドラインがあります。たとえば次のとおりです。

- コメントはコードの言い換えではなく、意図や自明でない判断を説明すること。
- `db/` と `src/lib/` のエクスポート関数は、用途、パラメーター、戻り値を TSDoc/JSDoc で文書化し、該当する場合は注入可能な `db` 引数も記載すること。
- 再利用可能な Astro コンポーネントは `Props` の契約を文書化し、関連コードを変更した際にはコメントも最新に保つこと。
- 既存の書式設定と lint ガイダンスを維持すること。

instruction ファイルを使うことで、これらの実践に沿ってタスクを進めるために必要な情報を Copilot に確実に渡せます。

## Instruction ファイル

カスタム instruction を使うと、Copilot にコンテキストや設定を渡し、コーディング スタイルや要件をより正確に理解させられます。好みのコーディング規約、使用ライブラリ、含めたいコメントの種類などを指定できます。リポジトリ全体の instruction を作成することも、特定のタスク向けのコンテキストとして特定のファイル種別に適用することもできます。

instruction ファイルには 2 種類あります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべて**のリクエストで Copilot に送られる単一の instruction ファイルです。プロジェクト レベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、特定の言語、ファイル種別、タスク向けのガイドラインを提供します。

> [!NOTE]
> instruction の形式とサポート状況は環境によって異なります。特定の形式に依存する前に、[カスタム instruction のサポート リファレンス][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム instruction ファイルを確認する

スターター プロジェクトには、instruction ファイルがすでに含まれています。変更による影響を確認する前に、内容を確認しましょう。

1. Codespace に戻ります。
2. Codespaces エディター（ターミナルではなく）で `.github/copilot-instructions.md` を開きます。
3. プロジェクトの簡潔な説明とコーディング ガイダンスを確認します。これらの instruction は、このリポジトリでの Copilot のすべてのやり取りに適用されます。
4. `.github/instructions` フォルダーを開いてファイルを確認します。Astro ファイル、Drizzle データ レイヤー、テストなどの instruction があることがわかります。
5. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドに注目してください。この glob により、instruction を適用するファイルが決まります。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの instruction ファイルや既存プロジェクト ファイルへのリンクを確認します。これにより、大きな instruction を再利用可能な小さなファイルに分割し、コード生成時に Copilot が参照する例を指定できます。

## チームのガイダンスに合わせて instruction ファイルを更新する

既存の instruction は有用ですが、不足している点があります。新しく生成する TypeScript に TSDoc コメントを追加するため、中心となる `copilot-instructions.md` を変更します。

1. `.github/copilot-instructions.md` の **Code formatting guidance** セクションを探します。およそ 35 行目付近にあります。
2. 最後の箇条書きとして、次の行を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新したガイダンスを使用する

会話を開始すると、Copilot CLI はリポジトリの instruction を読み込みます。instruction を保存したら、フィルタリングの会話を終了して再開し、機能のコンテキストを失わずに新しいガイダンスを読み込ませます。

1. フィルタリングの会話がまだ開いている場合は、`/exit` を入力して終了します。Copilot CLI は会話を自動保存します。
2. `game-filters-cli` ブランチのリポジトリ ルートから、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   プロンプトが表示されたら、フィルタリングの会話を選択し、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. 更新したガイダンスを適用するよう依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力して、変更された TypeScript ファイルを確認します。新しく生成された TSDoc コメントが正確にコードを説明していることを確認します。

## まとめと次のステップ

Copilot CLI が instruction ファイルからコンテキストを取得する仕組みを確認し、新しい規約を機能へ適用しました。具体的には、次を行いました。

- リポジトリの instruction とパス単位の instruction ファイルがエージェントへ届く仕組みを確認しました。
- instruction ファイルを更新し、コーディング規約が守られるようにしました。
- instruction ファイルがコードに与える影響を確認しました。

次は、[再利用可能な quality-checks skill をカスタマイズして実行][next-lesson]し、lint とテストを一貫して実行します。

## リソース

- [Copilot CLI のカスタム instruction を追加する][instruction-files]
- [カスタム instruction のサポート][custom-instructions-support]
- [カスタム instruction 作成のベスト プラクティス][instructions-best-practices]
- [Awesome Copilot - instruction ファイルなどのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
