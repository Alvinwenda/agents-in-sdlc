---
title: "演習 2 - Copilot Agent Mode で機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

小さなアプリケーション変更でも、通常は複数のファイルを更新し、テストを実行する必要があります。必要なファイルを探して変更し、テストを実行し、問題をデバッグして、見落としたファイルを直す、という作業を繰り返すことがあります。Copilot Agent Mode は IDE 内でより自律的に動作し、プロジェクトを調べ、複数のファイルを更新し、テストなどのタスクを実行して、見つかった問題を修正します。このレッスンでは、Agent Mode でサイトに機能を追加します。

> [!NOTE]
> 名前は似ていますが、agent mode と cloud agent は異なる用途です。Agent mode は IDE 内で対話しながら短いフィードバック サイクルで作業します。Cloud agent は Issue とプルリクエストを通じてやり取りし、チーム メンバーのように非同期で作業します。

この演習では、Agent Mode がプロジェクトを調べて関連ファイルを見つけ、UI とデータ層にまたがる機能を実装する方法、および生成された変更とテストをマージ前にレビューする方法を学びます。

## シナリオ

ゲーム一覧が増えてきたため、カテゴリと発行元で絞り込めるようにします。前の演習で発行元ヘルパーを追加しました。今回は Copilot Agent Mode で残りのデータ層、UI、テストを実装します。

## Tailspin Toys の Web サイトを実行する

変更前にサイトを確認します。Tailspin Toys は、開発者をテーマにしたボードゲームのクラウドファンディング サイトです。単一の Astro アプリで、ビルド時に静的 HTML を生成します。ページは frontmatter から Drizzle ORM を通じてローカル SQLite データベースを直接検索します。独立したバックエンド API やクライアント UI フレームワークはありません。再利用可能なデータ アクセス ヘルパーは `src/lib/` に置き、対話機能には標準 DOM API を使う小さな Astro `<script>` を使います。

### Web サイトを起動する

1. 前の演習後の `main` ブランチに戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) で Codespace のターミナルを開きます。
3. フィルター作業用のブランチを作成します。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドで Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーの準備ができると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くかどうか尋ねるダイアログが表示された場合は、**x** を選択して閉じます。

5. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、ターミナルの `http://localhost:4321` を選択します。

> [!NOTE]
> Codespace のターミナルで localhost の URL を選択すると、自動的に `https://<your-codespace-name>-4321.app.github.dev/` に転送されます。これは Web サーバーをホストする Codespace へのプライベート トンネルです。

### Web サイトを確認する

Web サイトを起動したら、機能を確認します。主な機能は次のとおりです。

- **ホームページ**: タイトル、画像、説明を含むボードゲームの一覧を表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、発行元、カテゴリなどの詳細を表示します。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> Copilot Chat パネルで **New Chat** を選び、新しい会話を開始します。

テンプレートからプロジェクトを作成すると、Issue のバックログも自動的に用意されます。

1. Chat ビューのエージェント一覧から **Agent** を選びます。Agent は複数のファイルの変更を計画して実行し、ターミナル コマンドやツールも使えます。
2. 利用可能なモデルから **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> ここに記載されたモデルは、ワークショップ作成時に使用したモデルです。特定のモデルを推奨するものではありません。LLM は確率的に動作するため、提案は異なることがあります。

> [!NOTE]
> 確率的な動作により Copilot が別の MCP コマンドを使う場合がありますが、タスクを完了できるはずです。

3. 次のプロンプトを送信し、Issue のバックログを確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Issue 一覧を表示するコマンドの実行を求められたら **Continue** を選択します。
5. 優先順位を付けた一覧を確認します。

## 指示ファイルを確認する

コード生成を始める前に、`.github/instructions/ui.instructions.md` のガイダンスを確認します。

1. Codespace で `.github/instructions/ui.instructions.md` を開きます。
2. 機能追加の進め方に関する全体的なガイダンスを確認します。アーキテクチャの概要、コンポーネント設計・テスト可能性・アクセシビリティの原則、次のファイル形式に関する指示へのリンクがあります。
   - Astro
   - Tailwind CSS
   - Drizzle

> [!TIP]
> 指示ファイルから、他の指示ファイルやプロジェクト内のファイルを参照できます。パスは指示ファイルを基準とします。これにより指示を再利用できる小さな単位に分け、例やテンプレートを共有できます。

## フィルター機能を実装する

フィルター機能には、`src/lib/` のデータ層ロジック、フィルター動作のテスト、ゲーム一覧ページの UI が必要です。マージ前にテストを実行して成功させます。

1. Copilot Chat で現在の会話を続けるか、**New Chat** を選択します。
2. **Add Context**、**Instructions**、**ui** の順に選び、UI 指示ファイルを追加します。

   ![UI 指示ファイルを選択する例を示すスクリーンショット](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェント一覧で **Agent** が選択されていることを確認します。

   ![Chat ビューのエージェント選択を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. モデルに **Claude Sonnet 4.5** が選択されていることを確認します。
5. 次のプロンプトで、バックログの関連 Issue に基づく実装を依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がデータ層、UI、テストを調べて変更し、テストを実行する様子を確認します。

   ![Copilot がプロジェクト ファイルを調べる様子](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、ファイルの変更、テストの実行など複数のタスクを行います。複雑さによって数分かかる場合があります。作業中はコード エディターに **Keep** と **Undo** が表示されることがあります。Copilot が完了すると、すべての変更に **Keep** または **Undo** が表示されるため、作業中に選択する必要はありません。

7. Copilot に求められたら **Continue** を選択してテストを実行します。

   ![テストの実行を確認する Copilot Chat のダイアログ](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に一時停止したり、テストが失敗したりすることがあります。Copilot はコード生成とテストを繰り返し、エラーがないと判断するまで修正します。

   ![Copilot Agent Mode の完了した Chat セッション](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot やその他の AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを開いているブラウザーに戻り、新機能を試します。
11. 動作とコードを確認したら、Copilot Chat で **Keep** を選択します。

## まとめと次のステップ

Copilot Agent Mode を使って Tailspin Toys の機能を追加しました。Agent Mode が UI とデータ層をまたぐ機能を実装し、プロジェクトを調べて関連ファイルを特定し、複数ファイルを調整できることを確認しました。また、コードベースにマージする前に、Copilot Agent Mode が生成した変更とテストをレビューする方法も学びました。次は[Playwright MCP サーバーで機能をテストし、プルリクエストを作成します][next-lesson]。

### ボーナス演習 — ページネーションを実装する

ゲーム一覧が増えた場合に備え、Copilot にページネーションを実装するよう依頼してみます。既存のベスト プラクティスと指示ファイルに従い、ページ サイズをユーザーが選ぶか固定にするかを決め、必要なコンテキストを含むプロンプトを作成します。必要に応じて反復して改善します。

## リソース

- [Copilot の ask、edit、agent モード: 役割と使い分け][choose-mode]
- [VS Code の agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
