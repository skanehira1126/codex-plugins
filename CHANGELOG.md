# Changelog

このリポジトリで配布するpluginのrelease noteを記録する。2026-08-30以降はこのファイルを
release noteの正本とし、既存のskill別changelogは過去履歴として保持する。

## 2027-01-01

### skill-development 0.9.0

- `shape-skill-change` は、設計方針の確認と判断理由の記録にプロジェクトの履歴管理ツールを優先する。`maintenance/` を作成・更新するのはツールがない場合に限り、既存のファイルにだけ残る判断は引き続き参照できる。

## 2026-12-31

### python-coding 0.10.0

- `write-python-code` で、新規作成・変更するすべての関数・メソッド・クラスにdocstringを必須とした。非公開のヘルパーやテストも含め、各引数と戻り値の説明を実装と照合する。
- 関数・メソッドの引数と戻り値に型注釈を必須とした。暗黙の `self`・`cls` は対象外とし、`None` だけを返す場合は `-> None` と書く。
- docstringはプロジェクトの規約や慣例を優先し、指定も慣例もなければGoogleスタイルで書く。書式上必要な場合を除き、型注釈と同じ型名は繰り返さない。

## 2026-12-16

### document-authoring 0.9.0

- `text-document-architect` に、日本語の手順で利用者の操作と自動処理の結果を書き分け、説明文で行動や理由を具体的に示す指針を加えた。読者が対象を見分けるために必要な専門用語は、意味を説明して残す。
- 推敲では、意図が伝わるか、想定した場面で使えるか、原資料の意味を保っているかを確認する。見直す順序や重点は文書に合わせて選び、直接引用の照合と最終版の通読は続ける。

## 2026-12-04

### skill-development 0.8.0

- `shape-skill-change` は新設・更新案がプラグインと対象スキルの設計方針に合うかを実装前に判定し、根拠または食い違う点を示す。関連する履歴を参照し、実装後に次の改修へ引き継ぐ判断理由を記録する。記録先の新設には場所と用途を示して許可を得る。
- レビューでは、例外対応の発生可能性・影響・コストと、派生可能な状態情報の参照頻度・取得負担・整合性維持コストを比較する観点を追加した。必要な契約や安全対策は維持する。

### abstractum 0.4.2 / agent-coordination 0.6.3 / document-authoring 0.8.1 / python-coding 0.9.1 / revision-hygiene 0.1.3

- 全6プラグインの直下に `maintenance/policy.md` と `maintenance/history.md` を追加した。各プラグインの目的と、次の改修で参照できる過去の判断理由をまとめた。

## 2026-11-28

### python-coding 0.9.0

- `choose-effective-tests` では、代表例の期待結果を依頼や既存の契約から決められないとき、推奨案と根拠をユーザーに示してから実装する。期待結果が明確な小さな回帰修正はセルフレビューで進める。
- 設定に従う振る舞いは、テストで設定値を与えて結果を確認する。変更を許容する既定値を替えてもテストが通るか確かめる。

## 2026-11-24

### document-authoring 0.8.0

- `text-document-architect` の作成手順を、見出し、各節の要点、節内の段落の順に具体化した。文・段落・節を推敲してから全体を読み、修正した場合はその版をもう一度通読して納品する。
- 読者が項目を探す、値を比較する、関係や分岐をたどるといった場面に合わせて、箇条書き・表・図を選ぶ指針を整えた。太字・斜体の使い分けと表示時の確認も追加した。
- `presentation-architect` に、聴衆の問いで章をまとめ、比較に必要な情報は同じスライドに置き、説明から演習など聴衆の作業が変わるところで次のスライドに進む基準を追加した。修正後は本編を発表順に通して確認する。

## 2026-11-15

### python-coding 0.8.0

- `polars-style` に、式をhelperに切り出しても呼び出し側で変換の順序を追え、対象列・結合キー・条件を対応する処理の近くで確認できるようにする指針を追加した。

## 2026-11-11

### abstractum 0.4.1 / agent-coordination 0.6.2 / document-authoring 0.7.2 / python-coding 0.7.2 / revision-hygiene 0.1.2 / skill-development 0.7.2

- 全6 pluginのロゴと入力欄アイコンに、Abstractum（Abstract × Museum）を基にした透過ロゴを設定した。Abstractumは輪、Agent Coordinationは横に並ぶ部品、Document Authoringは扇、Python Codingは波形、Revision Hygieneは角を切り欠いた四角形、Skill Developmentは縦に積んだ形で見分けられる。

