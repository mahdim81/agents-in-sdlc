---
title: "演習 1 - カスタム命令 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進める必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、コンテキストを参照できるようにします。[instruction file][instruction-files]を使うと、コード生成の指針を Copilot に伝えられます。

この演習では次のことを行います。

- リポジトリのカスタム命令と、パスに応じた instruction file が Copilot にプロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準を伝える方法を確認します。
- 現在の命令のまま、フィルタリング用の最初のデータスライス（publishers helper）を生成します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加します。
- 同じ prompt を再実行し、生成コードに新しい標準が反映される様子を確認します。
- instruction の更新と filtering の土台を `main` に commit し、次の演習で Copilot が最新のガイダンスを使えるようにします。

> [!CAUTION]
> 生成コードが設定した標準から外れる場合があります。Copilot は非決定的に動作します。この演習では、instruction の更新後に振る舞いがどう変わるかを確認します。出力を文字単位で一致させることが目的ではありません。

## Instruction file

### シナリオ

Tailspin Toys には開発プラクティスに関するガイドラインと要件があります。

- データレイヤーには必ず unit test を用意します。
- UI はダークモードで、現代的な見た目にします。
- TSDoc の doc comment をコードに追加します。
- 各 file の先頭に役割を説明するコメントブロックを追加します。

instruction file を使い、これらのプラクティスに沿うための情報を Copilot に伝えます。

### カスタム命令

カスタム命令を使うと、コンテキストや設定を Copilot に伝え、コーディングスタイルや要件を理解したうえで、より適切な提案やコードスニペットを生成できるようにします。コーディング規約、ライブラリ、コードコメントの形式を指定できます。命令はリポジトリ全体にも、特定のファイル種別にも適用できます。

instruction file には 2 種類あります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべて**のリクエストで Copilot に渡す単一の file です。技術スタック、開発中のものの概要、ベストプラクティス、全体に適用するガイダンスなど、プロジェクトレベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種別に適用できます。TypeScript や Astro などの言語、UI component や unit test などの作業向けのガイドラインを記載できます。

> [!NOTE]
> IDE で作業する場合、instruction file は Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリレベルの命令と `applyTo` frontmatter を持つ `*.instructions.md` file の両方を使います。
>
> Copilot は [AGENTS.md や CLAUDE.md など、別の標準形式の instruction file][custom-instructions-support]もサポートしています。

### instruction file を管理するためのベストプラクティス

instruction file の作成に関する詳しい説明はこの演習の範囲外ですが、サンプルプロジェクトは代表的な方法を示しています。

- `copilot-instructions.md` は、プロジェクトの説明、構造、全体に適用するコーディング標準など、プロジェクトレベルのガイダンスに集中させます。
- `*.instructions.md` は、unit test、Astro component、データレイヤーなどのファイル種別や、特定タスク向けの命令に使います。
- 自然な言葉で、明確なガイダンスとコードのよい例・悪い例を示します。

唯一の正解はありません。試しながら、プロジェクトに合う方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、充実した instruction file を用意することをお勧めします。このプロジェクトには、[UI 更新][ui-instructions]や [Astro][astro-instructions] などの作業向けの file があります。
>
> Copilot に instruction file を作成してもらうこともできます。たとえば VS Code の **Configure Chat → Generate Agent Instructions** や Copilot CLI の `/init` があります。利用中の環境に応じて、レッスンで詳しく説明します。
>
> テンプレートを探している場合は、instruction file、カスタムエージェントなどのリソースを集めた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム命令を確認する

リポジトリに含まれる instruction file を確認します。中核となる `copilot-instructions.md` と、タスク向けの `*.instructions.md` file があります。エディターまたは GitHub Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要に加えて **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** 内の **GitHub Actions Workflows** のガイダンスにも注目します。これらの内容は Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` folder を開きます。Astro file、Drizzle データレイヤー、test などの instruction が含まれています。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` field を確認します。この glob はリポジトリルートからの相対パスで対象を指定します。ここでは `**/*.test.ts` に一致する TypeScript test file が対象です。
5. このプロジェクトで unit test を作成する際の命令を確認します。
6. `.github/instructions/drizzle.instructions.md` の末尾まで読みます。ほかの instruction file やプロジェクト内の file へのリンクがあり、大きな instruction を小さく再利用可能な file に分け、コード生成の例を示す方法を確認できます。記載されているパスはリポジトリルートではなく、この instruction file からの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトの標準が記載されていますが、コード内のドキュメント化はまだ必須ではありません。次の手順で TSDoc doc comment とファイルコメントヘッダーの規則を追加します。

## 変更用の branch を作成する

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して新しいターミナルを開きます。
3. 新しい branch を作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 命令を更新する*前に* Copilot Chat を使う

