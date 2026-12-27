---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム命令][previous-lesson] |
|:--|

多くの組織が技術的負債に悩んでいます。未解決のセキュリティ問題、更新が必要なレガシーコード、実装する時間がなくバックログに残った機能要望などです。GitHub Copilot cloud agent は、コードの更新や機能追加などのタスクを自律的に実行できます。作業が終わると、人間の開発者がレビューできるように draft PR を作成します。面倒な作業を任せることで、開発プロセスを早め、開発者がより大きな課題に集中できるようになります。

このレッスンでは、Copilot cloud agent を使って次のことを行います。

- コード生成環境をカスタマイズする。
- 操作が安全に行われるようにする。
- issue のスコープを明確にする重要性を理解する。
- issue を Copilot に割り当てる。

## シナリオ

Tailspin Toys には、対応したい技術的負債があります。最初のサイトを作成した委託先はドキュメントを十分に整備しておらず、アプリケーションにはほとんどドキュメントがありません。まず、アプリケーション内のすべての export 関数に TSDoc の doc comment を追加します。

デザインチームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリの別のゲームを表示して、ユーザーが閲覧を続けられるようにします。現時点では完成された実装ではなく、UX の受け入れテストに使えるものを求めています。この作業は現在の阻害要因ですが、優先度がより高い issue もあります。

このような作業は後回しになりやすく、Copilot cloud agent に任せるのに向いています。非同期で作業を進めてもらえば、別の作業に取り組みながら、完了後に結果をレビューできます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同じようにバックグラウンドでタスクを実行できます。たとえば、[GitHub issue を Copilot に割り当てる][start-copilot-sessions]方法があります。割り当てると Copilot は進捗を追跡する draft pull request を作成し、環境を準備してタスクに取り組み始めます。作業中でも完了後でも Copilot のセッションを確認できます。提案された解決策のレビュー準備ができると、プルリクエストで通知されます。

## スコープが明確な命令の重要性

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。一見簡単そうな作業にも複雑さが隠れています。[Copilot cloud agent に依頼するタスクのスコープ][cloud-agent-best-practices]を慎重に決めてください。AI ペアプログラマーとして扱い、段階的に進め、学び、試し、必要に応じて調整します。生成 AI が加わっても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム命令

前の演習では、カスタム命令と Copilot への指示方法を確認しました。カスタム命令の演習をすでに完了していれば、`.github/copilot-instructions.md` が機能しているところを見たはずです。まだの場合は、cloud agent に作業を割り当てる前に、このリポジトリに含まれる instruction file を読み取り専用で確認して、あとでその効果を見つけられるようにしましょう。

GitHub Web UI または起動済みの Codespace で、次の file を開きます。

- `.github/copilot-instructions.md` — **Code standards** セクション、特に TypeScript の規約と TSDoc doc comment の要件を確認します。
- `.github/instructions/unit-tests.instructions.md` — `applyTo` frontmatter が `**/*.test.ts` file に命令を適用することを確認します。

次のセクションで `Code lacks documentation` issue を cloud agent に割り当てるとき、生成されるプルリクエストにこれらの命令がどう反映されるか確認します。後の演習で PR をレビューするときにも取り上げます。

## Copilot cloud agent の開発環境を設定する

コードを作成する際は、必要な開発ツールや依存関係を使えるように環境と setup script を準備します。タスクを割り当てられた Copilot も同様です。

Cloud agent は作業環境に [GitHub Actions][github-actions] を使います。`.github/workflows/copilot-setup-steps.yml` に [setup workflow][setup-workflow] を作成して、作業開始前に実行する手順をカスタマイズできます。これにより、必要な開発ツールや依存関係を利用できるようになります。このラボには、学習を進めやすくするため、必要な設定があらかじめ用意されています。Node.js、プロジェクトの依存関係、end-to-end test 用ブラウザー、単一 Astro アプリ用に migration と seed を済ませた SQLite データベースを準備します。

