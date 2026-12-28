---
title: "レッスン 9 - GitHub Copilot CLI のスラッシュ コマンド"
description: "コンテキスト、モデルの選択、セッション共有、任意のクラウド委任に使うスラッシュ コマンドを確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

GitHub Copilot CLI には、操作に使うスラッシュ コマンドが多数あります。高度な機能、内部の情報、追加の構成オプションを利用できます。これまでに `/diff`、`/mcp`、`/skills`、`/agent`、`/pr` などを使いました。このレッスンでは、ほかの便利なコマンドを確認します。

このレッスンでは、`/context` と `/compact` で会話コンテキストを確認し、`/model` で利用できるモデルを調べ、`/share` によるセッションのエクスポートや共有を学びます。また、並列作業、worktree、cloud agent への委任に使う任意のコマンドも確認します。

## シナリオ

CLI の中心的なワークフローを完了しました。ここでは、コンテキスト管理、モデルの切り替え、セッション共有、[Copilot cloud agent][about-cloud-agent]への任意の委任など、追加機能を見ていきます。

## Copilot CLI のコンテキストを確認する

大規模で複雑なタスクでは、モデルのコンテキスト ウィンドウの上限に達する場合があります。Copilot CLI は必要に応じて会話を自動的に圧縮します。スラッシュ コマンドを使って自分で確認、圧縮することもできます。

1. Codespace に戻ります。Copilot CLI が起動していない場合は、リポジトリのルートから起動します。
2. 次を入力します。

   ```plaintext
   /context
   ```

3. モデル、現在のトークン使用量、システム指示、ツール、メッセージ、空き領域へのコンテキストの配分を確認します。
4. 会話を圧縮します。

   ```plaintext
   /compact
   ```

5. もう一度 `/context` を実行して結果を比較します。会話が短い場合、大きな違いがないこともあります。

> [!NOTE]
> コンテキスト ウィンドウが埋まると、Copilot CLI は自動的に圧縮します。圧縮するタイミングを選びたい場合は `/compact` を使用します。関係のないタスクに切り替えて新しい会話を開始する場合は、`/clear` または `/new` を使用します。

## モデルを選ぶ

モデルごとに得意分野が異なり、開発者によって好みもあります。Copilot CLI ではモデルの一覧を表示して選択できます。

1. 次を入力します。

   ```plaintext
   /model
   ```

2. 利用できるモデルと使用状況の情報を確認します。
3. 現在のモデルを使うか、別のモデルを選ぶか、<kbd>Esc</kbd> を押して一覧を閉じます。

## セッションを共有する

チームで学びを共有すると、AI ツールの使い方を改善できます。`/share` コマンドを使うと、セッションを Markdown または HTML ファイルにエクスポートしたり、共有リンクを作成したり、GitHub gist として公開したりできます。

1. `/help` を実行し、インストール済みのバージョンで利用できる `/share` オプションを確認します。
2. 共有する場合は、目的に合う出力先を選択します。たとえば `/share file` はローカルの Markdown ファイルにエクスポートします。
3. エクスポートした内容を送信または公開する前に確認します。セッションのエクスポートにはプロンプト、応答、プロジェクトの詳細が含まれる場合があります。

リンクや gist の公開は任意です。チームが共有する予定のないリポジトリや会話の内容を公開しないでください。

## 任意: 作業を拡大または委任する

中心的なワークショップは完了しました。Copilot CLI には、大規模な作業に使えるコマンドもあります。

- `/fleet` は独立したサブタスクを subagent に割り当て、並行して実行できます。
- `/worktree` は別のタスク用に独立した Git worktree を作成できます。
- `/delegate` は非同期で作業し、プルリクエストを作成することもある Copilot cloud agent にタスクを送信できます。

これらのコマンドは worktree やリモート作業を追加することがあるため、任意の手順です。試す場合は、範囲を明確にした新しいタスクから始め、通常のワークフローで結果をレビューしてください。非同期エージェントの作業を詳しく知りたい場合は、[cloud agent ワークショップ][cloud-workshop]に進んでください。

## まとめと次のステップ

スラッシュ コマンドを使うと Copilot CLI を構成し、セッションを共有し、内部の動作を確認できます。次のレッスンでは、ここまでの内容と今後の学習手順を[振り返ります][next-lesson]。

## リソース

- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI のコンテキスト管理][context-management]
- [Copilot cloud agent について][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
