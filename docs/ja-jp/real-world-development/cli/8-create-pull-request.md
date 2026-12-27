---
title: "レッスン 8 - 機能の PR を作成してマージする"
description: "フィルタリング、命令、skill の更新、QA profile、test をまとめてレビューし、PR を作成して Agent Merge を使用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルタリングの実装、instruction の更新、skill の更新、品質保証 (QA) profile、test は、1 つの branch に保存されています。まとめてレビューし、プルリクエストを作成しましょう。星評価のプルリクエスト (PR) は自分でマージしましたが、今回は **Agent Merge** にマージのプロセスを管理してもらいます。

> [!NOTE]
> 通常は機能、instruction の更新、skill の更新、QA agent をそれぞれ別の PR に分けます。このワークショップでは手順を簡略化するため、フィルタリングと品質確認の一連の作業を 1 つの会話と branch で進め、この PR にまとめます。

このレッスンでは次のことを行います。

- Agent Merge と、マージのライフサイクルを自動化する方法を学びます。
- 機能の変更全体と検証の根拠を確認します。
- フィルタリングの PR を作成します。
- レビュー後に Agent Merge を有効にし、PR がマージされたことを確認します。

## シナリオ

フィルタリング機能の開発では、Copilot を使って計画、実装、検証を行いました。Tailspin Toys は、マージの承認を開発者の管理下に置いたまま、残りの PR 作業を自動化したいと考えています。

## Agent Merge について

**Agent Merge** は、プルリクエストをマージ可能にするための残りの作業を自動化します。有効にすると、Copilot は PR をブロックしている問題（失敗した継続的インテグレーション (CI) のチェックやレビューコメントへの対応、必要な rebase など）に取り組みます。その後、リポジトリで許可されていれば GitHub の auto-merge を有効にします。

これまでは自分で **Merge pull request** を選択していました。Agent Merge にその作業を任せることもできます。Agent Merge を有効にする前に、作業をレビューし、マージ可能と判断してください。

## Agent Merge で PR を管理する

コードの作成が終わったら、全体をレビューし、PR を作成して、残りのプロセスを Agent Merge に任せます。

1. Codespace に戻ります。
2. `/agent` を入力して agent dialog を開きます。
3. 選択肢から **Default** を選び、<kbd>Enter</kbd> を押します。
4. `/pr create` command で新しい PR を作成します。
5. `/pr agentmerge` を使って agent merge を有効にします。
6. Copilot は PR の継続的インテグレーションを監視します。すべてのチェックが成功すると、マージを実行します。
7. Copilot から `PR #14 was squash-merged successfully.` のようなメッセージが表示されたことを確認します。

> [!IMPORTANT]
> Agent Merge は、必須の承認、branch protection、merge queue、リポジトリ設定、権限の不足を回避しません。処理がブロックされた場合は報告された理由を確認し、リポジトリの設定で許可されるときは、レビュー済みの PR を手動でマージしてください。

## まとめと次のステップ

コード生成、テストと検証、プルリクエストのプロセスを自動化しました。このレッスンでは Agent Merge を学び、機能の変更全体と検証の根拠を確認し、フィルタリングの PR を作成して、レビュー後に Agent Merge を有効にし、PR のマージを確認しました。

次は[Copilot CLI の便利な slash command][next-lesson]を確認し、コンテキスト、model、session の共有、任意の cloud delegation を学びます。

## リソース

- [Copilot CLI でプルリクエストを管理する][manage-prs]
- [Copilot CLI command reference][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
