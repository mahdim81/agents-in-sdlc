---
title: "演習 2 - Copilot Agent Mode で機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションの簡単な更新でも、通常は複数の file を変更し、test などを実行します。開発者は必要な file を探し、変更し、test を実行して、問題を修正し、見落とした file を調べて、さらに変更を加えます。作業は続いていきます。

このような作業に Copilot Agent Mode を使えます。

Copilot Agent Mode は IDE 内で、より自律的に作業するように設計されています。開発者のように既存のプロジェクト構造を調べ、必要な変更を行い、test などの task を実行し、見つかった間違いを自動的に修正します。Agent Mode を使ってサイトに機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、agent mode と cloud agent は異なる体験向けに作られています。Agent mode は IDE 内で作業し、すばやいフィードバックと対話を可能にします。Cloud agent はチームメンバーのように非同期で作業し、issue とプルリクエストを通じてやり取りします。

この演習では次のことを学びます。

- Copilot Agent Mode がプロジェクトを調べ、関連 file を特定し、複数 file にわたる変更を行う方法。
- Agent Mode が UI とデータレイヤーに新機能を実装する方法。
- Copilot Agent Mode が作成した変更と test を、コードベースにマージする前にレビューする方法。

## シナリオ

ゲームの一覧が増えてきたため、利用者がカテゴリと publisher で絞り込めるようにします。前の演習で publishers helper を追加しました。次は Copilot Agent Mode でデータレイヤー、UI、test の残りを実装します。

## Tailspin Toys の Web サイトを実行する

変更を加える前に、Tailspin Toys の現在の機能を確認します。

この Web サイトは、開発者をテーマにしたボードゲームのクラウドファンディングプラットフォームです。ゲームを一覧表示し、それぞれの詳細を確認できます。単一の Astro app がビルド時に静的 HTML としてページを生成します。ページは frontmatter 内で Drizzle ORM を使ってローカル SQLite データベースを直接照会します。独立した backend API や client-side UI framework はありません。再利用可能なデータアクセス helper は `src/lib/` に置き、操作性は標準 DOM API を使った小規模な Astro `<script>` で追加します。

### Web サイトを起動する

Web サイトを簡単に実行できるよう、単一 Astro dev server を起動する `npm run dev` task が用意されています。GitHub Codespace で次のように実行します。

1. Codespace に戻ります。前の演習を終えた状態では `main` branch にいます。
2. Codespace 内で <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して新しいターミナルを開きます。
3. フィルタリング用の branch を作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次の command で Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro dev server の準備ができると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くよう促す dialog が表示された場合は、**x** を選択して閉じます。

5. ターミナルで <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら Astro server の `http://localhost:4321` を選択して Web サイトを開きます。

> [!NOTE]
> Codespace のターミナルから localhost URL のリンクを選択すると、自動的に `https://<your-codespace-name>-4321.app.github.dev/` に転送されます。これは Web server をホストしている Codespace への private tunnel です。

### Web サイトを確認する

Web サイトが起動したら、機能を確認します。主な機能は次のとおりです。

- **ホームページ**: タイトル、画像、説明とともにボードゲームを一覧表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、publisher、カテゴリなどの詳しい情報が表示されます。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 下の演習を始める前に Codespace に戻り、Copilot Chat panel を開いて **New Chat** を選択します。mode と model は演習によって異なります。必要な場合は各手順で案内します。

サイトは動作していますが、新しい機能を追加して改善します。まずバックログを確認しましょう。テンプレートから project を設定すると、issue のバックログが自動作成されています。GitHub Copilot に内容を表示してもらいます。

