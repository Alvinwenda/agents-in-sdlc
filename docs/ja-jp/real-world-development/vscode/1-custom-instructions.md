---
title: "演習 1 - カスタム指示（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を使うときはコンテキストが重要です。特定の方法でタスクを進めたい場合や、Copilot に背景情報を知らせたい場合は、その情報を利用できるようにします。[指示ファイル][instruction-files]を使うと、コード生成に関するガイダンスを伝えられます。

この演習では、カスタム指示とパス別の指示ファイルでプロジェクトのコンテキスト、コーディング ガイドライン、ドキュメント標準を Copilot に伝える方法を確認します。既存の指示を使ってフィルター機能のデータ層の最初の部分（publishers ヘルパー）を作成し、`.github/copilot-instructions.md` にリポジトリ全体の標準を追加して同じプロンプトを再実行します。最後に指示とフィルターの基盤を `main` に反映し、次の演習で更新後のガイダンスを使えるようにします。

> [!CAUTION]
> 生成されたコードは、指定した標準の一部に従わない場合があります。Copilot は確率的に動作します。この演習では、出力を文字単位で一致させるのではなく、指示を更新した後の傾向の変化を確認します。

## 指示ファイル

### シナリオ

Tailspin Toys には、開発プラクティスに関するガイドラインがあります。

- データ層には必ずユニット テストを用意します。
- UI はダーク モードにし、現代的な印象にします。
- コードには TSDoc ドキュメント コメントを追加します。
- 各ファイルの先頭に、そのファイルの役割を説明するコメント ブロックを追加します。

指示ファイルを使って、これらのプラクティスに沿って作業するために必要な情報を Copilot に提供します。

### カスタム指示

