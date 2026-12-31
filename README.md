# codex-plugins

個人用のCodexプラグインを管理するリポジトリです。

利用方法と各Skillの選び方は、[利用者向けドキュメント](https://skanehira1126.github.io/codex-plugins/)を参照してください。
リリース履歴は[CHANGELOG.md](CHANGELOG.md)にまとめています。

## 提供プラグイン

### python-coding

保守しやすいPythonコードの設計・実装・テスト・レビューを支援します。

- `$python-coding:write-python-code`: 型注釈・docstring・コメント・CLIの指針を適用し、必要な用途別Skillだけを選ぶ
- `$python-coding:choose-code-boundaries`: 薄いhelperや不要なclassを避け、自然な責務境界を選ぶ
- `$python-coding:choose-effective-tests`: 変更された挙動とリスクを守る必要十分なPythonテストを選ぶ
- `$python-coding:polars-style`: Polarsのnamed expressionを標準化し、`.alias()`の増殖を防ぐ
- `$python-coding:avoid-legacy-python-compatibility`: サポート対象外の旧Python向け互換コードを避ける

### skill-development

Codex Skillの設計、変更、レビュー、評価を支援します。

- `$skill-development:shape-skill-change`: Skillの責務と配置を判断し、既存Skill・plugin全体の重複、簡潔さ、検証をレビューする
- `$skill-development:evaluate-skill-robustness`: 明示的に承認したモデルとreasoning effortでSkillの堅牢性を比較評価する

### document-authoring

文章やスライドなどの成果物の構造設計、作成、レビュー、改訂、検証を支援します。

- `$document-authoring:text-document-architect`: 文章中心の文書を、連続読解、学習、検索参照に合う構造から設計・作成する
- `$document-authoring:presentation-architect`: 意思決定、学習、進捗共有に合う発表構造を設計する

### revision-hygiene

コード、文書、スライド、設定などへレビュー指摘を反映するとき、不要なtest、comment、互換層、注記などの残留物を増やさず、現在の契約へ収束させます。

- `$revision-hygiene:revision-hygiene`: レビュー後の修正で何を恒久的に残すか判断する

### agent-coordination

依頼された、または別途決まったサブエージェントへの委譲について、担当範囲の調整、検証、統合を支援します。メインの会話を続けながら実装を任せる場合は、対応するSkillを明示して使います。委譲の可否は実行環境とユーザーの指定に従います。

- `$agent-coordination:coordinate-subagent-work`: 委譲が依頼された、またはこのSkillとは別に決まった場面で、モデル・推論強度・文脈と担当範囲を選び、結果を検証・統合する
- `$agent-coordination:delegate-work-in-stages`: メインが実装判断と会話を担い、サブエージェントへ依頼済みタスクの実装を委譲して完了まで進める

### abstractum

abstractとmuseumを合わせた、抽象ヘッダー画像の制作プラグインです。

- `$abstractum:abstract-header`: テーマと配色を確定し、12画風から候補を提案。複数画風や構図違いの画像を制作する

## 導入方法

Codex CLIでこのリポジトリをmarketplaceとして登録します。

```bash
codex plugin marketplace add skanehira1126/codex-plugins --ref main
```

続けて使用するプラグインをインストールします。

```bash
codex plugin add python-coding@codex-plugins
codex plugin add skill-development@codex-plugins
codex plugin add document-authoring@codex-plugins
codex plugin add agent-coordination@codex-plugins
codex plugin add revision-hygiene@codex-plugins
codex plugin add abstractum@codex-plugins
```

すべてのプラグインをまとめてインストールする場合は、Marketplace登録後に次を実行します。

```bash
./scripts/install-all-plugins.sh
```

実行されるコマンドだけを確認する場合は`--dry-run`を付けます。

インストール結果は次のコマンドで確認できます。

```bash
codex plugin list --marketplace codex-plugins
```

### ローカルcheckoutから導入する

リポジトリの変更を手元で試す場合は、Git marketplaceの代わりにcloneしたディレクトリを登録します。

```bash
git clone git@github.com:skanehira1126/codex-plugins.git
cd codex-plugins
codex plugin marketplace add "$PWD"
./scripts/install-all-plugins.sh
```

Skillとプラグインの概要は[OpenAI公式ドキュメント](https://learn.chatgpt.com/docs/skills-and-plugins)を参照してください。

## ドキュメントをローカルで確認する

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-docs.txt
mkdocs serve
```

ドキュメントは`main`へ反映されるとGitHub ActionsによってGitHub Pagesへ公開されます。

## Skillの保守・評価

文章作成Skillの評価素材と検証方法は、[Text Document Architectの保守・評価](.agents/skills/maintain-text-document-skill/SKILL.md)を参照してください。評価素材は配布pluginの外で管理します。
