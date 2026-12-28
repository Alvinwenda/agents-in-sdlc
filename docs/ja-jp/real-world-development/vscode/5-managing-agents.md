---
title: "演習 5 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: カスタム エージェント][previous-lesson]

Copilot の agent mode は、コードベースを調べ、変更を提案し、ファイルを編集し、コマンドを実行します。VS Code の Copilot Chat では、ツール呼び出しや編集をリアルタイムで確認できます。差分をインラインでレビューし、個別の変更を承認または取り消し、追加プロンプトで作業を調整できます。

この演習では、アクセシビリティ エージェントの作業を監視し、提案された編集をレビューして適用し、実行中のセッションにライト モードを追加するよう依頼します。

## シナリオ

[演習 4][previous-lesson] で使ったアクセシビリティ用エージェントが高コントラスト モードを実装しています。作業中にデザイン チームから、既定のテーマが暗すぎると感じるユーザー向けにライト モードも追加したいという要望が届きました。会話を最初からやり直すのではなく、現在のセッションを誘導して作業を拡張します。

## Copilot の進捗を監視する

Copilot Chat ビューには、エージェントが調べたファイル、実行したコマンド、提案した編集が表示されます。各編集には差分と **Keep** / **Undo** の操作が含まれます。

1. 演習 4 の Copilot Chat ビューに戻ります。
2. 作業中にチャットをスクロールし、ツール呼び出し、ファイルの読み取りと編集、実行を求められたターミナル コマンドを確認します。
3. 編集の差分が表示されたら、**Keep** で適用し、**Undo** で取り消してエージェントに再試行させます。
4. Chat 上部の **Files changed** から、セッション中に変更されたファイル全体を確認することもできます。

> [!NOTE]
> ターミナル コマンドの実行などに許可が必要な場合、エージェントは **Allow** を表示して一時停止します。内容を確認し、許可してよいコマンドだけを承認してください。

5. エージェントが高コントラスト モードの実装を終え、変更内容の要約を表示するまで待ちます。

## ライト モードを追加するようエージェントを誘導する

同じ会話を続けると、エージェントは先ほど変更したコンポーネント、スタイルの方針、local storage の利用方法などのコンテキストを保持します。Copilot Chat に次のプロンプトを送信します。

```plaintext
Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
```

エージェントは以前の変更を調べ、ライト モード用の追加変更を提案します。各差分を確認して **Keep** または **Undo** を選びます。意図と異なるリファクタリングを始めた場合は、チャット入力欄の横にある **Stop** で停止し、追加の説明を送ります。

> [!TIP]
> 作業中のセッションを誘導すると、最初からやり直すより早く調整できます。たとえば「CSS を簡潔にして、セレクターの重複ではなく CSS 変数を使う」「3 つ目のトグルは追加せず、既存の設定パネルにライト モードを組み込む」「両方の切り替えにキーボード ショートカットを追加する」などのフォローアップを送れます。

## 変更されたファイルを確認する

コミットする前に、エージェントが変更した内容を確認します。

1. VS Code で **Source Control** ビューを開きます。
2. Astro コンポーネント、スタイル、関連テストなど、変更されたファイルの一覧を確認します。
3. いくつかの差分を開き、ARIA 属性、キーボード操作、セマンティック HTML、local storage による設定保持など、アクセシビリティのパターンを確認します。
4. 問題がなければ Source Control パネルから変更をステージしてコミットします。次のレッスンで公開します。

## まとめと次のステップ

Copilot Chat の agent mode で実行中のセッションを監視して誘導しました。ファイル編集の差分を確認し、変更を適用または取り消し、会話のコンテキストを保ったまま追加プロンプトを送信して作業を拡張しました。

次は、アクセシビリティ機能をプルリクエストとして公開し、このラボで作成したローカル カスタム エージェントの変更をレビューします。

## リソース

- [VS Code の Copilot Chat][copilot-chat-vscode]
- [agent mode の使用][agent-mode]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
