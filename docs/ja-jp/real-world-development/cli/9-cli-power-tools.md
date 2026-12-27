---
title: "レッスン 9 - GitHub Copilot CLI の slash command"
description: "コンテキストの管理、model の選択、session の共有、任意の cloud delegation に slash command を使います。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

多くの CLI tool と同様に、GitHub Copilot CLI には対話に使える slash command が多数用意されています。高度な機能、内部状態の情報、追加の設定オプションを利用できます。これまで `/diff`、`/mcp`、`/skills`、`/agent`、`/pr` などを使いました。ここでは、さらに便利な command を確認します。

このレッスンでは、次のことを行います。

- `/context` と `/compact` を使い、Copilot が会話のコンテキストを管理する方法を確認します。
- `/model` を使い、利用できる model を確認します。
- `/share` で session を export または共有する方法を学びます。
- 並行作業、worktree、cloud agent への委任に使う任意の command を確認します。

## シナリオ

CLI の主なワークフローが完了しました。ここでは、コンテキストの管理、model の切り替え、session の共有、[Copilot cloud agent][about-cloud-agent]への任意の作業委任など、追加機能を確認します。

## Copilot CLI のコンテキストを確認する

大規模または複雑なタスクでは、model の最大コンテキストウィンドウに近づくことがあります。Copilot CLI は必要に応じて会話を自動的に compact します。また、slash command でコンテキストを確認したり、自分で compact したりできます。

1. Codespace に戻り、Copilot CLI が起動していない場合はリポジトリルートから起動します。
2. 次を入力します。

   ```plaintext
   /context
   ```

3. model、現在の token 使用量、system instruction、tool、message、空き領域にコンテキストがどのように配分されているかを確認します。
4. 会話を compact します。

   ```plaintext
   /compact
   ```

5. もう一度 `/context` を入力して結果を比べます。会話が短い場合は、大きな違いが見られないことがあります。

> [!NOTE]
> コンテキストウィンドウが埋まると、Copilot CLI は自動的に compact します。実行タイミングを選びたい場合は `/compact` を使います。関係のないタスクに移るときに会話を新しくするには、`/clear` または `/new` を使います。

## model を選択する

model によって得意な作業が異なり、開発者ごとに好みも異なります。Copilot CLI では、利用できる model を確認して選択できます。

1. 次を入力します。

   ```plaintext
   /model
   ```

2. 利用可能な model と使用状況の情報を確認します。
3. 現在の model を維持するか、別の model を選択するか、<kbd>Esc</kbd> を押して一覧を閉じます。

## session を共有する

チームで協力して学びを共有すると、AI tool の活用方法を改善できます。`/share` は session を Markdown または HTML file に export したり、共有可能なリンクを作成したり、GitHub gist を公開したりできます。

1. `/help` を入力し、インストール済みのバージョンにおける `/share` の選択肢を確認します。
2. session を共有する場合は、用途に合った出力先を選びます。たとえば `/share file` はローカルの Markdown file に export します。
3. export した内容を、誰かに送ったり公開したりする前に確認します。session export に prompt、応答、プロジェクトの詳細が含まれる場合があります。

リンクや gist の公開は任意です。チームが共有するつもりのないリポジトリや会話の内容を公開しないでください。

## 任意: 作業を並行または委任する

ワークショップの主な作業は完了しました。Copilot CLI には、大規模なタスクに役立つ次の command もあります。

- `/fleet` は、独立したサブタスクを subagent に割り当てて並行実行できます。
- `/worktree` は、別のタスク用に独立した Git worktree を作成できます。
- `/delegate` は、タスクを Copilot cloud agent に渡して非同期で進められます。cloud agent はプルリクエストを作成する場合があります。

これらの command は worktree やリモート作業を追加する可能性があるため、任意です。試すときは、新しくスコープを明確にしたタスクから始め、通常のワークフローで結果をレビューしてください。非同期 agent 作業について詳しく知りたい場合は、[cloud agent ワークショップ][cloud-workshop]に進みます。

## まとめと次のステップ

Copilot CLI の slash command を使うと、設定を変更したり、session を共有したり、内部状態を確認したりできます。このレッスンでは `/context` と `/compact` でコンテキストを確認し、`/model` で model を調べ、`/share` による export や共有を学び、並行作業、worktree、cloud agent への委任を行う任意の command を確認しました。

Copilot CLI には、ほかにも多くの slash command があります。次は[ここまでの学びを振り返り][next-lesson]、さらに学ぶための次のステップを確認します。

## リソース

- [Copilot CLI command reference][cli-reference]
- [Copilot CLI のコンテキスト管理][context-management]
- [Copilot cloud agent について][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
