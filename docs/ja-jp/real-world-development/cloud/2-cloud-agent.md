---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に悩んでいない組織は、ほとんどありません。未解決のセキュリティ問題、更新が必要なレガシー コード、実装する時間がなくバックログに残った機能要望などがあります。GitHub Copilot cloud agent は、コードの更新や機能追加などを自律的に実行できます。作業が終わると、人間がレビューできるドラフト PR を作成します。面倒な作業を任せて開発を加速し、開発者がより大きな課題に集中できるようにします。

このレッスンでは、コード生成環境のカスタマイズ、安全な操作、範囲を明確にした Issue の重要性、Copilot への Issue の割り当てを確認します。

## シナリオ

Tailspin Toys には解消したい技術的負債があります。最初のサイトを作成した請負業者は、ドキュメントを十分に整備しませんでした。まず、アプリケーションのエクスポート関数に TSDoc ドキュメント コメントを追加します。

デザイン チームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリに属する関連ゲームを表示し、閲覧を続けられるようにします。洗練された実装ではなく、UX の受け入れテストに使える機能が必要です。現在はブロッカーですが、優先度の高い Issue がほかにもあります。

どちらも優先順位が下がりやすいタスクの例です。cloud agent に非同期で任せれば、開発者は別の作業に集中し、後から結果をレビューできます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドでタスクを実行できます。[GitHub Issue を Copilot に割り当てる][assign-issue]方法もあります。割り当てると、Copilot は進捗を追跡するドラフト プルリクエストを作成し、環境を準備して作業を始めます。実行中または完了後にセッションを詳しく確認できます。提案された解決策のレビュー準備ができると、プルリクエストで通知されます。

## 範囲を明確にした指示の重要性

GitHub Copilot に魔法はありません。考える手間を省けるわけではありません。一見単純な操作でも、詳細を確認すると複雑なことがあります。[cloud agent に依頼するタスクの範囲][cloud-agent-best-practices]を慎重に定めてください。AI ペア プログラマーとして、段階的に進め、学び、試しながら調整します。生成 AI を使っても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習で、カスタム指示と Copilot への影響を確認しました。まだ `.github/copilot-instructions.md` を見ていない場合は、cloud agent に作業を割り当てる前に、リポジトリに含まれる指示ファイルを読み取り専用で確認してください。後でプルリクエストをレビューするとき、指示の影響を確認できます。

- `.github/copilot-instructions.md` の **Code standards** セクションで、TypeScript の規約と TSDoc コメントの要件を確認します。
- `.github/instructions/unit-tests.instructions.md` の `applyTo` front matter が `**/*.test.ts` を対象にしていることを確認します。

次のセクションで `Code lacks documentation` Issue を割り当てたら、プルリクエストに TSDoc、TypeScript 規約、コメント ヘッダーが反映されているか確認します。後のレッスンで PR をレビューするときにも確認します。

## Copilot cloud agent 用の開発環境を設定する

コードを作成するには、通常、環境の準備やセットアップ スクリプトの実行が必要です。ソフトウェア エンジニアと同様にタスクを実行する Copilot に割り当てる場合も同じです。

Cloud agent は [GitHub Actions][github-actions] を使って作業環境を構成します。`.github/workflows/copilot-setup-steps.yml` に[特別なセットアップ ワークフロー][setup-workflow]を作成すると、必要な開発ツールと依存関係を利用できるようになります。このワークショップでは、Node.js、プロジェクトの依存関係、end-to-end テスト用ブラウザー、単一 Astro アプリのためにマイグレーションとシードを済ませた SQLite データベースを使えるよう、事前構成されています。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ手順をテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 手順に必要な最小限の権限を設定します。Copilot には操作用の独自のトークンが付与されます。
    permissions:
      # 依存関係のインストールなど、セットアップ手順でリポジトリをクローンする場合は `contents: read` 権限が必要です。手順でクローンしない場合は、完了後に Copilot が自動的にクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js（現在、アプリ全体は Astro + Drizzle/libSQL です）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # ローカル SQLite データベースをマイグレーションしてシードし、ビルドとテストでデータを利用できるようにします。
      - name: Set up the database
        run: npm run db:setup
