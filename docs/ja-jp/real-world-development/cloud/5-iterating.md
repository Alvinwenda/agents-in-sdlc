---
title: "演習 5: GitHub Copilot の作業を反復して改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このハーネスでは、ユーザー エクスペリエンスの向上や機能追加に関する複数のタスクを GitHub Copilot と進めました。コードへのドキュメント追加、デザイン チーム向けの関連ゲーム機能、高コントラストとライト モードを含むアクセシビリティ機能を依頼しました。生成されたコードを確認し、必要に応じて Copilot にフィードバックを送り、改善します。

### シナリオ

生成 AI を使っても、ソフトウェア設計と DevOps の基本は変わりません。生成コードをレビューし、通常の DevOps プロセスを進めます。チームによるレビューを有効にする前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能について Copilot が提案した内容を確認します。

## セキュリティと GitHub Copilot cloud agent

Copilot cloud agent は非同期かつ自律的にタスクを実行します。安全を保つため、次の制約があります。

- Copilot はリポジトリの読み取り権限を持ち、コード用のブランチに限って書き込みできます。
- Cloud agent は GitHub Actions 内の一時的な専用環境で実行されます。
- GitHub Actions ワークフローは、人間が承認するまで実行できません。
- MCP サーバーを含む外部リソースへのアクセスは、既定で制限されています。[ファイアウォールの構成][agent-firewall]を参照してください。

## 生成されたドキュメントをレビューする

最初に、コードへドキュメントを追加するために Copilot cloud agent が作成したプルリクエスト (PR) を、GitHub.com の通常の PR 画面で確認します。

> [!NOTE]
> PR を開くと、ファイアウォールによって GitHub Copilot がブロックされたという警告が表示されることがあります。外部リソース（外部 MCP サーバーへの呼び出しを含む）へのアクセスは既定で制限されているため、これは想定内です。必要に応じて、[cloud agent のファイアウォールを構成または無効化][agent-firewall]できます。

1. 新しいブラウザー タブで github.com のリポジトリを開きます。
2. **Pull Requests** タブを選択します。
3. **Add missing documentation** などのタイトルが付いた PR を開きます。

> [!NOTE]
> Copilot が作業中の場合、PR のタイトルに **[WIP]** が含まれます。作業が完了するまで待ちます。数分かかる場合があるため、その間に学んだ内容を振り返ってください。

4. PR の準備ができたら **Files changed** タブを選択し、変更をレビューします。

    ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 新しく追加された TSDoc コメントやその他のドキュメントを確認します。具体的な変更は状況によって異なります。演習 2 で確認した指示ファイルに由来する TSDoc、TypeScript の規約、コメント ヘッダーにも注目してください。
6. 内容に問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. ワークフローの承認待ちを示す表示があることを確認します。
8. 承認待ちの場合は **Approve and run workflows** を選択します。

    ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

9. PR のチェック欄にワークフローが登録され、単一 Astro アプリのプロジェクト チェックが成功することを確認します。完了まで数分かかる場合があります。

## GitHub Copilot に変更を依頼する

Copilot とのプルリクエスト作業は一方通行ではありません。チーム メンバーと同様に PR のコメントやコードへのインライン コメントで Copilot にメンションできます。Copilot はコメントを確認し、変更に対応する新しいセッションを開始します。結果は確定的ではないため、決まった依頼文はありません。たとえば、次の更新を依頼できます。

- 各コード ファイルの先頭に、ファイルの役割を説明するコメントを追加する。
- TypeScript と Astro ファイルに TSDoc コメントを追加する。
- Astro アプリの構造を説明する README を作成する。

1. 上記の例などから依頼内容を選び、**@copilot** にメンションしてコメントを追加します。
2. **View Session** を選択し、Copilot が新しいセッションで変更する様子を確認します。
3. **Back to pull request** で PR に戻ります。

    ![プルリクエストに戻る](../../../_images/ex7-back-to-pr.png)

