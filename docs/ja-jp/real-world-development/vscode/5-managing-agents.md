---
title: "演習 5 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタムエージェント][previous-lesson] |
|:--|

GitHub Copilot を agent mode で使うと、codebase の調査、変更の提案、file の編集、command の実行を自律的に行います。VS Code の Copilot Chat では、tool call と file 編集をリアルタイムに確認できます。差分を inline でレビューし、変更ごとに採用または取り消し、editor を離れずに追加 prompt で作業の修正や拡張を依頼できます。

この演習では次のことを行います。

- アクセシビリティ agent の作業をリアルタイムに確認します。
- 提案された file の編集をレビューして採用します。
- session の途中で agent に指示し、ハイコントラストに加えてライトモード切り替えも追加します。

## シナリオ

[演習 4][previous-lesson]で使ったアクセシビリティ用カスタムエージェントは、ハイコントラストモードを実装しています。作業中、デザインチームから追加の依頼がありました。既定のテーマが暗すぎると感じる利用者のため、ライトモードの切り替えも追加します。新しい会話を最初から始めるのではなく、既存の session に指示して作業を拡張します。

## Copilot の進捗を監視する

Copilot Chat view には、agent が調査する file、実行する command、提案する編集など、各手順が表示されます。file の編集は差分と **Keep** / **Undo** control とともに chat に inline 表示されます。

1. 演習 4 で使った Copilot Chat view に戻ります。
2. agent が作業している間、chat をスクロールし、各 tool call を確認します。file の読み取りや編集、実行を求める terminal command が表示されます。
3. agent が file の編集を提案すると、差分が inline に表示されます。
   - **Keep** を選択すると変更を採用します。
   - **Undo** を選択すると変更を取り消し、agent に再度作業してもらいます。
4. chat 上部の **Files changed** indicator を開くと、この session で agent が変更した file 一覧も確認できます。

> [!NOTE]
> tool call が terminal command の実行などの許可を求める場合、agent は一時停止して **Allow** prompt を表示します。実行してよい command だけを許可してください。

5. agent がハイコントラストモードを実装し終えるまで待ちます。最後に変更内容の要約が表示されます。

## ライトモードを追加するよう agent に指示する

ハイコントラストモードができたので、同じ会話でライトモード切り替えも追加します。同じ chat session を続けるため、agent は前の作業、変更した component、採用した style の方法、設定した local storage pattern などのコンテキストを保持しています。

1. Copilot Chat の入力欄に次の追加 prompt を送ります。

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. agent は既存の変更を調べて、ライトモードの提案を始めます。
3. ハイコントラストモードと同じように、新しい編集を確認し、差分ごとに **Keep** または **Undo** を選択します。
4. agent が意図と異なる方向に進んだ場合（たとえば、気に入らない方法で toggle UI をリファクタリングする場合）は、chat 入力欄の隣にある **Stop** button で停止し、追加の説明を送ります。

> [!TIP]
> 進行中の session に指示を送るほうが、最初からやり直すより早く済みます。追加 prompt で調整（「CSS を簡潔にし、selector の重複ではなく CSS variable を使う」）、方向修正（「3 つ目の toggle は追加せず、既存の設定 panel にライトモードを統合する」）、範囲の拡張（「両方の toggle に keyboard shortcut も追加する」）を依頼できます。

## 変更内容をレビューする

commit する前に、agent が変更した内容を確認します。

1. VS Code で **Source Control** view を開きます。
2. 変更された file の一覧を確認します。Astro component、style、関連 test などが更新されているはずです。
3. 変更された file をいくつか開き、差分を確認します。カスタムエージェントのアクセシビリティパターン（ARIA 属性、keyboard navigation、semantic HTML、local storage による設定の維持）が反映されていることを確認します。
4. 内容に問題がなければ、Source Control panel から変更を stage して commit します。次のレッスンで公開します。

## まとめと次のステップ

Copilot Chat の agent mode を使い、進行中の session を監視して指示しました。file 編集を確認して採用または取り消し、コンテキストを維持したまま追加 prompt で作業を拡張しました。

このレッスンでは、agent の作業をリアルタイムに監視し、個々の file 編集を採用・取り消し、session の途中で追加 prompt を使って方向を調整しました。

次のレッスンでは、アクセシビリティ機能をプルリクエストとして公開し、このラボを通じてローカルのカスタムエージェントが作成した変更をレビューします。

## リソース

- [VS Code の Copilot Chat][copilot-chat-vscode]
- [Agent mode の使用][agent-mode]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