## 2026-11-07

### document-authoring 0.7.0

- 書き手の立場と読者との関係を、文体・語調の選択と確認へ追加した。自分用の簡潔な記録、ユーザーに代わる報告・案内などに合わせ、人称・丁寧さ・呼びかけ方を選ぶ。語調を変えても条件・義務・確度を保つ。
- `text-document-architect`を、利用目的の把握、記載内容と条件の整理、構成への配置、執筆、構成と内容の確認の5工程へ改訂した。概要把握・参照・作業・学習・判断を用途に応じて組み合わせ、初読と利用時の読み方の違いを構成へ反映する。
- 執筆前に必要な内容と適用条件・例外・確度を整理し、読者の問いや作業に対応する位置へ配置する。完成後は、構成の使いやすさと原資料に対する内容の保持・補完を分けて確認する。
- 用途別の補足、設計・レビュー用メモ、表示情報を更新した。要点と詳細の対応、途中から使える説明、要点にも残す重要な制約を明確にし、要約や目次をすべての文書へ義務付けない。
- `text-document-architect`の段落・箇条書き・表の選択基準を具体化した。一緒に読む説明は段落へ、個別に確認する項目は一覧へ、共通の軸で見比べる情報は表へまとめ、形式を切り替える前後のつながりも確認する。
- Markdownの段落・ソース折り返し・強制改行を区別し、表示結果で分断や詰め込みを見直す。発火条件、動作モード、根拠・指定形式の保全は維持する。

### skill-development 0.7.0

- `shape-skill-change`の設計・レビュー基準に、情報の関係に合う番号付きリスト・箇条書き・表・段落の選択を追加した。段落に埋まった独立した指示を見つけやすくし、条件・例外と対象指示の対応を保つ。比較軸と質問方針もこの基準に沿って整理した。

### skill-development 0.6.0

- `shape-skill-change`で既存Skill・plugin全体の監査を扱い、各記述を削ったときに失う判断・操作・成果物から簡潔さを評価する。descriptionの用途優先、実際の参照経路、変更に合う検証を設計・レビューへ組み込んだ。
- 静的確認、明示呼び出し、暗黙選択、改訂前後の実測を区別し、回帰ケースを追加した。`evaluate-skill-robustness`は対象と参照先の版・実行条件を記録し、発火評価の採点条件を明確にした。明示起動と評価matrixの承認境界は維持する。

### python-coding 0.7.0

- `avoid-legacy-python-compatibility`と`choose-code-boundaries`のdescriptionを、用途・判断対象・発火境界へ絞った。互換処理と抽象化の詳細な規則は既存本文に保持する。

### document-authoring 0.6.1

- `presentation-architect`のスライド別項目一覧を既存storyboardテンプレートへ一本化した。本文からの導線と各スライドの記入義務を保ち、項目・品質gate・出力契約は変更しない。

### abstractum 0.4.0

- `abstract-header`に標準ヘッダー・横長16:9・正方形・縦長9:16のサイズ選択と、幅×高さ・縦横比の自由指定を追加した。選んだ比率に合わせて構図と余白を設計する。
- サイズ候補を画風とあわせて提示し、指定済みのサイズは複数案や追加調整にも引き継ぐ。画像生成ツールの寸法制約と実寸確認を維持し、表示情報と利用者向け説明を更新した。

## 2026-11-03

### python-coding 0.6.0

- Pythonを連想するヘビとターミナルを組み合わせた透過ロゴを追加し、pluginのロゴと入力欄アイコンに設定した。
- `write-python-code`にCLI用referenceを追加し、CLIの作成・変更・振り分けのレビュー時に読む導線を設けた。
- `argparse`の`set_defaults(func=...)`で実行関数を登録し、共通入口からキーワード引数で呼び出す構成を優先する。引数名の対応、共通処理用引数の除去、未指定時の扱いと実行例を含め、既存frameworkや公開挙動を尊重する。

## 2026-10-17

### document-authoring 0.6.0

