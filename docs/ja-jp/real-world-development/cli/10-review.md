---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプルリクエスト、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Tailspin Toys の一連のワークフローで GitHub Copilot CLI を使いました。Codespace を準備して Copilot CLI をインストールし、プロジェクトと用意されたフィルター Issue を確認しました。星評価を追加して、転送ブラウザーで結果をレビューし、最初のプルリクエスト (PR) を手動でマージしました。

次にフィルター Issue から開始し、Plan モードで方針を決め、Autopilot モードで実装して、Interactive モードでレビューしました。カスタム指示でエージェントをガイドし、既存の `quality-checks` スキルをカスタマイズして、ユニット テスト、lint、型チェックを実行しました。Playwright Model Context Protocol (MCP) サーバーを使って実際のブラウザーで機能を確認し、QA カスタム エージェントで要件、カバレッジ、スキルの結果、ブラウザー検証の根拠を確認しました。最後に、フィルター機能全体をレビューして Agent Merge を承認し、コンテキスト、モデル、共有、任意の cloud agent への委任に使うスラッシュ コマンドを確認しました。

## リリースした内容

このワークショップには、更新済みの `main` からそれぞれブランチを作成する 2 つの PR があります。

1. **星評価**: 既存の `starRating` と、評価がない場合の明示的な表示をゲームカードに追加します。
2. **フィルター機能と品質ワークフロー**: フィルターを実装し、指示を更新して機能に適用し、`quality-checks` のレポートをカスタマイズし、QA プロファイルと関連テストを追加します。

フィルターの計画から PR の作成までは、同じ会話とブランチを使いました。ワークショップを簡潔にするため、関連する作業を 1 つの PR にまとめています。

## さまざまな検証方法

自動テスト、自分で行うブラウザー確認、MCP を通じた Copilot のブラウザー操作でコードを検証しました。`quality-checks` スキルはユニット テスト、lint、型チェックを実行し、新しい形式で結果を報告しました。QA エージェントは要件とテスト カバレッジのレビューを結果に加えました。

追加のテストは、実際の不足を補うものでなければなりません。QA の実行で新しいテストが不要と判断される場合もあります。マージを承認する前にコードと根拠を確認し、変更後は関連する検証を再実行してください。

## ベスト プラクティス

Copilot に渡すコンテキストとツールは作業に影響します。このワークショップでは、指示を更新し、スキルをカスタマイズし、QA プロファイルを作成し、MCP サーバーを構成しました。これらを会話間で再利用し、チームの必要に応じて調整してください。指示は標準を定め、スキルは繰り返し行うタスクを記述し、カスタム エージェントは専門家の役割を定義し、MCP サーバーは外部ツールに接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合わせて**モードとモデル**を選択します。構築前に方針を検討するには **Plan**、範囲の限られた変更で対話を続けるには **Interactive**、明確に定義されたタスクには **Autopilot** を使います。定型的な編集には高速なモデル、複雑な作業には高性能なモデルを選びます。

インフラストラクチャと同様に、コンテキストも重要です。何を、なぜ、どのように構築するかを明確に説明すると、結果が大きく変わります。

## さらに試す

- `/review`: コードレビュー エージェントに変更を分析させます。
- `/rubber-duck`: 問題を説明し、別の視点を得ます。
- `/fleet`: 独立したサブタスクを並行して調整します。
- `/worktree`: 別のタスクを独立した worktree で進めます。
- `/delegate`: Copilot cloud agent にタスクを送信します。

## 次のステップ

ツールの使い方を上達させるには、使い続けるのが一番です。本番コード、趣味のコード、長い間作りたいと思っていた小さなアプリなど、さまざまな作業に活用してください。学びをチームと共有し、お互いの経験から学びましょう。ドキュメントも引き続き確認してください。

ターミナルから Tailspin Toys を拡張する場合は、任意の [Foundry Backer Concierge シリーズ][foundry]に進んでください。ほかの環境を比較するには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または [Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI でプルリクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
