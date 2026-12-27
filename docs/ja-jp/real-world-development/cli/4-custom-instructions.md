---
title: "レッスン 4 - カスタム命令で Copilot をガイドする"
description: "リポジトリの命令を確認し、ドキュメント標準を追加して、フィルタリングのコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進める必要があるなら、そのガイダンスを Copilot が利用できるようにします。[instruction file][instruction-files]には、どのコードが必要かだけでなく、どのように構成するかも記載できます。フィルタリングを実装できたので、Copilot が参照した命令を確認し、ドキュメント標準を追加してコードに適用します。

このレッスンでは、次のことを行います。

- リポジトリの命令と、パスに応じた instruction file が agent にどのように伝わるかを確認します。
- コーディング標準に従うよう instruction file を更新します。
- instruction file がコードに与える影響を確認します。

## シナリオ

Tailspin Toys には開発プラクティスに関するガイドラインと要件があります。

- コメントには、コードの繰り返しではなく、意図や自明ではない判断を記述します。
- `db/` と `src/lib/` にある export 関数は、`db` 引数を注入する場合はその内容も含め、目的、パラメーター、戻り値を TSDoc/JSDoc で説明します。
- 再利用可能な Astro component は `Props` の契約を説明し、関連コードが変わったときはコメントも更新します。
- 既存の整形および lint のガイダンスを維持します。

instruction file を使って、これらのプラクティスに沿うための情報を Copilot に伝えます。

## Instruction file

カスタム命令を使うと、コーディングスタイル、要件、設定などのコンテキストを Copilot に伝え、より適切な提案やコードスニペットを生成できるようにします。リポジトリ全体に適用する命令と、特定の file 種別やタスクに適用する命令があります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべて**のリクエストで Copilot に渡す単一の instruction file です。多くのリクエストに関係するプロジェクトレベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、特定の言語、file 種別、タスク向けのガイドラインを記載します。

> [!NOTE]
> ほかの instruction 形式への対応は環境によって異なります。特定の形式を使う前に、[カスタム命令の対応状況][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム命令を確認する

starter project には instruction file が用意されています。変更前に内容を確認して、効果を比較できるようにします。

1. Codespace に戻ります。
2. Codespaces editor で（ターミナルではなく）`.github/copilot-instructions.md` を開きます。
3. プロジェクトの概要とコーディングガイダンスを確認します。これらの命令は、このリポジトリで Copilot と行うすべてのやり取りに適用されます。
4. `.github/instructions` folder を開きます。Astro file、Drizzle データレイヤー、test などの命令があります。
5. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` field を確認します。ここで instruction の適用対象となる file を glob で指定します。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの instruction file やプロジェクト内の file へのリンクを確認します。大きな命令を小さく再利用しやすい file に分け、Copilot に例を示せます。

## チームのガイダンスに合わせて instruction file を更新する

既存の file はよい出発点ですが、追加すべき規則があります。`copilot-instructions.md` を変更して、新しい TypeScript に TSDoc comment が追加されるようにします。

1. `.github/copilot-instructions.md` で **Code formatting guidance** セクション（35 行目付近）を探します。
2. 最後の箇条書きに、次を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

変更は自動的に保存されます。

## 更新したガイダンスを使う

Copilot CLI は会話開始時にリポジトリの命令を読み込みます。更新した命令を読み込みつつ機能のコンテキストを維持するため、終了してフィルタリングの会話を再開します。

1. フィルタリングの会話が開いている場合は `/exit` を入力します。Copilot CLI は会話を自動的に保存します。
2. `game-filters-cli` branch のリポジトリルートで、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   選択を求められたら、フィルタリングの会話を選択し、`game-filters-cli` branch が checkout されていることを確認します。
3. Copilot に、更新したガイダンスを適用するよう依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力し、変更された TypeScript file を確認します。新たに生成された TSDoc comment がコードを正確に説明していることを確認します。

## まとめと次のステップ

Copilot が instruction file からコンテキストを取得する方法を確認し、新しい標準をフィルタリング機能に適用しました。次は、再利用可能な `quality-checks` skill をカスタマイズして実行し、lint と test が一貫して実行されるようにします。

## リソース

- [Copilot CLI 用のカスタム命令を追加する][instruction-files]
- [カスタム命令への対応状況][custom-instructions-support]
- [カスタム命令を作成するためのベストプラクティス][instructions-best-practices]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
