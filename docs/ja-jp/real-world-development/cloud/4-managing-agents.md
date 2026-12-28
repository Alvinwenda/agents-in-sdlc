---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

ここまでの演習では、Copilot cloud agent にユーザー エクスペリエンスの向上や機能追加に関する 3 つのタスクを依頼しました。cloud agent は非同期かつ自律的に動作しますが、タスクの進行状況を監視することも重要です。

cloud agent に割り当てたタスクを管理するには、GitHub.com の[agents ページ][agents-page]など、さまざまなツールを利用できます。この mission control では、オープンなプルリクエスト (PR) があるすべてのエージェント タスクを確認できます。実行中のセッションで行われた操作を調べ、作業中のセッションに指示を送って進め方を調整することもできます。

このレッスンでは、次の内容を行います。

- agents ページで cloud agent のタスクを監視します。
- 実行中のセッションに追加機能を依頼して、作業を誘導します。

## シナリオ

エージェントに高コントラスト モードの作成を依頼した後、チームはライト モードも追加したいと考えました。サイトのスタイルと切り替え機能を更新する作業がすでに進んでいるため、この機能も追加するのが適切です。高コントラストに加えてライト モードも作成するよう、エージェントの作業を誘導します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの状況を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)を開きます。
2. メイン ペインと左ペインにあるタスクの一覧を確認します。次のような、Copilot に割り当てたタスクが表示されます。
    - コードベースのドキュメントを更新する
    - ゲームを変更する API を生成する
    - Web サイトに高コントラスト モードを追加する
3. 実行中のタスクを選択し、Copilot が行った操作を確認します。たとえば、次のような操作があります。
    - リポジトリをチェックアウトする
    - Copilot が作業する環境を作成する
    - MCP サーバーをセットアップする
    - 割り当てられたタスクを完了するための各種手順を実行する

> [!NOTE]
> 表示される手順は、Copilot の作業状況と採用したアプローチによって異なります。

4. 右側に表示されるプルリクエスト (PR) ペインも確認します。PR と変更されたファイルを表示して、さらに詳しく監視できます。

## cloud agent を誘導する

現在実行中のタスクを確認したので、高コントラスト モードを作成中の Copilot にライト モードの切り替えも依頼します。

1. 高コントラスト モードを追加しているセッションを選択します。Copilot が付けた名前や作業状況によって、タイトルは異なります。

    ![mission control のアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業を開始したことを示すまで数分間セッションを確認します。以下のようなメッセージが表示されたら、作業が始まっています。
3. **Steer active session while Copilot is working** ダイアログに、次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![agents ページで、作業中の cloud agent セッションを誘導するダイアログを示すスクリーンショット](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業に反映する様子を確認します。

## Copilot の作業を待つ

前と同じように、Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で実行中の手順が完了すると、新しい要望を作業に加えます。

ここでも数分かかるため、これまで学んだ内容を振り返りながら待ちます。

## まとめと次のステップ

このレッスンでは、Copilot cloud agent のタスクを監視して誘導するための中心的な場所である Copilot agents ページを確認しました。mission control では、実行中や完了済みのタスクを追跡し、作業内容を確認して、実行中のタスクに追加の指示を送れます。

次の内容を確認しました。

- mission control と agents ページを使って cloud agent のタスクを監視する
- 実行中のセッションに追加機能を依頼する

Copilot がアクセシビリティ機能の作業を進めている間に、次は Copilot が作成した[プルリクエストを反復して改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタム エージェントについて][custom-agents]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
