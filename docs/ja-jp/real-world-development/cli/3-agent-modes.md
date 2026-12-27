---
title: "レッスン 3 - Agent mode: Plan と Autopilot"
description: "Plan で進め方を合意し、Autopilot で issue からフィルタリング機能を実装して、Interactive mode で結果をレビューします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

最初にプロジェクトへ小さな機能を追加しました。より大きな変更には、しっかりとしたプロセスが必要です。GitHub Copilot CLI は組織の既存の開発フローに沿って、適切なものを適切な方法で構築できるように設計されています。このレッスンから、agent を活用した標準的な開発プロセスをいくつかのレッスンにわたって進めます。issue を基に機能を作り、コードの妥当性と機能の動作を確認し、最後にプロジェクトへマージします。

> [!NOTE]
> 機能開発の間は、同じ会話と branch を使います。通常は作業対象ごとに異なる branch や PR を使いますが、ここでは主な概念に集中するため手順を簡略化します。

このレッスンでは次のことを行います。

- GitHub issue から Copilot の会話を始めます。
- Plan mode で要件を決めます。
- Autopilot mode で機能を実装します。
- コードをレビューします。
- 転送ブラウザーで機能を手動確認します。

機能開発を続ける中で、リポジトリの命令を更新し、既存の `quality-checks` skill をカスタマイズし、MCP による検証を追加して QA agent を作成し、機能の PR を開きます。

## シナリオ

Tailspin Toys のカタログが増えてきたため、利用者がカテゴリと publisher でゲームを絞り込めるようにします。バックログには機能の issue がありますが、カテゴリを組み合わせる方法など、コーディング前に合意が必要な詳細があります。Plan mode で決定し、Autopilot にスコープを限定した実装を許可します。

## 背景

AI コーディング agent を開発フローに加えても、基本は変わりません。むしろ、より重要になります。多くの開発者は次のような流れで作業します。

1. 実装内容を記載した issue から始めます。
2. 実装計画を立てます。
3. コードを作成してレビューします。
4. test を実行してコードを検証します。
5. 新機能を手動で検証します。
6. プルリクエスト (PR) を作成します。
7. コードレビューと継続的インテグレーションが成功したら、コードをマージします。

> [!NOTE]
> チームや組織によって詳細は異なりますが、通常はこの流れを調整したものになります。

この標準的な方法を使うことで、AI が生成したコードが要件を満たし、手作業で書いたコードと同じレビューの過程を通るようにします。

## 会話 mode

**会話 mode** は、agent がどの程度自律的に作業するかを制御します。<kbd>Shift</kbd>+<kbd>Tab</kbd> を押すと mode を切り替えられます。

- **Interactive**: agent と一緒に作業します。agent は変更を提案し、次に進む前に入力を待ちます。
- **Plan**: agent は最初に計画を作成します。この mode では project file の編集はできません。
- **Autopilot**: agent がコードを作成し、test を実行し、タスクが完了するまで反復します。

まず Plan mode で計画を確認し、そのあと Autopilot で実装します。

## issue から開始する

フィルタリングの作業を始める前に、Codespace に戻り、リポジトリとターミナルを準備します。

1. Codespace に戻ります。停止している場合は再起動します。
2. 星評価の PR がマージ済みであることを確認します。
3. ターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押します。
4. `main` を更新し、フィルタリング用 branch を作成します。

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Copilot CLI を起動します。

   ```bash
   copilot --yolo
   ```

6. <kbd>Tab</kbd> を 2 回押して **Issues** タブを開きます。
7. <kbd>A</kbd> を押してすべての issue を表示します。
8. 矢印キーで **Allow users to filter games by category and publisher** というタイトルの issue を選択します。
9. <kbd>C</kbd> を押して issue を prompt に追加し、**Session** タブに戻ります。

prompt の先頭に `#7`（または同様の番号）が表示されます。`#` を使うと、GitHub 上の issue やプルリクエスト (PR) をコンテキストに追加できます。

## フィルタリング機能を計画する

計画を立てることで、機能の実装やタスクを Copilot に依頼する前に、進め方を決められます。複雑な作業では、時間をかけて計画を立てることをお勧めします。Plan mode に切り替えて計画の作成を依頼しましょう。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Plan mode に切り替えます。prompt の下にある mode indicator が **Plan** であることを確認します。
2. 前の手順で追加した issue の参照に続けて、次の prompt を入力します。

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot はプロジェクトを調べて、適切な方法を検討し、計画を作成します。

3. フィルタリング機能の動作について質問された場合は、自分の希望に基づいて回答します。正解は 1 つではありません。
4. 計画ができたら、<kbd>Control</kbd>+<kbd>E</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) を押して展開します。
5. 計画を上から下まで確認します。
6. 決めた内容と異なる部分があれば、Copilot に修正を依頼します。

## Autopilot を承認する

計画を作成してレビューしたら、実装に進みます。Autopilot を使うと、Copilot がタスクの完了を判断するまで反復できます。

1. **Accept plan and build on autopilot (recommended)**、またはインストール済みのバージョンで同様のラベルの選択肢を選びます。
2. prompt の下の mode indicator が **Autopilot** になっていることを確認します。
3. Copilot が計画に沿ってコードを生成し、test を実行する様子を確認します。

> [!NOTE]
> 承認すると、すぐに実装が始まる場合があります。先に計画をレビューしてください。依存関係が不足している、または port が競合していると報告された場合は、チェック完了と判断する前に環境の問題を解決します。

## 実装をレビューして検証する

コードが生成されたら、ほかのコードと同様にマージ前にレビューします。コードを確認し、サイトを起動して動作も確かめましょう。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Interactive mode に切り替えます。mode indicator が **Plan** や **Autopilot** でないことを確認します。
2. `/diff` を入力して、フィルタリングの実装と test を確認します。
3. issue と計画時に決めた内容を照らし合わせます。
4. レビューが済んだら <kbd>Esc</kbd> を押して差分表示を閉じます。
5. project check の出力を確認し、失敗があれば Copilot に修正を依頼します。

## 新機能を試す

コードに問題がないか確認したら、アプリを起動し、前と同じように Codespaces の転送 port からサイトを開きます。

1. Copilot にアプリの起動を依頼します。

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces で port `4321` が利用可能になったら **Open in Browser** を選択します。
3. 計画で決めたカテゴリフィルター、publisher フィルター、その組み合わせを試します。
4. リセットと結果がない場合の動作が、issue と合意内容に一致することを確認します。
5. Codespace に戻り、Copilot に起動した development server を停止するよう依頼します。

## まとめと次のステップ

会話 mode を使い分けて、機能を構築し、レビューしました。このレッスンでは GitHub issue から Copilot の会話を始め、Plan mode で要件を決め、Autopilot mode で実装し、コードをレビューして転送ブラウザーで手動検証しました。

次は[カスタム命令][next-lesson]を使い、コード生成がドキュメント化されたプラクティスに従うようにします。

## リソース

- [GitHub Copilot CLI の Autopilot][autopilot]
- [Copilot CLI command reference][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
