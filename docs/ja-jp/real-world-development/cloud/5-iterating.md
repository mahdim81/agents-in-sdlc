---
title: "演習 5: GitHub Copilot の作業を反復して改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー体験の改善と機能追加を目的に GitHub Copilot といくつかのタスクに取り組みました。コードへのドキュメント追加、関連ゲーム機能の実装、ハイコントラストモードとライトモードを含むアクセシビリティ機能を Copilot に依頼しました。コードの変更を確認し、必要に応じて Copilot にフィードバックを伝えて改善してから、チームのレビューを有効にしましょう。

### シナリオ

生成 AI を利用しても、ソフトウェア設計と DevOps の基本は変わりません。生成されたコードをレビューし、通常の DevOps プロセスに沿って進めます。チームにレビューを依頼する前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能に関する GitHub Copilot の提案を確認しましょう。

## GitHub Copilot cloud agent のセキュリティ

Copilot cloud agent は非同期に、監督者なしでタスクを実行するため、安全性を保つための制約があります。

- Copilot はリポジトリへの読み取りアクセス権を持ち、書き込みは作業に使用する branch **のみ**に許可されます。
- Cloud agent は GitHub Actions 内で動作し、作業用の独立した一時環境を作成します。
- GitHub Actions workflow の実行には、人間による承認が必要です。
- MCP server を含め、[外部リソースへのアクセスは既定で制限されています](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)。

## 生成されたドキュメントをレビューする

まず、コードにドキュメントを追加するために GitHub Copilot cloud agent が作成した最初の pull request (PR) をレビューします。GitHub.com の標準的な PR 画面を使用します。

> [!NOTE]
> PR に、GitHub Copilot が firewall によってブロックされたという警告が表示されることがあります。Copilot は外部 MCP server への接続など、外部リソースへのアクセスが既定で制限されているため、これは**想定どおり**です。必要であれば、[Copilot cloud agent の firewall を設定または無効化][agent-firewall]できます。

1. github.com でリポジトリを開きます。
2. **Pull Requests** を選択して PR の一覧を開きます。
3. **Add missing documentation** などのタイトルが付いた PR を開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が含まれます。作業が完了するまで待ってください。数分かかることがあります。

4. 準備ができたら **Files changed** タブを選択し、変更をレビューします。

    ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 新しく追加された TSDoc doc comment などのドキュメントを確認します。具体的な変更内容は状況によって異なります。演習 2 の開始時に確認したカスタム命令に由来する TSDoc doc comment、TypeScript の規約、コメントヘッダーに注目してください。
6. 更新内容に問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. workflow の承認待ちを示す表示を確認します。
8. 承認待ちがある場合は **Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. PR の checks 領域で workflow が実行待ちになります。単一 Astro アプリのプロジェクトチェックが成功することを確認します。完了まで数分かかることがあります。

## GitHub Copilot に変更を依頼する

Copilot との PR 作業は一方通行ではありません。チームメンバーと同じように、PR またはコードへの inline comment で Copilot にメンションして変更を依頼できます。Copilot はコメントを確認し、対応するセッションを開始します。結果は確定的ではないため、必ず同じ結果になる指示文はありません。次のような内容を依頼できます。

- 各コード file の先頭に、役割を簡潔に説明するコメントヘッダーを追加する。
- TypeScript と Astro file に TSDoc doc comment を追加する。
- Astro アプリの構造を説明する README を作成する。

1. 上記の例などを参考に、コードベースに必要な変更を **@copilot** にメンションしてコメントで依頼します。
2. **View Session** を選択し、Copilot が作業する様子を確認します。Copilot は更新用の新しいセッションを開始します。
3. **Back to pull request** を選択すると PR に戻れます。

    ![Back to pull request](../../../_images/ex7-back-to-pr.png)

4. Copilot が作業を完了すると、PR に新しい commit が追加されます。
5. **Files changed** タブを選択して変更をレビューします。

納得できるまで反復できます。問題がなければ、draft PR をレビュー可能な状態にして `main` branch にマージします。

