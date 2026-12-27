---
title: "演習 1 - カスタム命令 (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: GitHub Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進める必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、必要なコンテキストを参照できるようにしておきます。[instruction file][instruction-files]を使うと、何をしてほしいかだけでなく、どのように作業してほしいかも Copilot に伝えられます。

この演習では、次のことを行います。

- リポジトリのカスタム命令と、パスに応じた instruction file を通じて、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準が Copilot にどのように伝わるかを確認します。
- `.github/copilot-instructions.md` に、リポジトリ全体に適用する標準を追加します。

> [!NOTE]
> VS Code や CLI のハーネスとは異なり、この演習では変更前後のプロンプトを比較しません。Copilot cloud agent は GitHub issue を使って非同期に動作するため、リアルタイムで並べて効果を示すのが難しいためです。このハーネスの後半で、cloud agent が作成したプルリクエストをレビューするときに、instruction file の影響を確認できます。

## Instruction file

### シナリオ

Tailspin Toys には、開発プラクティスに関するガイドラインと要件があります。たとえば次のとおりです。

- データレイヤーには必ず unit test を用意します。
- UI はダークモードで、現代的な見た目にします。
- TSDoc の doc comment をコードに追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメントブロックを追加します。

instruction file を使って、これらのプラクティスに沿ってタスクを進めるために必要な情報を Copilot に渡します。

### カスタム命令

カスタム命令を使うと、コンテキストや設定を Copilot に伝え、コーディングスタイルや要件を理解したうえで、より適切な提案やコードスニペットを生成できるようにします。好みのコーディング規約、ライブラリ、コードコメントの形式などを指定できます。リポジトリ全体に適用する命令も、特定のファイル種別に適用する命令も作成できます。

instruction file には次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべての**リクエストで Copilot に渡される単一の instruction file です。Copilot Chat や CLI に送る多くのリクエストに関わる、プロジェクトレベルの情報を記載します。たとえば、技術スタック、開発中のものの概要、ベストプラクティス、全体に適用するガイダンスなどです。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種別に適用できます。TypeScript や Astro など特定の言語、UI component や unit test など特定の作業向けのガイドラインを記載できます。

> [!NOTE]
> IDE で作業する場合、instruction file は Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリレベルの命令と `applyTo` front matter を持つ `*.instructions.md` file の両方を使います。
>
> Copilot は [AGENTS.md や CLAUDE.md など、別の標準形式の instruction file][custom-instructions-support]もサポートしています。

### instruction file を管理するためのベストプラクティス

instruction file の作成に関する詳しい説明はこの演習の範囲外ですが、サンプルプロジェクトのファイルは代表的な方法を示しています。基本的な考え方は次のとおりです。

- `copilot-instructions.md` は、開発中のプロジェクトの説明、構造、全体に適用するコーディング標準など、プロジェクトレベルのガイダンスに集中させます。
- `*.instructions.md` は、unit test、Astro component、データレイヤーなどのファイル種別や、特定のタスクに関する具体的な命令に使います。
- 自然な言葉で、明確なガイダンスと、コードの望ましい例・望ましくない例を示します。

instruction file の作成にも AI の利用にも、唯一の方法はありません。試しながら、自分のプロジェクトに合う方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、充実した instruction file を用意することをお勧めします。このプロジェクトには、[UI の更新][ui-instructions]や [Astro][astro-instructions] など、さまざまな作業向けのファイルがあります。
>
> Copilot に instruction file を生成してもらうこともできます。手順は利用する環境によって異なります（たとえば VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init`）。必要に応じて、各環境のレッスンで説明します。
>
> テンプレートや出発点を探している場合は、instruction file、カスタムエージェントなどを集めた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム命令を確認する

このリポジトリに含まれる instruction file を読んでみましょう。中核となる `copilot-instructions.md` と、さまざまな作業向けの `*.instructions.md` file があります。エディターまたは GitHub Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要に加えて、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の **GitHub Actions Workflows** のガイダンスにも注目してください。これらの内容は Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` folder を開いて内容を確認します。Astro file、Drizzle データレイヤー、test などの instruction が含まれています。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` field を確認します。この glob はリポジトリルートからの相対パスで、instruction の適用対象を指定します。この例では、`**/*.test.ts` に一致する TypeScript test file が対象です。
5. このプロジェクトで unit test を作成する際の命令を確認します。
6. `.github/instructions/drizzle.instructions.md` を開いて末尾まで読みます。`unit-tests.instructions.md` などの別の instruction file や、プロジェクト内の file へのリンクがあります。大きな instruction を小さな再利用可能な file に分け、コード生成の例を示す方法を確認できます。記載されたパスは、リポジトリルートではなく instruction file からの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内のドキュメント化はまだ必須ではありません。次の手順で、TSDoc の doc comment とファイルコメントヘッダーの規則を追加します。

## リポジトリ全体の標準を追加する

次は、コード内ドキュメントを TSDoc の doc comment とファイルコメントヘッダーで記述するルールを追加します。後続の演習で issue を割り当てると、cloud agent がこの命令に従います。

編集の前に、作業用の branch を作成します。cloud agent は issue の対象 branch から命令を読み込みますが、変更を整理して commit するためにも branch を使います。

1. Codespace のターミナルで、新しい branch を作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

`.github/copilot-instructions.md` は Copilot にプロジェクトレベルの情報を渡す file です。コーディング標準を追加して、コード提案の質を高めましょう。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. **Code formatting requirements** セクションを見つけます。27 行目付近にあります。プロジェクトのコーディング標準が記載されていますが、コード内ドキュメントのルールはまだありません。これが、生成された helper に doc comment がなかった理由です。
3. 既存の標準の直後に、次の Markdown 行を追加し、ファイルコメントヘッダーと TSDoc doc comment を指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで見たように、instruction file はリポジトリ全体のガイダンス用（`.github/copilot-instructions.md`）にも、特定の言語、ファイル種別、タスク用の `*.instructions.md` にもできます。doc comment の規則のようなプロジェクト全体の標準は、リポジトリレベルの file に記載します。

## 命令を commit、push、マージする

cloud agent は、issue の対象 branch にある instruction file を読み込みます。次の演習で issue を Copilot に割り当てるとき、cloud agent は `main` から branch を作成します。そのため、命令を使わせるには、変更を `main` に取り込む必要があります。

1. 変更を stage して commit します。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. branch を push します。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` に向けたプルリクエストを作成してマージします。次の演習で cloud agent が issue に取り組むとき、この命令を読み込めるようになります。

> [!TIP]
> このワークショップで `main` に直接作業したい場合は、branch の作成を省略して `main` に直接 commit できます。ここでは実際のプロジェクトに近い手順を紹介しています。

## まとめと次のステップ

このプロジェクトの instruction file から Copilot がコンテキストを取得する方法を確認し、`.github/copilot-instructions.md` にリポジトリ全体の標準を追加しました。後続の演習では、cloud agent が作成するプルリクエストで、この標準が適用される様子を確認します。

次は、[Copilot cloud agent に最初の issue を割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズに使用する instruction file][instruction-files]
- [カスタム命令を作成するためのベストプラクティス][instructions-best-practices]
- [Copilot 向けのカスタム命令を改善する 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