カスタム命令の効果を見るため、現在の命令のまま prompt を送信します。そのあと命令を更新し、同じ prompt を再度送信して違いを確認します。

> [!TIP]
> **Copilot Chat を開く**
>
> 下の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択します。各手順で必要な mode と model を説明します。

1. Copilot が必要なコンテキストだけを見るよう、前の演習で開いたエディターのタブを閉じます。
2. `src/lib/publishers.ts` を開き、helper の配置場所を Copilot に示します。
3. Chat ビューの agent dropdown で **Agent** を選択し、Copilot が file を変更できるようにします。

   ![Chat ビューの agent picker を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. 次の prompt を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot がプロジェクトを調べてコードを更新します。helper と test file の両方が変更されることがあります。
6. 提案された helper が型付き関数で、最初の引数として `db` client を受け取り、publisher の型付き配列を返すことを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` の規約によるものです。
7. 提案コードに TSDoc doc comment とファイルレベルのコメントヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくても doc comment を追加する場合があります。その場合も問題ありません。この演習では、命令を追加したあとの一貫性の向上を確認します。

## リポジトリ全体の標準を追加する

1. `.github/copilot-instructions.md` をもう一度開きます。
2. **Code formatting requirements** セクション（27 行目付近）を探します。既存の標準にはコード内ドキュメントの規則がまだありません。
3. 既存の標準の直後に次の Markdown 行を追加し、ファイルコメントヘッダーと TSDoc doc comment を指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> instruction file はリポジトリ全体のガイダンス用（`.github/copilot-instructions.md`）にも、特定の言語、ファイル種別、タスク向けの `*.instructions.md` にもできます。doc comment の規則のようなプロジェクト全体の標準は、リポジトリレベルの file に記載します。

## prompt を再実行して変化を確認する

1. Copilot Chat に戻り、**New Chat** を選択して会話を新しくします。
2. `src/lib/publishers.ts` を選択して Copilot に対象 file を示します。
3. 先ほどと**同じ prompt** を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案された file の先頭に、次のようなコメントブロックが追加されていることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 提案された関数に、次のような TSDoc comment が含まれていることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

Copilot に新しいプロジェクト標準を伝え、次の演習の土台となるコードに適用できました。

## 命令を commit して branch を push する

1. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して新しいターミナルを開きます。
2. 命令と helper の変更を確認します。

   ```bash
   git status
   ```

3. 命令と helper の土台を stage して commit します。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status に test などの追加変更が表示された場合は、それらも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. branch をリポジトリに push します。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

branch を push したら、バックログにあるドキュメント標準の issue に関連付けてプルリクエストを作成します。GitHub tool は接続済みなので、Copilot に issue を検索し、issue を完了する PR を作成してからマージするよう依頼できます。

> [!NOTE]
> この演習では Copilot が初めて GitHub 上で操作します。プロジェクトテンプレートでは GitHub tool が事前に設定されています。Copilot が初めて tool を使うときに、VS Code で GitHub へのサインインが求められる場合があります。案内に従って認証してください。接続の仕組み（Model Context Protocol）は後の演習で扱います。

1. Codespace 内で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、agent picker で **Agent** が選択されていることを確認します。
3. instruction file の更新に関する issue を検索し、instruction と publishers helper の土台を含む PR を現在の branch から作成するよう Copilot に依頼します。

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が issue を探し、PR を作成します。
5. Copilot が GitHub 操作の許可を求めたら、コマンドを確認して必要に応じて **Allow** を選択します。
6. PR が作成されたら、次の prompt で PR をマージし、ローカルの branch を `main` に戻すよう依頼します。

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. Copilot が GitHub 操作や shell command の許可を求めたら、コマンドを確認して必要に応じて **Allow** を選択します。

GitHub Copilot の支援でプルリクエストを作成し、マージできました。

## まとめと次のステップ

このプロジェクトの instruction file から Copilot がコンテキストを取得する方法を確認し、VS Code の Copilot Chat を使って次のことを行いました。

- 既存の命令でコード生成 prompt を送り、Copilot の出力を確認する。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加する。
- 同じ prompt を再実行し、新しい標準がコード案に反映されることを確認する。
- 命令と helper の土台を commit し、`main` にマージする。

次は [agent mode][next-lesson] で命令を適用し、Copilot にコードベース全体へ新機能を追加してもらいます。

## リソース

- [GitHub Copilot のカスタマイズに使用する instruction file][instruction-files]
- [カスタム命令を作成するためのベストプラクティス][instructions-best-practices]
- [Copilot 向けカスタム命令を改善する 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot 用の個人カスタム命令][personal-instructions]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
