---
title: "演習 4 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

GitHub Copilot の[カスタムエージェント][custom-agents-concept]を使うと、開発ワークフロー内の特定のタスクや分野に特化した AI アシスタントを作成できます。リポジトリの `.github/agents` folder 内の Markdown file で agent を定義し、作業に役立つ命令、ベストプラクティス、コーディングパターン、分野固有の知識を Copilot に伝えます。たとえば、[WCAG][wcag] 準拠を確認するアクセシビリティ agent、安全なコーディングを支援するセキュリティ agent、一貫した test pattern を保つテスト agent など、チームの専門知識を再利用可能な agent にできます。

カスタムエージェントは、project 内の `.github/agents` またはグローバルな `~/.copilot/agents` にある Markdown file で定義します。各 file には少なくとも `name` と `description` を含む YAML frontmatter を記述し、その後に agent の動作、専門知識、instruction を指定する Markdown prompt を記述します。

### カスタムエージェントと agent skill の比較

カスタムエージェントと [agent skill][agent-skills-concept] には共通点があります。どちらも主に Markdown file で定義し、AI に作業の方法を伝えます。簡潔に区別すると、**カスタムエージェントは作業者、skill はツール**です。

カスタムエージェントは独自のコンテキストウィンドウを持ち、skill やほかの agent を組み合わせて作業を進めます。このラボでは、アクセシビリティ用カスタムエージェントがサイトをアクセシビリティガイドラインに照らしてレビューし、更新します。その際、pull request 用の skill や test を実行・管理する skill などを呼び出す場合があります。

> [!NOTE]
> カスタムエージェントの作成に唯一の正解はありません。AI を使うほかの作業と同様に、環境やシナリオに合わせて試し、改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべての利用者がクラウドファンディングプラットフォームを使えるようにしたいと考えています。利用者からの最近のフィードバックによると、現在のダークテーマはテキストと背景色のコントラストが不十分で、読みにくい場合があります。この課題に対処するため、デザインチームは利用者が切り替えられるハイコントラストモードの実装を依頼しました。

アクセシビリティは重要なので、カスタムエージェントを使って機能をすばやく生成します。

この演習では次のことを行います。

- 既存のアクセシビリティ用カスタムエージェントを確認します。
- Copilot Chat のアクセシビリティ agent を使って、ハイコントラストモードを実装します。

## アクセシビリティ用カスタムエージェントを確認する

アクセシビリティ用カスタムエージェントはすでに用意されています。Copilot をどのように導くか理解するため、内容を確認しましょう。

Codespace に戻り、アクセシビリティ用のカスタムエージェントを確認します。

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` field がある YAML frontmatter を確認します。

> [!CAUTION]
> カスタムエージェントには `name` と `description` を含む frontmatter が必要です。

3. 続くセクションを読み、次の内容を確認します。
   - アクセシブルな Web サイトのコードを生成するときの主な役割。
   - アクセシビリティのベストプラクティス。
   - HTML、CSS、JavaScript のコード例。
   - よくある問題や間違い。

## Copilot Chat でカスタムエージェントを使う

VS Code では、`.github/agents` に定義したすべてのカスタムエージェントが Copilot Chat view 下部の agent dropdown に表示されます。カスタムエージェントを選択すると、その instruction と tool を使う会話を始められます。

> [!TIP]
> **Copilot Chat を開く**
>
> 下の演習を始める前に Codespace に戻り、Copilot Chat panel を開いて **New Chat** を選択します。mode と model は演習によって異なります。必要な場合は各手順で説明します。

1. Chat view の agent dropdown で **Agent** が選択されていない場合は選択します。

   ![Chat view の agent picker を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

2. Chat view 下部の agent dropdown を選択します（選択中の agent が表示されます。既定値は **default** です）。
3. 利用可能な agent の一覧から **Accessibility agent** を選択します。
4. 次の prompt をアクセシビリティ agent に送信します。

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chat が codebase を調べ、変更を提案して file に適用します。各編集は file path と差分とともに chat に表示されます。
6. agent が変更した file が増えると **Files changed** indicator が更新されます。

> [!NOTE]
> Astro component、CSS、関連 test などを編集するため、作業完了まで数分かかることがあります。

次の演習では、作業中の内容をレビューして追加指示を送ります。

## まとめと次のステップ

このレッスンでは、GitHub Copilot の[カスタムエージェント][custom-agents]を確認しました。カスタムエージェントは特定のタスクや分野に特化した AI アシスタントです。チームの専門知識や標準を再利用可能な agent にまとめ、特定の作業を効果的に進めるよう Copilot を導けます。

このレッスンでは、カスタムエージェントの定義方法と Copilot Chat の agent mode で使用する方法を確認しました。

次は[agent の作業を監視して方向を調整し][next-lesson]、変更を確認しながら同じ session にライトモード切り替えを追加します。

## リソース

- [カスタムエージェントについて][custom-agents]
- [IDE でカスタムエージェントを作成する][creating-custom-agents-ide]
- [VS Code のカスタムエージェント][custom-agents-vscode]
- [カスタムエージェントの設定][custom-agents-config]
- [awesome-copilot のカスタムエージェント][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP server で機能をテストする][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
