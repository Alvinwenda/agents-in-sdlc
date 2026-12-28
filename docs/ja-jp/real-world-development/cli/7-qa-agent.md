---
title: "レッスン 7 - QA エージェントを作成して使用する"
description: "Issue の要件、quality-checks スキル、Playwright MCP を組み合わせる QA カスタム エージェントを作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

これまでに `quality-checks` スキルで自動チェックを実行し、Playwright MCP でブラウザーからフィルター機能を確認しました。次は、明確な QA プロセスを持つカスタム エージェントにこれらの機能をまとめます。

このレッスンでは、指示、スキル、MCP ツールとカスタム エージェントの連携を確認し、再利用可能な品質保証プロファイルを作成して、フィルター機能の Issue に照らして結果をレビューします。

## シナリオ

Tailspin Toys は、プルリクエスト (PR) を作成する前に、要件、コード品質、自動チェック、テスト カバレッジ、ブラウザーでの動作を一貫して確認したいと考えています。カスタム エージェントで QA プロセスを調整し、再利用できるレポートを作成します。

## カスタム エージェントとは

カスタム エージェントは、Markdown プロファイルで定義する Copilot の専門化された構成です。目的、指示、使用可能なツールを記述します。このワークショップでは `.github/agents/qa.agent.md` に QA 役割を定義し、Copilot CLI で選択します。

これまでに使用したカスタマイズには、それぞれ異なる役割があります。リポジトリの指示はチームの標準を定め、`quality-checks` スキルは繰り返し実行するチェックをまとめ、Playwright MCP はブラウザー ツールを提供します。QA プロファイルは、要件を評価して結果を報告する際にそれらをどう使うかを Copilot に伝えます。これらの置き換えではなく、別の会話も必要ありません。

## QA プロファイルを作成する

機能 PR を開く前に、再利用可能な QA プロファイルを作成します。実行するチェックと守るべき範囲を定義します。

1. Codespace に戻り、フィルター機能の会話が Interactive モードであることを確認します。
2. 既定のエージェントに、次のカスタム エージェントを作成するよう依頼します。

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## プロファイルを確認する

新しいエージェントを使用する前に、意図した QA ワークフローと制限が反映されていることを確認します。これにより、検証だけを依頼したのに機能を変更するといった事態を防げます。

1. `/diff` を実行し、`.github/agents/qa.agent.md` を開きます。
2. front matter を読みます。`description` は必須です。`name` は省略可能ですが、含めると表示名が分かりやすくなります。
3. 要件を起点にし、リポジトリの指示に従い、`quality-checks` スキルと Playwright MCP を使うよう記載されていることを確認します。
4. 根拠を添えて報告し、実装コードの変更前に確認を求め、コミットや PR の作成をしないことを確認します。
5. 責務や制限が不足している場合は、続行する前に既定のエージェントに修正を依頼します。

## Issue に対して QA を実行する

Copilot CLI は会話の開始時にプロジェクトのエージェントを読み込みます。プロファイル作成後、同じフィルター機能の会話を再開して QA を選択すると、Issue と計画のコンテキストを利用できます。

1. 次のプロンプトでエージェントを有効にします。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> エージェントを作成した直後は、利用可能なエージェントの一覧に表示されない場合があります。次のコマンドで有効化できます。

2. 次のプロンプトで機能のレビューを依頼します。

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA エージェントが作業を開始します。
4. 完了後、レポートを確認します。

## まとめと次のステップ

再利用可能な専門家の役割を追加して、その結果をレビューしました。次は[機能 PR に変更をまとめ、Agent Merge を使います][next-lesson]。

## リソース

- [Copilot CLI 用のカスタム エージェントを作成する][create-agents]
- [カスタム エージェントの構成][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
