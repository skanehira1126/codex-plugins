# Python Coding

Pythonコードの設計、実装、テスト、レビュー、リファクタリングで使うプラグインです。共通Skillを入口に、必要な用途別Skillだけを選びます。用途別Skillの直接呼び出しも維持し、その場合は未読の共通Skillを先に確認します。

## インストール

```bash
codex plugin add python-coding@codex-plugins
```

## Skill一覧

### `write-python-code`

Pythonのコード・テストを実装、修正、レビューする際の共通の入口です。コメントの指針を所有し、判断内容に応じて以下の用途別Skillを選びます。同じ作業で読んだ資料は再読せず、全Skillを一括では読み込みません。

新規作成・変更するすべての関数・メソッドに、引数と戻り値の型注釈を付けます。暗黙に渡される `self`・`cls` は対象外です。`None` だけを返す場合も `-> None` と明記します。

関数・メソッド・クラスにはdocstringを書き、各引数と戻り値の意味を説明します。NumPyスタイルなどプロジェクトの規約や慣例を優先し、決まった書式がなければGoogleスタイルを使います。書式上必要な場合を除き、型注釈と同じ型名は繰り返しません。

非公開のヘルパーやテストにも同じ指針を適用します。実装後とレビュー時に、型注釈や説明の抜け、実装とのずれを確認します。

実装のWhat・Howは基本的にコードで表し、読み取れないWhyや制約をコメントに残します。会話や変更履歴の実況、根拠のない理由の後付けを避けます。

CLIの作成・引数変更・実行関数への振り分けでは、CLI用referenceを読みます。新規CLIでは`argparse`の`set_defaults(func=...)`で関数を登録し、共通入口からキーワード引数で呼ぶ構成を優先します。既存CLIでは採用済みのframeworkと公開挙動を尊重します。

```text
$python-coding:write-python-code を使って、
このPythonの処理を実装し、変更に必要な検証を行ってください。
```

### `choose-code-boundaries`

関数、class、moduleなどの境界をどう置くか判断します。薄いhelper、処理を渡すだけのwrapper、状態を持たないManagerやServiceを増やす前に、責務を持つ最小の表現を選びます。

**向いている依頼**

- リファクタリング案をレビューする
- helperやclassへ分割するべきか判断する
- Service、Factory、Registryなどの導入が妥当か確認する

```text
$python-coding:choose-code-boundaries を使って、
この処理をclassへ分けるべきか判断し、必要なら実装してください。
```

### `choose-effective-tests`

変更された公開挙動と主要リスクを守る、必要十分なPythonテストを選びます。テスト件数やcoverageのためだけの重複、private実装への依存、過剰なmockを避けます。

**向いている依頼**

- バグ修正へ回帰テストを追加する
- 変更に必要なpytest・unittestを選ぶ
- 重複したテストやmock過多をレビューする

```text
$python-coding:choose-effective-tests を使って、
このバグ修正に必要な回帰テストを追加してください。
```

### `avoid-legacy-python-compatibility`

プロジェクトが宣言する最小Pythonバージョンを調べ、対象外の旧バージョン向けcompatibility codeを追加しないようにします。

**向いている依頼**

- typingや標準ライブラリの選択をレビューする
- backport、shim、fallbackが本当に必要か確認する
- `from __future__ import annotations`を追加・維持する理由を確認する

```text
$python-coding:avoid-legacy-python-compatibility を使って、
この変更をサポート対象のPythonだけに合わせて簡潔にしてください。
```

!!! note
    古いPythonを含むサポート範囲が明示されている場合は、その範囲に必要な互換処理を維持します。

### `polars-style`

Polarsの`select`、`with_columns`、`agg`でnamed expressionを使い、出力列名をDataFrameへ追加する側で指定します。

**向いている依頼**

- Polarsの変換処理を実装・修正する
- 動的な出力列名を扱う
- `.alias()`が増えた処理を整理する

```text
$python-coding:polars-style を使って、
このPolars変換をnamed expressionへ統一してください。
```

## どれを選ぶか

| 判断したいこと | Skill |
| --- | --- |
| Pythonの実装・修正・レビューの入口 | `write-python-code` |
| コードをどこで分割するか | `choose-code-boundaries` |
| コメント・docstringに何を残すか | `write-python-code`の共通reference |
| CLIの引数と実行関数をどう結び付けるか | `write-python-code`のCLI用reference |
| どのテストを追加するか | `choose-effective-tests` |
| 旧Python向け互換処理が必要か | `avoid-legacy-python-compatibility` |
| Polarsの列名をどう付けるか | `polars-style` |