- `text-document-architect`を、読者と目的の把握、素材の整理、執筆、読み直しと納品の流れへ改訂した。題材に共通する文章の基本を本文へまとめ、文・段落・改行・リスト・表・強調の選択を強化した。
- 詳細資料を読み方に応じた考慮事項と根拠・成果物の確認に整理した。固定の文書パターン、認知動作のラベル付け、点数評価を必須にせず、設計・レビュー用assetsを任意の短いメモにした。
- 既存の動作モード、根拠と重要な制約、指定形式、review時の原本非変更を維持し、架空の改善例と回帰ケースを追加した。lintの検出規則は変更していない。
- 評価ケース、fixture、lint回帰テスト、保守ガイドをplugin外の`evals/document-authoring/text-document-architect/`へ分離した。既存のSkill変更・レビュー手順から利用する。

### python-coding 0.5.0

- 共通Skill `write-python-code`を追加し、Pythonの実装・修正・レビューから必要な用途別Skillだけを読む構成にした。既存4つの直接呼び出しを維持し、未読の共通Skillへ接続する。
- コメントの指針を共通Skillのreferenceへ集約した。What・How・Whyとdocstringの役割を区別し、会話・変更履歴の実況や根拠のない理由の後付けを避ける。
- `choose-code-boundaries`と`choose-effective-tests`の重複する判断基準を整理した。専門ルールと検証・出力の契約を維持し、共通指針の再読や再帰的な読み込みを避ける導線、表示情報、利用者向け説明を整えた。

## 2026-09-28

### abstractum 0.3.0

- `abstract-header`の自動呼び出しを無効にし、明示呼び出し専用にした。pluginの開始プロンプトにもSkill名を追加した。

### abstractum 0.2.0

- リソグラフ・版画、織物・繊維、フォトグラム・光、フレスコ・漆喰を追加し、12画風に拡張した。
- 一律の彩度制限や控えめなアクセント指定を外し、テーマとユーザーの配色に応じて明度・彩度・対比・面積比を選ぶ方針へ変更した。画風の差は質感と構成で表現する。

### abstractum 0.1.0

- テーマと配色から非具象の横長ヘッダー画像を制作する `abstract-header` を追加した。
- 8画風から4候補を提案し、単一・複数・全候補の選択と、同じ画風の構図違いに対応した。
- plugin独自の生成枚数制限を設けず、選択した全案を制作する。画像生成ツール側の制約と実寸確認は維持する。

## 2026-09-17

### agent-coordination 0.6.0

- 判断が狭く結果を直接検証できる委譲では、適した「高速で手頃」なモデルから検討する。より強い構成を選ぶ理由を、慣れや抽象的な信頼性ではなく具体的な要件に結び付けた。
- 起動時に次の有用な進捗と確認時点を見積もり、完了・問題の通知を優先する。変化がなければ見積もりを更新して確認間隔を延ばす。
- ユーザーへの途中経過の共有と、サブエージェントの状態確認を分けた。待機ツールの短い終了間隔を、委譲先への問い合わせを繰り返す理由にしない。

## 2026-09-16

### agent-coordination 0.5.0

- `coordinate-subagent-work`に起動時のモデル・推論強度・文脈の選択ガイドラインを追加した。モデル名は固定せず、ハーネスの「高速で手頃」「バランス型」などの説明と担当作業から必要十分な構成を選ぶ。再試行やレビューの負担も考慮し、具体的な推論上の必要に応じて強いモデルを使う。
- 親のモデルや高い推論強度の無条件継承を避け、短い引き継ぎと明示的な起動設定を優先する。モデル選択と全履歴forkの制約、強い構成を選ぶ理由も明記した。
- 基本方針を委譲する判断の幅に基づく選択へ絞り、`references/use-cases/data-science-and-analysis.md`へ分析タスクの分担・モデル説明・返す根拠の例を追加した。分析を委譲する場合だけ補足を読み込む。
- 委譲の発火条件、担当範囲、検証・統合と実行権限を維持し、表示情報と利用者向け文書を更新した。

## 2026-09-12

### agent-coordination 0.4.0