カスタム指示を使うと、コーディング スタイルや要件に関するコンテキストを Copilot に伝えられます。コーディング規約、ライブラリ、コードに含めたいコメントなどを指定し、より適切な提案やコード スニペットを得られます。ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md`: リポジトリへの**すべての**リクエストで Copilot に送信される単一の指示ファイルです。技術スタック、プロジェクトの概要、全体的なガイダンスなどを記載します。
- `.github/instructions/*.instructions.md`: 特定のタスクやファイル形式に適用する指示ファイルです。TypeScript や Astro、UI コンポーネントやユニット テストなどのガイドラインを記載できます。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成にのみ使用され、コード補完や次の編集候補には使用されません。Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリ全体の指示ファイルと `applyTo` front matter を持つ `*.instructions.md` ファイルをコード生成時に利用します。Copilot は AGENTS.md や CLAUDE.md など、ほかの標準形式の指示ファイルにも対応しています。[カスタム指示のサポート][custom-instructions-support]を参照してください。

### 指示ファイルの管理に関するベスト プラクティス

- `copilot-instructions.md` には、プロジェクトの説明、構造、全体的なコーディング標準など、プロジェクト レベルのガイダンスを記載します。
- `*.instructions.md` には、ユニット テスト、Astro コンポーネント、データ層などのファイル形式やタスク固有の指示を記載します。
- 自然な言葉で明確に記述し、コードの良い例と避けるべき例を示します。

指示ファイルや AI の使い方に唯一の正解はありません。プロジェクトで試しながら適した方法を見つけてください。

> [!TIP]
> GitHub Copilot を利用するプロジェクトには、充実した指示ファイルを用意することをお勧めします。このプロジェクトには [UI の更新][ui-instructions]や [Astro][astro-instructions] など、さまざまなタスク向けの指示があります。Copilot に指示ファイルの作成を依頼することもできます。環境によって操作は異なります（例: VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init`）。テンプレートを探す場合は、指示ファイル、カスタム エージェントなどを集めた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトの指示ファイルを確認する

1. `.github/copilot-instructions.md` を開き、プロジェクトの説明と **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などを確認します。**Code standards** 内の **GitHub Actions Workflows** の指針も Copilot とのやり取りに適用されます。
2. `.github/instructions` フォルダーを確認します。Astro、Drizzle、テストなどの指示ファイルがあります。
3. `.github/instructions/unit-tests.instructions.md` を開き、`applyTo` が `**/*.test.ts` などに一致する TypeScript テスト ファイルを対象とすることを確認します。
4. ユニット テスト作成に関する指示を確認します。
5. `.github/instructions/drizzle.instructions.md` の末尾にある指示ファイルや既存ファイルへのリンクを確認します。指示を小さく再利用可能なファイルに分け、参考例を示せます。ここにあるパスは指示ファイルからの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** にはコーディング標準が記載されていますが、コード内のドキュメント要件はありません。次の手順で TSDoc コメントとファイル先頭のコメントを追加します。

## 変更用のブランチを作成する

1. 前の演習で使用した Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して新しいターミナルを開きます。
3. 次のコマンドでブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 指示を更新する前に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> Copilot Chat パネルを開き、**New Chat** を選んで新しい会話を始めます。モードとモデルは演習ごとに異なるため、必要に応じて手順内で説明します。

まず現在の指示ファイルでプロンプトを実行します。指示を更新した後、同じプロンプトをもう一度送信して違いを確認します。

1. 前の演習で開いたエディター タブを閉じ、Copilot が必要なコンテキストだけを参照できるようにします。
2. `src/lib/publishers.ts` を開き、ヘルパーの配置場所を Copilot に示します。
3. Chat ビューのエージェント一覧から **Agent** を選び、Copilot がファイルを変更できるようにします。

   ![Chat ビューのエージェント選択を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot がプロジェクトを調べ、ヘルパーとテストなどのファイルを更新することを確認します。
6. 提案されたヘルパーが、データ層の規約に従って `db` クライアントを第 1 引数に受け取り、発行元の型付き配列を返すことを確認します。これらの規約は `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` に記載されています。
7. 提案されたコードに TSDoc コメントとファイル先頭のコメントが**ない**ことを確認します。

> [!CAUTION]
> 確率的な動作のため、指示がなくても Copilot がコメントを追加することがあります。その場合も問題ありません。指示を更新した後に一貫性が改善するかが、この演習の要点です。

## リポジトリ標準を追加する

1. `.github/copilot-instructions.md` を開き直し、27 行目付近の **Code formatting requirements** を探します。
2. 既存の標準のすぐ下に、ファイル先頭のコメントと TSDoc を追加する次の行を入れます。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

3. `copilot-instructions.md` を保存します。

> [!TIP]
> リポジトリ全体の指示は `.github/copilot-instructions.md` に、言語やファイル形式、タスク固有の指示は `*.instructions.md` に記載できます。今回追加したドキュメント コメントのようなプロジェクト全体の標準には、リポジトリ レベルのファイルが適しています。

## 同じプロンプトを再実行して違いを確認する

1. Copilot Chat で **New Chat** を選択して会話を新しくします。
2. `src/lib/publishers.ts` を選択します。
3. 先ほどと**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. ファイルの先頭に次のようなコメント ブロックがあることを確認します。

   ```typescript
   /**
    * Tailspin Toys のクラウドファンディング プラットフォーム用の発行元データ アクセス ヘルパーです。
    * データベースから発行元情報を取得する関数を提供します。
    */
   ```

5. 関数に、次のような TSDoc コメントが含まれていることを確認します。

   ```typescript
   /**
    * ID と名前を含むすべての発行元の一覧を返します。
    *
    * @param db - Drizzle データベース クライアントです。
    * @returns 発行元オブジェクトの配列に解決される Promise です。
    */
   ```

新しいプロジェクト標準を Copilot に伝え、次の演習で使う実際のコードに適用しました。

## 指示とブランチをコミットしてプッシュする

1. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) で新しいターミナルを開きます。
2. `git status` を実行し、指示ファイルとヘルパーの変更を確認します。
3. 指示ファイルとヘルパーの基盤、および Copilot が変更した補助ファイル（テストなど）をステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status にテストなどの追加変更が表示された場合は、そのファイルも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチをプッシュしたら、指示標準の Issue と関連付けて PR を作成します。GitHub ツールはプロジェクトに接続済みです。初回の使用時に VS Code から GitHub へのサインインを求められる場合があります。これは後の演習で扱う Model Context Protocol (MCP) 接続です。

1. Codespace の Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、エージェント一覧で **Agent** を選びます。
3. 次のプロンプトで指示ファイルの Issue を探し、現在のブランチから、指示の更新と発行元ヘルパーの追加の両方を説明する PR を作成するよう依頼します。

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. GitHub 操作の許可を求められたら、コマンドを確認して適切な場合に **Allow** を選択します。
5. PR 作成後、次のプロンプトでマージを依頼し、ローカル ブランチを `main` に戻して最新のコードを取得します。

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

6. GitHub 操作やシェル コマンドの許可を求められた場合は、内容を確認して適切な場合に許可します。

GitHub Copilot の支援で PR を作成し、マージしました。

## まとめと次のステップ

Copilot が指示ファイルからコンテキストを取得する方法を確認し、VS Code の Copilot Chat でコード生成プロンプトを送信しました。既存の指示による出力を確認し、`.github/copilot-instructions.md` に標準を追加して同じプロンプトを再実行し、提案されたコードが新しい標準に従うことを確認しました。変更を `main` に反映したので、次は[エージェント モード][next-lesson]でフィルター機能を追加します。

## リソース

- [GitHub Copilot のカスタマイズに使う指示ファイル][instruction-files]
- [カスタム指示を作成するベスト プラクティス][instructions-best-practices]
- [Copilot 向けのより良いカスタム指示を書く 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム指示][personal-instructions]
- [指示ファイルのコレクション: Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
