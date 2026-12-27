---
title: "演習 3 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

GitHub Copilot の[カスタムエージェント][custom-agents-concept]を使うと、開発ワークフロー内の特定のタスクや分野に特化した AI アシスタントを作成できます。リポジトリの `.github/agents` folder に Markdown file を作成し、作業に役立つ命令、ベストプラクティス、コーディングパターン、分野固有の知識を指定します。チームの専門知識を再利用可能なエージェントとして定義できます。たとえば、[WCAG][wcag] 準拠を確認するアクセシビリティエージェント、安全なコーディングプラクティスに従うセキュリティエージェント、一貫した test pattern を保つテストエージェントなどです。

カスタムエージェントは、プロジェクト内の `.github/agents` folder またはグローバルな `~/.copilot/agents` folder にある Markdown file で定義します。各 file には `name` と `description` を含む YAML frontmatter を記述し、その後にエージェントの動作、専門知識、instruction を定める Markdown prompt を記述します。

### カスタムエージェントと agent skill の違い

カスタムエージェントと [agent skill][agent-skills-concept] は概念的に重なる部分があります。どちらも主に Markdown file で定義し、AI に作業の進め方を伝えます。わかりやすく区別するなら、**カスタムエージェントは作業者、skill はツール**です。

カスタムエージェントは独自のコンテキストウィンドウを持ち、skill やほかのエージェントを組み合わせて作業を進めるように設計されています。このラボでは、アクセシビリティエージェントがアクセシビリティガイドラインに沿ってサイトをレビューし、更新します。その作業の一部として、プルリクエスト用の skill や test を実行・管理する skill などを呼び出す場合があります。

> [!NOTE]
> カスタムエージェントの作成に唯一の正解はありません。AI を使うほかの作業と同様に、環境やシナリオに合わせて試し、改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

このレッスンでは、次のことを確認します。

- カスタムエージェントの定義方法。
- カスタムエージェントへのタスクの割り当て方。

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべてのユーザーがクラウドファンディングプラットフォームを利用できるようにしたいと考えています。最近のフィードバックによると、現在のダークテーマはテキストと背景色のコントラストが不十分で、読みにくいと感じる人がいます。このアクセシビリティの課題に対応するため、デザインチームはユーザーが切り替えられるハイコントラストモードの実装を求めています。

アクセシビリティは重要なので、できるだけ早く実装する必要があります。カスタムエージェントを使って機能を生成します。

## アクセシビリティエージェントを確認する

アクセシビリティ用のカスタムエージェントはすでに用意されています。Copilot をどのように導くか理解するため、内容を確認しましょう。

Codespace に戻り、次の手順でアクセシビリティエージェントの file を確認します。

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` field を含む YAML frontmatter を確認します。

> [!CAUTION]
> カスタムエージェントには、`name` と `description` を含む frontmatter が必要です。

3. 続くセクションを読み、次の内容を確認します。
   - アクセシブルな Web サイトのコードを生成する際の主な役割。
   - アクセシビリティのベストプラクティス。
   - HTML、CSS、JavaScript のコード例。
   - よくある問題や間違い。

## issue を作成して割り当てる

Mission control は、環境内のエージェントを操作する中心的な場所です。Copilot cloud agent にタスクを割り当て、進捗を監視し、方向を変えたり、追加のガイダンスを伝えたりできます。まず、ハイコントラストモードの作成を Copilot に依頼します。

1. リポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して issue 作成画面を開きます。
4. **Blank issue** を選択します。
5. **Title** に `Add high contrast mode to website` と入力します。
6. **Description** に次を入力します。

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

7. **Create** を選択して issue を作成します。
8. 右側で **Assign to Copilot** を選択し、割り当て画面を開きます。
9. カスタムエージェントの一覧から **Accessibility agent** を選択します。

    ![クラウドエージェントの割り当て画面で、カスタムエージェントと Accessibility が選択されているスクリーンショット](../../../_images/ex5-select-custom-agent.png)

10. **Assign** を選択します。
11. Copilot がバックグラウンドで作業を始めます。

## まとめと次のステップ

このレッスンでは、特定のタスクや分野に特化した AI アシスタントである GitHub Copilot の[カスタムエージェント][custom-agents]を確認しました。チームの専門知識や標準を再利用可能なエージェントにまとめると、Copilot が特定の種類の作業を効果的に進められます。

このレッスンでは、次のことを確認しました。

- カスタムエージェントの定義方法。
- カスタムエージェントへのタスクの割り当て方。

Copilot がハイコントラストモードを実装している間に、mission control から[エージェントセッションを監視して方向を調整][next-lesson]しましょう。

## リソース

- [カスタムエージェントについて][custom-agents]
- [organization でカスタムエージェントを利用する準備][org-custom-agents]
- [enterprise でカスタムエージェントを利用する準備][enterprise-custom-agents]

---

| [← 前のレッスン: GitHub Copilot cloud agent][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