```

通常の GitHub ワークフローと同様ですが、次の点に注目してください。

- `copilot-setup-steps` という単一のジョブがあり、Copilot がプルリクエストの作業を開始する前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーを使うと、リポジトリの **Actions** タブから手動でワークフローを実行できます。Copilot が実行するのを待つ代わりに、ワークフローが正常に動作するかテストできます。

## ドキュメントを追加する

多くのプロジェクトでは、情報が古いか、ドキュメントそのものが不足しています。これは生産性を下げ、コードベースの保守や新しい開発者の参加を難しくする技術的負債です。Copilot はドキュメントの作成が得意なため、cloud agent に依頼するのに適したタスクです。後の演習で成果をレビューします。

1. 新しいブラウザー タブで github.com のリポジトリを開きます。
2. **Issues** タブを選択し、**New issue**、**Blank issue** の順に選択します。
3. **Title** に `Code lacks documentation` と入力します。
4. **Description** に次の内容を入力します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

5. **Create** を選択して Issue を作成します。
6. 右側で **Assign to Copilot** を選択し、**Assign** を選択します。

    ![Issue に Copilot を割り当てる](../../../_images/shared-assign-copilot.png)

    ![Copilot の割り当て詳細](../../../_images/ex4-assign-copilot-details.png)

7. **Pull Requests** タブを選択します。作成された PR は、たとえば `[WIP]: Code lacks documentation` のようなタイトルになります。表示されない場合は少し待ってからページを更新します。
8. 数分後、Copilot が todo リストを作成したことを確認します。

> [!NOTE]
> Copilot が環境を準備し、ワークフローを実行してプロジェクトを分析し、進め方を決めるため、PR に todo リストが表示されるまで数分かかる場合があります。

9. todo リストと実行予定のタスクを確認します。
10. PR のタイムラインを下にスクロールし、Copilot が Issue の作業を始めたことを確認します。
11. **View session** を選択します。表示が更新されない場合は、ページを更新してください。

    ![Copilot セッションの表示](../../../_images/ex4-view-session.png)

セッションをスクロールし、Copilot がコードを調べて状況を把握し、計画を検討してコードを作成する様子を確認します。非同期処理の間、別のタスクに取り組めます。次はもう 1 つのタスクを cloud agent に割り当て、その間にアプリケーションの機能を追加します。

## ゲーム詳細ページに関連ゲームを追加する

作業を分担すると、開発者は別のタスクに集中できます。デザイン チーム向けの関連ゲーム機能は時間がかからないとしても、その時間をほかの作業に活用できます。cloud agent に依頼します。

1. github.com のリポジトリで **Issues**、**New issue**、**Blank issue** の順に選択します。
2. **Title** に `Show related games on the game details page` と入力します。
3. **Description** に次の内容を入力します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

4. **Create** で Issue を作成し、右側の **Assign to Copilot** を選択してから **Assign** を選択します。

    ![Issue に Copilot を割り当てる](../../../_images/shared-assign-copilot.png)

Issue の最初のコメントに 👀 が表示されたら、Copilot が作業を開始したことを示します。cloud agent はソフトウェア エンジニアと同様に作業するため、完了まで常に監視する必要はありません。完了後にレビューします。次はカスタム エージェントを作成して使用します。

## まとめと次のステップ

[GitHub Copilot cloud agent][copilot-agents] に Issue を割り当てて非同期に処理する方法を学びました。cloud agent は技術的負債の解消、新機能の作成、フレームワーク間のコード移行などに活用できます。コード生成環境のカスタマイズ、安全な操作、範囲の明確な Issue、Issue の割り当てについて確認しました。

cloud agent がバックグラウンドで作業する間に、次はカスタム エージェントを作成して使用します。[cloud agent は MCP サーバーも使用でき][cloud-agent-mcp]、前のモジュールで扱ったカスタム指示も利用できます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタム エージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