- `coordinate-subagent-work`の発火条件を、委譲が依頼された、またはこのSkillとは別に決まった場面へ限定した。並列化できる作業があるだけでは選択せず、Skillの読み込みを起動理由にしない。
- 委譲時の担当範囲、編集衝突の防止、検証・統合、実行権限の境界を維持し、呼び出し文と利用者向け説明を新しい発火条件へ揃えた。
- `delegate-work-in-stages`の承認単位を内部工程から依頼されたタスクへ変更した。合意した範囲の実装・検証・必要な修正は、工程をまたいで完了まで進める。
- メインエージェントが実装判断と並行する会話を担い、途中経過の共有と承認待ちを分けた。議論中の案と実装指示を区別し、明示された方向転換を担当へ反映する。
- 未承認の目的・範囲変更、ユーザー固有の重要な選択、指定された確認地点では、回答に依存する作業だけを待機させる。明示起動専用の設定、呼び出し名、基本委譲の所有権・実行権限を維持した。

## 2026-09-05

### agent-coordination 0.2.1

- 委譲不可時のローカル実行と、承認済み段階の扱いを明確化した。次段階の承認は維持し、理由を該当規則で示す。
- 利用者向け文書で、通常の委譲と明示呼び出し限定の段階的委譲を区別した。

### document-authoring 0.5.0

- 通常の作成依頼では設計から成果物検証まで進め、参照先の不要な設計承認前提を解消した。
- 成果物生成後は影響のある評価軸を再確認する。採点基準、必須構造、ハードゲート、形式固有QAは維持した。

### python-coding 0.4.0

- `choose-effective-tests`の追加候補を探し尽くす完了条件を除き、変更と主要リスク、必須checkを検証範囲とした。UIからの呼び出しも既存テストの再利用を含めた。

### skill-development 0.5.0

- 実装まで依頼された作業のphase間継続と、関連箇所の再レビューを明確化した。
- 高コスト評価は具体的なmatrixの承認を維持し、同じ評価への既存承認、後続編集、追加trialの予算を区別した。

変更根拠（2026-09-05本文確認）：[GPT-6 Astra: Prompting best practices](https://developers.openai.com/api/docs/guides/latest-model#prompting-best-practices)の自律実行、skillとの指示競合、停止理由、検証範囲。[AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md)の読み込み範囲と優先順位、[Build skills](https://learn.chatgpt.com/docs/build-skills)の構成・description・段階的読み込みも照合し、既存の識別子、発火条件、参照構造を維持した。

## 2026-08-30

### document-authoring 0.4.0

- `presentation-architect`をargument-led、learning-led、update-ledの構造profileへ対応させ、
  意思決定を必要としないdeckへ推奨案、緊張、exact ask、Q&A Appendixを強制しないようにした。
- `text-document-architect`をsequential、learning、lookup/referenceの構造profileへ対応させ、
  参照・検索文書では論証やreader-state narrativeより検索経路、分岐、例外を優先するようにした。
- brief、outline、rubric、lint、回帰case、利用者向け文書を新しいprofileへ揃えた。
- 固定pass、固定点数目標、Appendix不作成理由、低文脈読者、未依頼のdual-format納品を
  必須契約から外し、規模、対象読者、指定形式に応じるようにした。
- cross-artifactな`revision-hygiene`を独立pluginへ移し、Document Authoringを文章と
  スライドのarchitectureへ限定した。

### document-authoring 0.3.1

- `presentation-architect`と`text-document-architect`の重複する詳細を既存referenceへ統合し、
  発火条件、mode、出力契約を維持した。
- `revision-hygiene`へ、重複解消時の正本、routing、残存callerの扱いを追加した。

### python-coding 0.3.1

- `avoid-legacy-python-compatibility`のfuture annotations基準を一箇所へ集約した。
- `choose-effective-tests`の停止条件と完了条件を、保証を維持した一つのchecklistへ統合した。
- Python support contractの正本、抽象化境界、private helper testを、固定gateではなく
  project、framework、riskの具体的な根拠で判断するようにした。
- `polars-style`のnamed expressionと`.alias()`禁止は、一貫した可読性規則として維持した。

### skill-development 0.4.1

- `evaluate-skill-robustness`の採点、failure分類、capability-floorの詳細をrubricへ集約した。
- `shape-skill-change`へ、挙動維持の統合と挙動変更を分けるreview順序、および正本指定を追加した。
- `evaluate-skill-robustness`はread-onlyのscoping後に実行matrixの承認を取り、report言語は
  利用者と上位instructionに従うようにした。

### revision-hygiene 0.1.0

- review-driven revisionで、却下・削除された概念を不要なtest、comment、guard、互換層、
  注記として残さず、現在の公開契約と重大リスクを守るcross-artifact overlayを追加した。
