---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプルリクエスト、再利用できるカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使い、Tailspin Toys の一連のワークフローを進めました。

- Codespace を準備し、Copilot CLI をインストールしてプロジェクトを確認し、事前に用意されたフィルタリング issue を見つけました。
- 星評価を追加し、転送ブラウザーで結果を確認して、最初のプルリクエスト (PR) を手動でマージしました。
- フィルタリング issue から始め、Plan mode で進め方を決め、Autopilot mode で実装し、Interactive mode でレビューしました。
- カスタム命令で agent を導き、既存の `quality-checks` skill をカスタマイズし、unit test、lint、型チェックを実行しました。
- Playwright Model Context Protocol (MCP) server を追加し、実際のブラウザーでフィルタリング機能を確認しました。
- 要件、coverage、skill の結果、ブラウザーの根拠を評価する品質保証 (QA) カスタムエージェントを作成して選択しました。
- フィルタリングの変更全体をレビューし、フィルタリング PR で Agent Merge を許可しました。
- コンテキスト、model、session の共有、任意の cloud delegation に slash command を使いました。

## リリースしたもの

このワークショップには 2 つの PR の節目があり、どちらも更新済みの `main` から個別の branch に作成しました。

1. **星評価:** ゲームカードに既存の `starRating` と、評価がない場合の状態を明示して表示します。
2. **フィルタリングと品質確認のワークフロー:** フィルタリングを実装し、instruction を更新して機能に適用し、`quality-checks` の報告形式をカスタマイズして、QA profile と関連 test を追加します。

フィルタリングの計画から PR 作成まで、同じ会話と branch を使いました。ワークショップを簡略化するため、これらの作業を 1 つの PR にまとめました。

## さまざまな検証方法

自動 test、自分で行うブラウザー確認、MCP 経由の Copilot によるブラウザー確認を組み合わせました。`quality-checks` skill は unit test、lint、型チェックを実行して、新しい形式で報告しました。QA はこれらの結果に要件と test coverage のレビューをまとめて PR の確認に使いました。

追加する test は、実際の不足を解決するものであるべきです。QA を実行して test が不要という結果になる場合もあります。マージを承認する前にコードと根拠を確認し、変更後は関連する検証結果を更新してください。

## ベストプラクティス

Copilot に与えるコンテキストと tool が作業の結果を左右します。このワークショップでは、instruction の更新、skill のカスタマイズ、QA profile の作成、MCP server の設定を行いました。これらのカスタマイズは複数の会話で再利用し、チームのニーズに合わせて調整できます。instruction は標準を設定し、skill は繰り返し実行する作業を記述し、カスタムエージェントは専門的な役割を定義し、MCP server は外部 tool に接続します。エージェントの要約だけでなく、実際の変更と tool の結果を確認してください。

タスクに合わせて **mode と model** を選びます。実装前の検討には **Plan**、範囲の小さな変更を対話しながら進めるには **Interactive**、スコープが明確なタスクには **Autopilot** を使います。定型的な編集には高速な model、複雑な作業にはより高性能な model を選びます。

仕組みと同じくらいコンテキストも重要です。何を、なぜ、どのように構築したいのかを明確に説明すると、出力が大きく変わります。

## さらに試す

主なワークフローを一通り確認しました。Copilot CLI には、次のような機能もあります。

- `/review` で code review agent に変更を分析してもらう。
- `/rubber-duck` で問題を話し合い、別の視点を得る。
- `/fleet` で独立したサブタスクを並行して調整する。
- `/worktree` で別のタスクを分離する。
- `/delegate` でタスクを Copilot cloud agent に渡す。

## 次のステップ

ツールの使い方を身につけるには、使い続けるのが一番です。本番コード、趣味のコード、何年も考えていてまだ作っていない小さなアプリなどで活用してください。チームと学びを共有し、チームからも学びましょう。ドキュメントも確認してください。

ターミナルから Tailspin Toys を拡張する場合は、任意の [Foundry Backer Concierge シリーズ][foundry]に進みます。別の環境も比べるには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、[Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI command reference][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI でプルリクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