1. Chat ビューの agent dropdown で **Agent** を選択します。**Agent** は file を調べて変更を計画・実装し、terminal command と tool を使えます。

   ![Chat ビューの agent picker を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

2. 利用可能な model の一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> このワークショップの作成者が特定の model を推奨しているわけではありません。ワークショップの作成時に Claude Sonnet 4.5 を使ったため、手順にも記載しています。提案をある程度一貫させて体験をよくすることを意図しています。ただし LLM は確率的に動作するため、手順と異なる提案が表示されることがあります。これは正常な動作です。

> [!NOTE]
> LLM の確率的な性質により、Copilot が異なる MCP command を使う場合がありますが、タスクは同様に完了できます。

3. 次の prompt を Copilot に送り、issue のバックログについて質問します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択し、全 issue を一覧表示する command を実行します。
5. 生成された issue の一覧を確認します。

Copilot が利用者にとって有益だと考える順に issue を優先していることを確認します。

## instruction file を確認する

agent にコードを生成してもらう前に、作業のコンテキストを与える instruction file を確認します。サイトに機能を追加する方法を説明する [user interface (UI) instruction file](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md) を使います。

1. Codespace で `.github/instructions/ui.instructions.md` を開きます。
2. 機能を追加するときの全体的なガイダンスを読み、次の内容を確認します。
   - architecture の概要。
   - component 設計、testability、accessibility の原則。
   - Astro、Tailwind CSS、Drizzle などの file 種別ごとの instruction へのリンク。

> [!TIP]
> instruction file からほかの instruction file や project 内の file を参照できます。パスは instruction file からの相対パスです。命令の再利用、複雑な内容の分割、例や template の提示に役立ちます。

## フィルタリング機能を実装する

フィルタリングを完成させるには、少なくとも 3 つの更新が必要です。

- データレイヤー (`src/lib/`) に残りのフィルタリングロジックを追加または調整します。
- フィルタリングの動作を確認する test を追加または更新します。
- ゲーム一覧ページにフィルタリング UI を追加します。

さらに、コードベースにマージする前に test を実行して成功させる必要があります。Copilot Agent Mode にこれらの作業を任せましょう。

1. 現在の Copilot 会話を続けるか、**New Chat** を選択して新しい会話を始めます。
2. **Add Context**、**Instructions**、**ui** の順に選択し、instruction file を追加します。

   ![UI instruction file を選択する例を示すスクリーンショット](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューの agent dropdown で **Agent** が選択されていることを確認します。

   ![Chat ビューの agent picker を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. model が引き続き **Claude Sonnet 4.5** であることを確認します。
5. バックログの関連 issue に基づいて機能を実装するよう、次の prompt を送ります。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot が project を調べ、機能に関係する file を探します。データレイヤー helper、UI、test を見つけ、file を変更して test を実行する様子を確認します。

   ![Copilot が project file を調べている様子を示すスクリーンショット](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot は project の調査、file の変更、test の実行などを行うため、複雑さや codebase に応じて数分かかることがあります。作業中、editor に **Keep** と **Undo** が表示されることがあります。完了するとすべての変更に対する選択肢が表示されるため、作業中に選択する必要はありません。

7. Copilot に確認されたら **Continue** を選択して test を実行します。

   ![Copilot Chat pane で test の実行を確認する dialog のスクリーンショット](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に一時停止したり、test が失敗したりする場合があります。Copilot はタスクを完了して error を検出しなくなるまで、コード生成と test の実行を繰り返します。

   ![Copilot Agent Mode の Chat session が完了した状態を示すスクリーンショット](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot などの AI tool が生成したコードは、必ずレビューしてください。

10. Web サイトを開いているブラウザーに戻り、新機能を試します。
11. 動作とコードのレビューが済んだら、Copilot Chat window で **Keep** を選択します。

## まとめと次のステップ

GitHub Copilot Agent Mode を使って Tailspin Toys の機能を追加しました。Agent Mode が UI とデータレイヤーに機能を実装する方法、project を調べて関連 file を特定し、連携して変更する方法、生成された変更と test をマージ前にレビューする方法を確認しました。

次は [Playwright MCP server で機能をテスト][next-lesson]し、PR を作成します。

### 追加の演習 — ページ分割を実装する

ゲーム一覧が増えた場合に備え、ページ分割を追加できます。この演習で学んだ方法を使い、Copilot に依頼してみましょう。次の点を検討してください。

- 既存の instruction file を使うなど、project のベストプラクティスに従います。
- 利用者に page size を選択させるか、固定にするかなど、ページ分割の方法を検討します。
- 希望する実装に必要なガイダンスを prompt で Copilot に伝えます。
- Copilot に変更を依頼してコンテキストを与えながら、何度かやり取りすることがあります。これは Copilot を使う通常の流れです。

## リソース

- [Copilot の ask、edit、agent mode: それぞれの役割と使い分け][choose-mode]
- [VS Code の agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
