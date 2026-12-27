---
title: "演習 3 - Playwright MCP server で機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: Agent mode][previous-lesson] · [次のレッスン: カスタムエージェント →][next-lesson]

agent mode でフィルタリング機能を作成しました。プルリクエストを開く前に、ブラウザーで動作を確認します。自分でアプリを操作する代わりに、**Playwright MCP server** を接続し、Copilot に実際のブラウザーを操作させて機能をテストします。そのあと branch を公開して PR を作成します。

この演習では次のことを行います。

- Model Context Protocol (MCP) と MCP server が新しい tool で Copilot を拡張する方法を学びます。
- Playwright MCP server を workspace に追加します。
- Copilot にブラウザーからフィルタリング機能を手動テストしてもらいます。
- branch を公開して、フィルタリング作業のプルリクエストを作成します。

## Model Context Protocol (MCP) とは

agent mode が editor の外の機能にアクセスできると、より多くの作業を行えます。Copilot がそのために使う仕組みが Model Context Protocol (MCP) です。agent が外部 tool やサービスとやり取りするための標準です。

![agent mode の内部構成と、context、LLM、MCP server や VS Code extension が提供する tool との連携を示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) は AI agent が外部 tool やサービスと通信できるようにします。MCP を使うと、AI agent は外部の情報にリアルタイムでアクセスし（resource を利用）、代わりに操作を実行できます（tool を利用）。

AI agent は MCP server を通じて tool や resource にアクセスします。MCP server は agent と外部 tool・サービス（既存 API や NPM package などのローカル tool）の間をつなぎます。各 MCP server は agent がアクセスできる tool と resource のセットを提供します。

広く使われている MCP server には、次のものがあります。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub repository を管理する API を提供します。新しい repository の作成、既存 repository の更新、issue や pull request の管理などを AI agent が実行できます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright による browser automation を提供します。Web page への移動、form の入力、button の選択などを AI agent が実行できます。

ほかにも多くの MCP server が、さまざまな tool や resource を提供しています。GitHub は、エコシステム内の発見や貢献を促すために [MCP registry](https://github.com/mcp) を公開しています。

> [!CAUTION]
> セキュリティの観点では、MCP server を project のほかの依存関係と同様に扱ってください。利用前にソースコードを確認し、公開元を検証して、セキュリティへの影響を検討します。信頼できる MCP server のみを使い、機密 resource や操作へのアクセスを許可する際は慎重に判断してください。

## MCP の設定を確認する

`.vscode/mcp.json` は、この VS Code workspace で利用できる MCP server を設定します。

1. Codespace で `.vscode/mcp.json` を開きます。
2. すでに設定されている `github` server を確認します。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

`github` entry は project template に含まれているため、前の演習では Copilot が issue のバックログを読み取れました。[remote GitHub MCP server][remote-github-mcp-server]を使うため、ローカルに install する必要はありません。VS Code は HTTP 経由で接続し、Copilot が tool を初めて使うときに GitHub で認証します。

## Playwright MCP server を追加する

2 つ目の server を追加します。[Playwright MCP server][playwright-mcp-server] を使うと Copilot が browser を操作できるため、機能のテストに適しています。

1. `.vscode/mcp.json` で `github` と並べて `playwright` entry を追加します。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. file を保存します。

remote の `github` server と異なり、`playwright` は**ローカル** server です。VS Code は `npx @playwright/mcp@latest` を実行して起動します。`--headless` flag は画面に表示せず browser を動かします。デスクトップ環境がない Codespace ではこの設定が必要です。

> [!NOTE]
> Tailspin Toys project は end-to-end test に Playwright を使うため、browser はすでに install されていることが多いです。あとで Copilot が browser がないと報告した場合は、`npx playwright install chromium` を実行して再試行します。

## server を起動して信頼する

VS Code は MCP server を**必要に応じて起動**します。Copilot が server の tool を初めて使うときに、VS Code が server を起動し、信頼するか確認します。

1. `.vscode/mcp.json` で `playwright` entry の上に表示される **Start** action を選択し、server を起動して設定を確認します。
2. server を信頼するか確認されたら、設定をレビューして信頼することを選択します。

手動で起動する必要はありません。省略した場合は、次の手順で Copilot が tool を必要としたときに VS Code が起動し、信頼するか確認します。

## フィルタリング機能をテストする

[Playwright MCP server][playwright-mcp-server] を使うと、Copilot に実際の browser を操作させられます。自分でアプリを操作する代わりに、agent が page を開き、移動し、filter を適用して結果を読み取り、確認した内容を要約します。会話を離れずに機能を確認できます。

Playwright MCP server は screenshot ではなく、page の [accessibility tree][playwright-mcp-server] を基に動作します。agent は支援技術と同じように、button、link、list item などの構造化されたラベル付き要素を扱います。簡単な機能確認が、アクセシビリティの簡易確認にもなります。

server を接続し、app を起動したら、次の prompt で作成したフィルタリング機能をテストします。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP server を通じて browser を起動し、各手順を実行して結果を報告します。issue の受け入れ条件に照らし合わせ、問題があれば質問したり、PR を作成する前にコード修正を依頼したりします。

> [!NOTE]
> このテストには `http://localhost:4321` で実行中の app が必要です。dev server を停止している場合は、prompt を送る前に再起動します。Copilot が Playwright MCP server を初めて使うときは、browser をダウンロードする場合があります。browser が見つからないという報告があれば、`npx playwright install chromium` を実行して再試行してください。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## branch を公開してプルリクエストを作成する

機能が動作することを確認できたら、チームのレビュー用にプルリクエスト (PR) を作成します。まず `filtering-vscode` branch を公開します。

1. Codespace の **Source Control** panel を開いて、Copilot が行った変更を確認します。
2. **+** icon を選択して変更を stage します。
3. **Sparkle** button で commit message を生成します。

   ![変更内容を表示する Source Control panel のスクリーンショット](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択して branch を repository に push します。

## プルリクエストを作成する

github.com や GitHub command-line interface (CLI) などで PR を作成できます。ここでは GitHub Copilot に issue を検索して、関連付けた PR を作成してもらいます。

1. Copilot Chat panel を開き、**New Chat** を選択して新しい session を始めます。
2. GitHub tool を使えるよう、agent dropdown で **Agent** が選択されていることを確認します。
3. 次の prompt で PR 作成を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 情報の取得や操作を許可する必要があるときは **Continue** を選択します。GitHub tool の初回使用時に認証を求められた場合は、画面の案内に従います。
5. Copilot が issue を検索し、該当するものを見つけて PR を作成することを確認します。
6. Copilot が生成したリンクを選択して PR をレビューします。まだ**マージしないでください**。

## まとめと次のステップ

この演習では、Model Context Protocol (MCP) と MCP server による Copilot の機能拡張を学び、Playwright MCP server を workspace に追加して browser からフィルタリング機能を手動テストし、branch を公開して PR を作成しました。

MCP server を機能のテストに使いました。MCP は Copilot を拡張する方法の 1 つです。次は[カスタムエージェント][next-lesson]を作成し、アクセシビリティレビューなどの作業を効率化します。

## リソース

- [MCP とは何か、なぜ注目されているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP server][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
