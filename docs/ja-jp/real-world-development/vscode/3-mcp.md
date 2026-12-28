---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: Agent mode][previous-lesson] · [次のレッスン: カスタム エージェント →][next-lesson]

Agent mode でフィルター機能を作成しました。プルリクエストを開く前に、ブラウザーで実際に動作することを確認します。自分でアプリを操作する代わりに、**Playwright MCP サーバー**を接続し、Copilot に実ブラウザーでテストしてもらいます。その後、ブランチを公開して PR を作成します。

この演習では、Model Context Protocol (MCP) と MCP サーバーが Copilot にツールを追加する方法を学び、Playwright MCP サーバーをワークスペースに追加し、ブラウザーで機能をテストして、ブランチを公開し PR を作成します。

## Model Context Protocol (MCP) とは

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) は、AI エージェントが外部のツールやサービスと通信するための仕組みです。MCP を使うと、リソースから最新情報にアクセスしたり、ツールを使ってユーザーに代わる操作を実行したりできます。

![agent mode とコンテキスト、LLM、MCP サーバーや VS Code 拡張機能が提供するツールとの連携を示す図](../../../_images/ex1-mcp-diagram.png)

MCP サーバーは AI エージェントと外部ツールの間を仲介します。既存 API や NPM パッケージなどのローカル ツールと通信し、エージェントが利用できるツールやリソースを提供します。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub リポジトリの管理 API を提供し、リポジトリ、Issue、プルリクエストの操作を可能にします。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright を使ってブラウザーを自動操作し、ページの移動、フォーム入力、ボタン選択などを行います。

ほかにもさまざまな MCP サーバーがあります。GitHub はエコシステムの発見と貢献を促進する [MCP registry](https://github.com/mcp) を提供しています。

> [!CAUTION]
> MCP サーバーは他の依存関係と同じように扱ってください。使用前にソース コードを確認し、発行元を確かめ、セキュリティへの影響を検討してください。信頼できるサーバーだけを使用し、機密リソースや操作へのアクセス許可には注意してください。

## MCP の構成を確認する

`.vscode/mcp.json` は、VS Code ワークスペースで利用できる MCP サーバーを構成します。

1. Codespace で `.vscode/mcp.json` を開きます。
2. すでに `github` サーバーが設定されています。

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

この設定はプロジェクト テンプレートに含まれているため、前の演習で Copilot はバックログの Issue を読み取れました。[リモート GitHub MCP サーバー][remote-github-mcp-server]を使用しているため、ローカルへのインストールは不要です。VS Code は HTTP で接続し、Copilot がツールを初めて使用するときに GitHub で認証します。

## Playwright MCP サーバーを追加する

[Playwright MCP サーバー][playwright-mcp-server]を追加すると、Copilot が制御できるブラウザーを利用できます。

1. `.vscode/mcp.json` で、`github` と並べて `playwright` エントリを追加します。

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

2. ファイルを保存します。

`github` はリモート サーバーですが、`playwright` はローカル サーバーです。VS Code は `npx @playwright/mcp@latest` を実行して起動します。`--headless` は画面を表示せずにブラウザーを動かす指定です。デスクトップ画面のない codespace ではこの設定が必要です。

> [!NOTE]
> Tailspin Toys は end-to-end テストで Playwright を使っているため、通常はブラウザーがすでにインストールされています。ブラウザーがないと Copilot が報告した場合は `npx playwright install chromium` を実行して再試行します。

## サーバーを起動して信頼する

VS Code は MCP サーバーを必要なときに起動します。Copilot がサーバーのツールを初めて使用すると、VS Code はサーバーを起動して、信頼するか確認します。

1. `.vscode/mcp.json` の `playwright` エントリの上にある **Start** を選択します。設定が正しいことを確認するための任意の手順です。
2. サーバーを信頼するか確認されたら、設定を確認して信頼する操作を選択します。

ここで起動しない場合は、次の手順で Copilot がツールを初めて使用するときに、VS Code がサーバーを起動して信頼を確認します。

## フィルター機能をテストする

Playwright MCP サーバーを使うと、Copilot がページを開き、移動し、フィルターを適用して結果を読み取り、確認した内容をまとめられます。サーバーはスクリーンショットではなくページの[アクセシビリティ ツリー][playwright-mcp-server]を使います。エージェントはボタン、リンク、リスト項目などの構造化されたラベル付き要素を読み取るため、機能確認と簡単なアクセシビリティ確認を同時に行えます。

サーバーに接続してアプリを起動した状態で、次のプロンプトを Copilot に送信します。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP サーバーからブラウザーを起動し、各手順を実行して結果を報告します。Issue の受け入れ条件と報告を比較し、問題があれば追加で質問するか、PR を作成する前にコードを修正するよう依頼します。

> [!NOTE]
> テストするにはアプリが `http://localhost:4321` で起動している必要があります。開発サーバーを停止した場合はプロンプトを送る前に再起動します。Playwright MCP サーバーの初回使用時にブラウザーがダウンロードされる場合があります。ブラウザーがないと報告されたら `npx playwright install chromium` を実行して再試行します。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開してプルリクエストを作成する

機能を確認したら、チームにレビューしてもらうために PR を作成します。まず `filtering-vscode` ブランチを公開します。

1. Codespace の **Source Control** パネルで Copilot の変更を確認します。
2. **+** アイコンを選択して変更をステージします。
3. **Sparkle** ボタンでコミット メッセージを生成します。

   ![変更を示す Source Control パネルのスクリーンショット](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択してブランチをリポジトリにプッシュします。

## プルリクエストを作成する

github.com や GitHub CLI など、複数の方法で PR を作成できます。ここでは GitHub ツールに接続済みの Copilot に作成を依頼します。

1. Copilot Chat で **New Chat** を選択して新しいセッションを開始します。
2. エージェント一覧で **Agent** を選び、GitHub ツールを利用できるようにします。
3. 次のプロンプトで、カテゴリと発行元によるフィルターの Issue を探し、現在のブランチから関連付け済みの PR を作成するよう依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 必要に応じて **Continue** を選び、情報の取得や操作を許可します。GitHub ツールの初回使用時は GitHub の認証を求められる場合があります。
5. Copilot が Issue を探して PR を作成したことを確認します。
6. Copilot が示したリンクから PR を確認します。**まだマージしないでください。**

## まとめと次のステップ

MCP について学び、Playwright MCP サーバーを追加して、ブラウザーで機能を手動テストし、ブランチを公開して PR を作成しました。MCP サーバーで機能をテストしました。次は[カスタム エージェントを作成して][next-lesson]、アクセシビリティ レビューなどの作業を効率化します。

## リソース

- [MCP とは何か、なぜ話題なのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP サーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
