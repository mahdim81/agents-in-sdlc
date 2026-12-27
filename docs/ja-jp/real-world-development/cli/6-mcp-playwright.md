---
title: "レッスン 6 - Playwright MCP で機能を検証する"
description: "Copilot CLI の Playwright MCP を確認または設定して、ブラウザーからフィルタリング機能を検証します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

すでに説明したように、コードを書く以外にも、データや外部サービスを使ったり、Copilot が追加の自動化を利用できるようにしたりする作業があります。ここで MCP server が役立ちます。MCP server を使うと、Copilot CLI に組み込まれている機能を超えて、さらに多くの tool やサービスを利用できます。

このレッスンでは、次のことを行います。

- Model Context Protocol (MCP) と Copilot CLI での利用方法を理解します。
- まだ利用できない場合は Playwright MCP server を追加します。
- agent にブラウザーを操作させ、フィルタリング機能を確認します。

## シナリオ

unit test と end-to-end test は重要ですが、UI の変更を検証するには、実際に UI を操作する必要があります。利用者と同じように Copilot に Web サイトを使わせて変更を自動的に確認し、期待どおりの動作を確かめます。

## Model Context Protocol (MCP) とは

[Model Context Protocol (MCP)][mcp-blog-post] は AI agent が外部 tool やサービスと通信できるようにします。MCP を使うと、AI agent はリアルタイムで外部情報にアクセスし、代わりに操作を実行できます。

AI agent は MCP server を通じて tool や resource にアクセスします。MCP server は agent と外部 tool・サービスの間をつなぎます。既存の API や NPM package などのローカル tool との通信を管理し、agent がアクセスできる tool と resource のセットを提供します。

よく使われている MCP server には、次のものがあります。

- **[GitHub MCP Server][github-mcp]**: GitHub repository を管理する API にアクセスできます。AI agent は repository の作成や更新、issue や pull request の管理などを実行できます。
- **[Playwright MCP Server][playwright-mcp-server]**: Playwright による browser automation を提供します。AI agent が Web page に移動し、form を入力し、button を選択できます。

ほかにも、さまざまな tool や resource を提供する MCP server があります。GitHub は、エコシステム内で MCP を発見し、貢献しやすくするために [MCP registry][mcp-registry] を公開しています。

> [!CAUTION]
> セキュリティの観点では、MCP server を project のほかの依存関係と同様に扱ってください。利用前にソースコードを慎重に確認し、公開元を検証して、セキュリティへの影響を検討します。信頼できる MCP server のみを使い、機密 resource や操作へのアクセスを許可する際は慎重に判断してください。

## Playwright MCP server を追加する

server をまだ設定していない場合は、Copilot が操作できる browser を提供する [Playwright MCP server][playwright-mcp-server] を追加します。

> [!NOTE]
> Copilot CLI に Playwright MCP がすでに設定されている場合は、セットアップ手順を省略して次のセクションに進みます。

1. Codespace に戻ります。
2. Copilot CLI で次の command を入力し、MCP server の追加 dialog を開きます。

   ```plaintext
   /mcp add
   ```

3. name に `playwright` と入力して <kbd>Tab</kbd> を押します。
4. server type が **STDIO** であることを確認し、<kbd>Enter</kbd>、次に <kbd>Tab</kbd> を押します。
5. **Command** dialog に次を貼り付けます。

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. <kbd>Control</kbd>+<kbd>S</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) を押して MCP server を保存します。
7. <kbd>Esc</kbd> を押して MCP dialog を閉じます。

## Playwright で機能を確認するよう Copilot に依頼する

前の手順では、機能が期待どおりに動作することを手動で確認しました。次は Copilot が利用できる Playwright MCP server を使って、同じ確認を行います。

1. 次の prompt を使い、Playwright MCP server で機能を検証するよう Copilot に依頼します。

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> Copilot は通常、自動的に MCP server を見つけるため、prompt で指定する必要はありません。ただし、使用する server がわかっている場合は明記すると、結果がより一貫し、token も節約できます。

2. Copilot が browser で機能を確認する各手順を表示する様子を見ます。
3. 結果を読み、機能が期待どおりに動作していることを確認します。

Copilot は app を起動し、Playwright で Web サイトを操作し、server を停止して結果を報告します。

## まとめと次のステップ

Copilot CLI から Playwright MCP server を使い、実際の browser で機能を確認しました。Model Context Protocol (MCP) と Copilot CLI での利用方法を学び、Playwright MCP server が未設定の場合は追加し、agent に browser を操作させてフィルタリング機能を確認しました。

次は[QA カスタムエージェントを作成][next-lesson]し、skill と browser tool を専門的な役割にまとめます。

## リソース

- [MCP とは何か、なぜ注目されているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [Copilot CLI に MCP server を追加する][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
