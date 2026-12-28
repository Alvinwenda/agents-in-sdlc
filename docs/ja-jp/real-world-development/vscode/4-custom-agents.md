---
title: "演習 4 - カスタム エージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタム エージェントとは

GitHub Copilot の[カスタム エージェント][custom-agents-concept]を使うと、開発ワークフローの特定タスクや分野に合わせた AI アシスタントを作成できます。リポジトリの `.github/agents` にある Markdown ファイルでエージェントを定義し、焦点を絞った指示、ベスト プラクティス、コーディング パターン、専門知識を提供します。チームの専門知識を、WCAG 準拠を確認するアクセシビリティ エージェント、安全なコーディングを確認するセキュリティ エージェント、一貫したテスト パターンを保つテスト エージェントなどとして再利用できます。

カスタム エージェントはプロジェクト内の `.github/agents`、またはグローバルな `~/.copilot/agents` にある Markdown ファイルで定義します。ファイルには少なくとも `name` と `description` を含む YAML front matter と、エージェントの動作、専門性、指示を定義する Markdown プロンプトが必要です。

### カスタム エージェントと agent skill の比較

どちらも主に Markdown ファイルで定義し、AI に処理の実行方法を伝えます。分かりやすく言うと、**カスタム エージェントは作業者、スキルはツール**です。カスタム エージェントは独自のコンテキスト ウィンドウを持ち、作業の一環としてスキルや他のエージェントを調整できます。この演習のアクセシビリティ エージェントはサイトをガイドラインに沿ってレビューし、プルリクエスト用スキルやテスト管理用スキルを呼び出すこともできます。

> [!NOTE]
> カスタム エージェントの作成方法に唯一の正解はありません。環境やシナリオに合わせてテストと反復を行ってください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚的な能力や好みにかかわらず、すべての人がクラウドファンディング サイトを利用できるように取り組んでいます。現在のダーク テーマはテキストと背景のコントラストが不足し、読みにくいというフィードバックがありました。デザイン チームは、ユーザーが切り替えられる高コントラスト モードを求めています。アクセシビリティは重要なため、カスタム エージェントで機能をすばやく実装します。

この演習では、既存のアクセシビリティ用エージェントを確認し、Copilot Chat で高コントラスト モードを実装します。

## アクセシビリティ用カスタム エージェントを確認する

1. codespace に戻り、ターミナルで `main` からアクセシビリティ作業用のブランチを作成します。演習 3 のフィルター PR とは分けて作業します。

   ```bash
   git checkout main
   git pull
   git checkout -b accessibility-vscode
   ```

2. `.github/agents/accessibility.md` を開き、`name` と `description` を含む YAML front matter を確認します。

> [!CAUTION]
> カスタム エージェントの front matter には `name` と `description` が必須です。

3. アクセシブルな Web サイトの生成に関する責任、アクセシビリティのベスト プラクティス、HTML・CSS・JavaScript の例、よくある落とし穴を確認します。

## Copilot Chat でカスタム エージェントを使う

VS Code の Chat ビューでは、`.github/agents` に定義されたカスタム エージェントを一覧から選び、その指示とツールに沿って会話できます。

> [!TIP]
> **Copilot Chat を開く**
>
> Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めます。

1. Chat ビューのエージェント一覧で **Agent** を選びます。

   ![Chat ビューのエージェント選択を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

2. Chat ビュー下部のエージェント一覧を開きます（既定では **default** が選択されています）。
3. **Accessibility agent** を選択します。
4. 次のプロンプトを送信します。

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chat がコードベースを調べて変更を提案・適用します。各変更はファイル パスと差分を含む形で表示されます。
6. エージェントが変更したファイルに応じて **Files changed** の表示が更新されます。

> [!NOTE]
> Astro コンポーネント、CSS、関連テストなどを実際に変更するため、処理には数分かかる場合があります。次の演習で作業中の変更を確認し、追加の指示を出します。

## まとめと次のステップ

GitHub Copilot のカスタム エージェントについて学び、Copilot Chat の agent mode でアクセシビリティ用エージェントを使いました。次は[実行中の作業を監視して誘導し][next-lesson]、同じセッションにライト モードを追加します。

## リソース

- [カスタム エージェントについて][custom-agents]
- [IDE でカスタム エージェントを作成する][creating-custom-agents-ide]
- [VS Code のカスタム エージェント][custom-agents-vscode]
- [カスタム エージェントの構成][custom-agents-config]
- [awesome-copilot のカスタム エージェント][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP サーバーで機能をテストする][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
