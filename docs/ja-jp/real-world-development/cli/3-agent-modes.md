---
title: "レッスン 3 - エージェント モード: Plan と Autopilot"
description: "Plan で進め方を決め、Autopilot で Issue に基づくフィルター機能を構築し、Interactive モードで結果をレビューします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

最初に小さな機能をプロジェクトに追加しましたが、大きな変更にはより堅牢なプロセスが必要です。GitHub Copilot CLI は組織の既存の開発フローに沿って動作し、適切なものを適切な方法で構築できるよう支援します。このレッスンでは、Issue から新機能を作成し、コードの妥当性と機能の動作を確認して、プロジェクトにマージするまでのエージェント主導の開発を始めます。

> [!NOTE]
> 機能開発の間は同じ会話とブランチを使います。通常はファイルの種類ごとにブランチや PR を分けますが、ここでは中心となる概念に集中できるよう簡略化します。

このレッスンでは、GitHub Issue から会話を開始し、Plan モードで要件を定め、Autopilot モードで機能を実装し、コードをレビューして、転送ブラウザーで手動検証します。以降のレッスンでは、リポジトリの指示を更新し、`quality-checks` スキルをカスタマイズし、MCP による検証を追加し、QA エージェントを作成して、機能 PR を作成します。

## シナリオ

Tailspin Toys のカタログが増えているため、訪問者がカテゴリと発行元でゲームを絞り込めるようにします。バックログの Issue に機能の概要はありますが、カテゴリを組み合わせる方法など、実装前に決める必要のある詳細があります。Plan モードで方針を決めてから、範囲を限定した実装を Autopilot に許可します。

## 背景

AI コーディング エージェントを開発フローに導入しても、基本は変わりません。むしろ、基本がさらに重要になります。一般的な開発フローは次のとおりです。

1. 実装内容を説明する Issue から開始します。
2. 実装する内容を計画します。
3. コードを作成してレビューします。
4. テストを実行して検証します。
5. 新機能を手動で検証します。
6. プルリクエスト (PR) を作成します。
7. コードレビューと継続的インテグレーションが成功したら、コードをマージします。

> [!NOTE]
> チームや組織によって詳細は異なりますが、多くの場合は上記の流れを基本にしています。

この標準的な方法に沿うことで、AI が生成したコードが要件を満たし、手書きのコードと同じ検証を受けるようにできます。

## 会話モード

**会話モード**は、エージェントにどの程度の自律性を与えるかを決めます。<kbd>Shift</kbd>+<kbd>Tab</kbd> を押すとモードを切り替えられます。

- **Interactive**: エージェントが変更を提案し、次に進む前にユーザーの入力を待ちます。
- **Plan**: エージェントが最初に計画を作成します。プロジェクト ファイルの編集はできません。
- **Autopilot**: エージェントが自律的にコードを書き、テストを実行して、タスクが完了するまで反復します。

最初に Plan モードで計画をレビューし、その後 Autopilot で実装します。

## Issue から始める

1. Codespace に戻ります。停止している場合は再起動します。
2. 星評価の PR がマージされていることを確認します。
3. ターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押します。
4. `main` を更新し、フィルター機能用のブランチを作成します。

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Copilot CLI を起動します。

   ```bash
   copilot --yolo
   ```

6. <kbd>Tab</kbd> を 2 回押して **Issues** タブを開きます。
7. <kbd>A</kbd> を押してすべての Issue を表示します。
8. 矢印キーで **Allow users to filter games by category and publisher** というタイトルの Issue を選びます。
9. <kbd>C</kbd> を押して Issue をプロンプトに追加し、**Session** タブに戻ります。プロンプトには `#7`（または同様の番号）が含まれます。`#` を使うと、GitHub の Issue や PR をコンテキストに追加できます。

## フィルター機能を計画する

複雑な作業では、実装を始める前に方針を決めます。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Plan モードに切り替え、プロンプトの下に **Plan** と表示されることを確認します。
2. 先ほど追加した Issue の後に、次のプロンプトを入力します。

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot がプロジェクトを調べ、実装方針を決めて計画を作成します。必要に応じて、フィルターの動作に関する質問に回答してください。計画が完成したら <kbd>Control</kbd>+<kbd>E</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) を押して展開し、内容を確認して、希望と異なる箇所があれば修正を依頼します。

## Autopilot を承認する

計画を確認したら、Autopilot で実装します。

1. **Accept plan and build on autopilot (recommended)**、またはインストール済みバージョンで同様の選択肢を選びます。
2. プロンプトの下に **Autopilot** と表示されることを確認します。
3. Copilot が計画に沿ってコードを作成し、テストを実行する様子を確認します。

> [!NOTE]
> 承認するとすぐに実装が始まることがあります。必ず先に計画を確認してください。依存関係の不足やポートの競合が報告された場合は、チェックが完了したと判断する前に環境の問題を解決します。

## 実装をレビューして検証する

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Interactive モードに切り替え、モード表示に **Plan** または **Autopilot** がないことを確認します。
2. `/diff` を実行してフィルター機能とテストを確認します。
3. Issue と計画時に決めた内容に照らして結果を確認します。
4. レビュー後、<kbd>Esc</kbd> を押して差分画面を閉じます。
5. プロジェクトのチェック結果を確認し、失敗があれば修正を依頼します。

## 新機能を試す

1. 次のプロンプトでアプリの起動を依頼します。

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces でポート `4321` が使用可能と表示されたら、**Open in Browser** を選択します。
3. 計画で決めたカテゴリと発行元のフィルター、および組み合わせを試します。
4. リセットと該当結果がない場合の動作が、Issue と決定内容に合っていることを確認します。
5. Codespace に戻り、起動した開発サーバーを停止するよう Copilot に依頼します。

## まとめと次のステップ

会話モードを使い分けて機能を構築し、レビューしました。次は[カスタム指示][next-lesson]で、生成されるコードが記載済みのプラクティスに沿うようにします。

## リソース

- [GitHub Copilot CLI の Autopilot][autopilot]
- [Copilot CLI コマンド リファレンス][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
