---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

これまでの演習では、ユーザー体験の改善や機能追加を目的とする 3 つのタスクを GitHub Copilot cloud agent に依頼しました。cloud agent は非同期かつ自律的に動作しますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクは、GitHub.com の[エージェントページ][agents-page]など、さまざまなツールで管理できます。この mission control では、open pull request (PR) があるすべてのエージェントタスクを確認できます。実行された操作を確認し、進行中のセッションに追加の指示を送ることもできます。

このレッスンでは次のことを行います。

- エージェントページを開き、cloud agent のタスクを監視します。
- 進行中のセッションに指示を送り、追加機能を依頼します。

## シナリオ

ハイコントラストモードを作成するようエージェントに依頼したあと、チームはライトモードも追加するよい機会だと考えました。サイトのスタイルと切り替え機能を更新しているため、ライトモードも含めるのが自然です。エージェントに指示を送り、ハイコントラストモードに加えてライトモードも実装してもらいます。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの状態を確認しましょう。

1. [Copilot agents ページ](https://github.com/copilot/agents)を開きます。
2. メイン領域と左側の一覧に、Copilot に割り当てた次のようなタスクが表示されます。
   - コードベースのドキュメントを更新する。
   - ゲームを変更するための API を生成する。
   - Web サイトにハイコントラストモードを追加する。
3. 実行中のタスクを選択し、Copilot が行った作業を確認します。次のような内容が表示されます。
   - リポジトリからコードを checkout する。
   - Copilot の作業環境を作成する。
   - MCP server を設定する。
   - タスクを完了するための各種手順を実行する。

> [!NOTE]
> 表示される手順は、Copilot の作業状況と採用した方法によって異なります。

4. 右側に表示されるプルリクエスト (PR) のペインも確認してください。PR と変更された file を確認し、進捗を監視できます。

## cloud agent に指示を送る

進行中のタスクを確認できたので、cloud agent がハイコントラストモードを実装している間に、ライトモードの切り替えも追加するよう依頼します。

1. ハイコントラストモードを追加するセッションを選択します。正確なタイトルは Copilot が付けた名前や作業状況によって異なります。

    ![Mission control に表示されるアクセシビリティセッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業が始まったことを示すメッセージが表示されるまで、数分間セッションを確認します。
3. **Steer active session while Copilot is working** ダイアログに次の prompt を入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Copilot agents ページの cloud agent task と、Steer active session while Copilot is working ダイアログを示すスクリーンショット](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押して prompt を送信します。
5. Copilot が prompt を受け取り、作業に追加することを確認します。

## Copilot の作業を待つ

Copilot は更新されたタスクに取り組み始めます。メッセージを送信した時点で作業中だった手順が終わると、新しい依頼を作業の流れに反映します。

完了まで数分かかります。ここまでに学んだことを振り返りましょう。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent のタスクを監視して案内する中心的な場所である Copilot agents ページを確認しました。ここで実行中・完了済みのタスクを追跡し、作業内容を確認し、進行中のタスクのスコープや指示を調整できます。

このレッスンでは、mission control とエージェントページを使ったタスクの監視、および追加機能を依頼するための進行中セッションへの指示を確認しました。

Copilot がアクセシビリティ機能を実装している間に、次は Copilot が作成した[プルリクエストを反復して改善][next-lesson]します。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
