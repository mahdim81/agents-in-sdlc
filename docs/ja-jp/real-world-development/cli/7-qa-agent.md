---
title: "レッスン 7 - QA agent を作成して使用する"
description: "issue の要件、quality-checks skill、Playwright MCP を組み合わせる QA カスタムエージェントを作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

`quality-checks` skill で自動チェックを実行し、Playwright MCP でブラウザーからフィルタリング機能を確認しました。次はそれらを、明確な QA プロセスを持つカスタムエージェントにまとめます。

このレッスンでは、次のことを行います。

- カスタムエージェントが instruction、skill、MCP tool と連携する方法を確認します。
- 再利用可能な品質保証 profile を作成して確認します。
- QA agent を選択し、フィルタリング issue に照らし合わせて報告を確認します。

## シナリオ

Tailspin Toys は、プルリクエスト (PR) を作成する前に、要件、コード品質、自動チェック、test coverage、ブラウザーでの動作を一貫してレビューしたいと考えています。カスタムエージェントを使うと、QA プロセスを調整し、再利用可能な報告を作成できます。

## カスタムエージェントとは

カスタムエージェントは、Markdown profile で定義する Copilot の特化版です。profile にはエージェントの目的、命令、利用可能な tool を記述します。このワークショップでは `.github/agents/qa.agent.md` に QA の役割を定義し、Copilot CLI で選択します。

これまでに使ったカスタマイズには、それぞれ異なる役割があります。リポジトリの命令はチームの標準を記述します。`quality-checks` skill は繰り返し実行できるチェックをまとめます。Playwright MCP はブラウザー tool を提供します。QA profile は、それらを使って要件を評価し、結果を報告する方法を Copilot に伝えます。ほかの機能を置き換えるものではなく、別の会話も必要ありません。

## QA profile を作成する

機能の PR を開く前に、Copilot に再利用可能な QA profile を作成してもらいます。profile には、QA が行うチェックと守るべき境界の両方を定義します。

1. Codespace に戻り、フィルタリングの会話が Interactive mode であることを確認します。
2. default agent に新しいカスタムエージェントの作成を依頼します。

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## profile を確認する

新しい agent を使う前に、Copilot が意図した QA の流れと制約を設定できたか確認します。これにより、検証だけを行いたいのに agent が機能を変更する、といった問題を防げます。

1. `/diff` を入力し、`.github/agents/qa.agent.md` を開きます。
2. frontmatter を読みます。`description` は必須です。`name` は省略できますが、表示名として設定するとわかりやすくなります。
3. profile の命令を読み、QA が要件から始め、リポジトリの命令に従い、`quality-checks` skill と Playwright MCP を使うことを確認します。
4. QA が根拠を示し、実装コードを変更する前に確認を求め、変更の commit や PR の作成を行わないことを確認します。
5. 必要な役割や制約が欠けている場合は、続行する前に default agent に修正を依頼します。

## issue に対して QA を実行する

Copilot CLI は会話の開始時に project agent を読み込みます。profile を作成したあと同じフィルタリングの会話を再開し、QA を選択して、issue と計画の内容を使えるようにします。

1. 次の prompt で agent を有効にします。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 作成したばかりの agent は、利用可能な agent の一覧にまだ表示されない場合があります。次の command で有効にできます。

2. 次の prompt で QA agent に機能をレビューするよう依頼します。

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA agent が作業を開始します。
4. 完了したら、報告内容を確認します。

## まとめと次のステップ

再利用可能な専門的役割をワークフローに追加し、その成果をレビューしました。このレッスンでは、カスタムエージェントと instruction、skill、MCP tool の連携を確認し、再利用可能な品質保証 profile を作成・確認して、QA agent の報告をフィルタリング issue と照合しました。

実装、skill の更新、QA profile、test、検証レポートが揃いました。次はそれらを[機能の PR にまとめ、Agent Merge を使います][next-lesson]。

## リソース

- [Copilot CLI 用カスタムエージェントを作成する][create-agents]
- [カスタムエージェントの設定][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