4. 作業完了後、新しいコミットが PR に追加されたことを確認します。
5. **Files changed** タブで更新内容をレビューします。問題がなければ反復を続け、準備ができたらドラフト PR をレビュー可能にして `main` にマージします。

    ![PR をレビュー可能な状態にする](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する Issue に対して Copilot が作成した PR をレビューします。

1. GitHub.com のリポジトリを開きます。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** などのタイトルの PR を選択します。
4. **Files changed** タブで生成されたコードをレビューします。
5. 内容に問題がなければ **Conversation** タブに戻り、下にスクロールします。
6. ワークフローの承認待ちを示す表示があることを確認します。
7. 承認待ちの場合は **Approve and run workflows** を選択します。

    ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

8. PR のチェック欄にワークフローが登録され、単一 Astro アプリのプロジェクト チェックが成功することを確認します。
9. **任意:** Codespace で Copilot のブランチに切り替えて手動テストできます。`<branch-name>` を Copilot が作成したブランチ名（例: **copilot/fix-8**）に置き換えて、ターミナルで次を実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot は関連ゲーム機能を作成しました。表示数の調整や、カスタム指示を更新する前に割り当てたタスクだったことを踏まえたコメント ヘッダーと TSDoc コメントの追加なども依頼できます。**Conversation** タブにコメントすると、Copilot が確認して新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティ用カスタム エージェントが作成した機能を確認します。PR には演習 3 で依頼した高コントラスト モードと、演習 4 で mission control から依頼したライト モードの両方が含まれるはずです。

1. GitHub.com のリポジトリを開きます。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** などのタイトルの PR を選択します。

> [!NOTE]
> Copilot が作業中の場合、PR に **[WIP]** が表示されます。完了まで数分待ってください。

4. **Files changed** タブを選択します。
5. 次の点に注意して実装をレビューします。
   - モード切り替え用の UI コンポーネント
   - ユーザー設定を保持する local storage
   - 高コントラストとライト モード用の CSS またはスタイル
   - ARIA ラベルやキーボード ナビゲーションなどのアクセシビリティ属性
   - モード切り替えを管理する JavaScript/TypeScript
6. 内容に問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. ワークフローの承認待ちを示す表示があることを確認します。
8. 承認待ちの場合は **Approve and run workflows** を選択します。

    ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

9. PR のチェック欄にワークフローが登録され、単一 Astro アプリのプロジェクト チェックが成功することを確認します。
10. **任意:** Codespace で Copilot のブランチに切り替え、アプリを起動して高コントラストとライト モードを試します。ページを再読み込みした後も設定が保持されることを確認します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

アクセシビリティ用カスタム エージェントがベスト プラクティスに沿って機能を実装するよう Copilot をガイドしたことを確認します。懸念点や改善点があれば、前の PR と同様にコメントで **@copilot** に更新を依頼できます。

## 任意の演習 — 委任を続ける

cloud agent には実際のバックログ項目を任せ、その間に別の作業をする方法が適しています。いくつか Issue を作成して Copilot に割り当て、習慣を身につけましょう。例:

- ゲーム詳細ページに支援者の関心フォームを追加する。
- ゲーム一覧ページにページネーションを実装する。
- データ アクセス ヘルパーに入力検証とエラー処理を追加する。

## まとめ

Cloud agent ハーネスを完了しました。カスタム指示を確認し、Issue を Copilot cloud agent に割り当てて、環境の準備、計画、非同期実行を見届けました。アクセシビリティ用カスタム エージェントを作成・使用し、高コントラストとライト モードを追加しました。Copilot agents ページでセッションを監視・誘導し、プルリクエストに **@copilot** を付けて更新を依頼し、ワークフローを承認しました。

## レビューと次のステップ

このハーネスは完了です。さらに学ぶには、ほかのハーネスも試してください。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE から Copilot Chat の agent mode と MCP 統合を試します。
- 💻 **[CLI ハーネス](../../cli/)** — Plan と Autopilot、agent skill、QA カスタム エージェント、Playwright MCP、Agent Merge、任意の `/delegate` による cloud agent への委任を使い、ターミナルから 2 つの変更をレビューして提供します。

自分のリポジトリでは、リファクタリングやテスト カバレッジに関する Issue を cloud agent に割り当てたり、別の分野のカスタム エージェントを作成したり、異なる技術スタック向けに `copilot-setup-steps.yml` を設定したりしてみてください。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agents について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]
- [Copilot cloud agent のファイアウォールを構成する][agent-firewall]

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