![Convert PR to ready](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する issue に対して Copilot が作成した PR を確認します。

1. GitHub.com でリポジトリを開きます。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** などのタイトルが付いた PR を開きます。
4. **Files changed** タブを選択し、生成されたコードをレビューします。
5. 問題がなければ **Conversation** タブに戻り、下にスクロールします。
6. workflow の承認待ちを示す表示を確認します。
7. 承認待ちがある場合は **Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. PR の checks 領域に workflow が追加されたら、単一 Astro アプリのプロジェクトチェックが成功することを確認します。完了まで数分かかることがあります。
9. **任意:** Codespace でこの branch に切り替えて、関連ゲーム機能を手動でテストできます。Codespace のターミナルを開き、Copilot が作成した branch 名（例: **copilot/fix-8**）に置き換えて次のコマンドを実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

関連ゲーム機能が実装されました。Copilot cloud agent に追加の変更を依頼して、作業を反復できます。たとえば、表示する関連ゲームの数を調整したり、コメントヘッダーと TSDoc doc comment の追加を依頼したりできます（この issue はカスタム命令を更新する**前**に割り当てました）。前と同じように **Conversation** タブでコメントを追加すると、Copilot が確認して新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティ用のカスタムエージェントで実装した機能をレビューします。この PR には、演習 3 で依頼したハイコントラストモードと、演習 4 で mission control から追加依頼したライトモードの両方が含まれるはずです。

1. GitHub.com でリポジトリを開きます。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** などのタイトルが付いた PR を開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が含まれます。完了するまで待ってください。数分かかる場合があります。

4. **Files changed** タブを選択し、生成されたコードをレビューします。
5. 実装を確認するときは、特に次の点を確認します。
   - モードを切り替える UI component。
   - ユーザー設定を維持するための local storage の使用。
   - ハイコントラストモードとライトモードの CSS またはスタイルの変更。
   - アクセシビリティ属性（ARIA label、キーボード操作など）。
   - モード切り替えを管理する JavaScript/TypeScript code。
6. 問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. workflow の承認待ちを示す表示を確認します。
8. 承認待ちがある場合は **Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. PR の checks 領域で workflow が実行され、単一 Astro アプリのプロジェクトチェックが成功することを確認します。完了まで数分かかることがあります。
10. **任意:** Codespace で branch に切り替えてアクセシビリティ機能を手動でテストできます。Codespace のターミナルで、Copilot が作成した branch 名に置き換えて次のコマンドを実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    アプリケーションを起動し、ブラウザーでハイコントラストモードとライトモードの切り替えをテストします。ページを再読み込みしても設定が維持されることを確認してください。

アクセシビリティ用カスタムエージェントは、アクセシビリティのベストプラクティスに沿って Copilot が機能を実装するよう支援しました。改善点があれば、前の PR と同様にコメントで **@copilot** に変更を依頼できます。

## 任意の演習 — 作業を委任し続ける

実際のバックログ項目を cloud agent に任せ、その間に別の作業を進めると、cloud agent の利点を活かせます。いくつかの issue をリポジトリに登録し、Copilot に割り当ててみましょう。たとえば次のような作業があります。

- ゲーム詳細ページに支援者向けの関心フォームを追加する。
- ゲーム一覧ページにページネーションを実装する。
- データアクセス helper に入力検証とエラー処理を追加する。

## まとめ

Cloud agent ハーネスを完了しました。各レッスンで次のことを行いました。

- リポジトリに用意されたカスタム instruction file を確認し、cloud agent の出力への影響を把握しました。
- issue を Copilot cloud agent に割り当て、環境の準備、計画、非同期の作業を確認しました。
- アクセシビリティ用のカスタムエージェントを作成して使い、ハイコントラストモードとライトモードを追加しました。
- Copilot agents ページを mission control として使い、作業中のアクセシビリティセッションを監視して指示しました。
- Copilot が作成した PR をレビューして反復し、変更を依頼して workflow を承認しました。

## レビューと次のステップ

Cloud agent ハーネスはこれで完了です。さらに学びたい場合は、ほかのハーネスにも取り組んでください。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE から Copilot Chat の agent mode と MCP 統合を試します。
- 💻 **[CLI ハーネス](../../cli/)** — Plan と Autopilot mode、agent skill、カスタム QA agent、Playwright MCP、Agent Merge、任意の `/delegate` を使い、レビュー済みの変更をターミナルから 2 件届けます。

自分のリポジトリでも、次のような作業を試してください。

- リファクタリングや test coverage の issue を cloud agent に割り当てる。
- 別の分野向けのカスタムエージェントを作成する。
- 別の技術スタック向けに `copilot-setup-steps.yml` を設定する。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agent について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent setup workflow のベストプラクティス][cloud-agent-best-practices]
- [Copilot cloud agent firewall の設定][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