```yaml
name: "Copilot Setup Steps"

# リポジトリの「Actions」タブからセットアップ手順をテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # *手順に必要な範囲で*最小限の権限を設定します。Copilot の操作には専用のトークンが付与されます。
    permissions:
      # 依存関係のインストールなど、セットアップ手順でリポジトリを clone する場合は `contents: read` 権限が必要です。ここで clone しない場合は、手順の完了後に Copilot が自動的に clone します。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js（アプリ全体は Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # ビルドや test にデータを使えるよう、ローカルの SQLite データベースを migration して seed します。
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub workflow と同様ですが、次の点に注目してください。

- `copilot-setup-steps` という 1 つの job があり、Copilot がプルリクエストの作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` trigger を使うと、リポジトリの **Actions** タブから workflow を手動実行できます。Copilot が実行するまで待たずに、正常に動くかテストできます。

## ドキュメントを追加する

ドキュメントの重要性は広く理解されていますが、古い情報が残っていたり、まったく整備されていなかったりするプロジェクトは少なくありません。こうした技術的負債は見過ごされやすく、生産性を下げ、コードベースの保守や新しい開発者の参加を難しくします。Copilot はドキュメント作成にも役立つため、cloud agent に依頼するのに適した issue です。バックグラウンドで必要なドキュメントを作成してもらい、後の演習で結果をレビューします。

1. 新しいブラウザータブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して issue 作成画面を開きます。
4. **Blank issue** を選択します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次を入力します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択して issue を作成します。
8. 右側の **Assign to Copilot** を選択し、割り当て画面を開きます。

  ![Copilot を issue に割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

  ![Copilot の割り当て詳細](../../../_images/ex4-assign-copilot-details.png)

10. **Pull Requests** タブを選択します。
11. 新しく作成されたプルリクエスト（PR）を開きます。タイトルは `[WIP]: Code lacks documentation` のような形式です。表示されない場合は、少し待ってからブラウザーを更新してください。
12. 数分後、Copilot が todo list を作成します。

> [!NOTE]
> Copilot が PR に todo list を表示するまで、数分かかることがあります。Copilot は先ほどの workflow を実行して環境を準備し、プロジェクトを分析して、問題に取り組む方法を決めています。

13. todo list と、実行する予定の作業を確認します。
14. プルリクエストのタイムラインを下に移動し、Copilot が issue の作業を始めたことを示す更新を確認します。
15. **View session** ボタンを選択します。

  ![Copilot セッションの表示](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された表示が見えるように、ブラウザーを更新する必要がある場合があります。

16. ライブセッションをスクロールしながら、Copilot が問題を解決する様子を確認します。コードを調べて状態を理解し、方針を決めるために立ち止まって考え、コードを作成する過程が表示されます。

完了まで数分かかることがあります。cloud agent の大きな利点は非同期で作業できることです。別の作業を進めるため、もう 1 つのタスクも cloud agent に割り当ててから、アプリケーションに機能を追加しましょう。

## ゲーム詳細ページに関連ゲームを追加する

GitHub Copilot cloud agent を使うと、作業を分けて、エージェントの作業中に自分は別のタスクに取り組めます。デザインチーム向けの関連ゲーム欄は短時間で実装できそうですが、その時間をほかの作業に使えるよう cloud agent に割り当てます。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して作成画面を開きます。
4. 空のテンプレートとして **Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次を入力します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. **Create** を選択して issue を作成します。
8. 右側の **Assign to Copilot** を選択し、割り当て画面を開きます。

  ![Copilot を issue に割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

まもなく、Copilot が対応を始めたことを示す 👀 が issue の最初のコメントに表示されます。

![Copilot が issue に取り組んでいることを目の絵文字で示す](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼にも取り組んでいます。cloud agent は SWE と同じように作業を進めるため、常に監視する必要はありません。完了してからレビューできます。続けて、カスタムエージェントを作成して使う方法を確認しましょう。

## まとめと次のステップ

このレッスンでは [GitHub Copilot cloud agent][copilot-agents] を確認しました。issue を Copilot に割り当てると、非同期に作業を進められます。技術的負債への対応、新機能の作成、別のフレームワークへのコード移行などに利用できます。

このレッスンでは、コード生成環境のカスタマイズ、安全な操作、issue の明確なスコープ、issue の割り当てを確認しました。

cloud agent がバックグラウンドで作業している間に、次はカスタムエージェントを作成して使用します。[Copilot cloud agent は MCP server も使用でき][cloud-agent-mcp]、前のモジュールで扱ったカスタム命令にも対応しています。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent setup workflow のベストプラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
[start-copilot-sessions]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
