# sepia

[English](README.md) | [繁體中文](README.zh-TW.md) | [简体中文](README.zh-CN.md) | **日本語**

[![behavioral eval](https://github.com/Nanako0129/sepia/actions/workflows/behavioral-eval.yml/badge.svg)](https://github.com/Nanako0129/sepia/actions/workflows/behavioral-eval.yml) [![version consistency](https://github.com/Nanako0129/sepia/actions/workflows/version-consistency.yml/badge.svg)](https://github.com/Nanako0129/sepia/actions/workflows/version-consistency.yml) [![release](https://img.shields.io/github/v/release/Nanako0129/sepia)](https://github.com/Nanako0129/sepia/releases/latest) [![license: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

> AIらしさが実際に露見する層から手を入れます。小説は言葉遣いに触れる前に物語構造を修復し、実務文書（リリースノート、PRへの返信、ポストモーテム、チケット、技術記事）はそれぞれの場に合ったルールを当てます。

ポータブルな[Agent Skill](https://agentskills.io/specification)です。仕様に対応するエージェントならどれでも読み込めます。77+のエージェントに対応する[Skills CLI](https://skills.sh)ならコマンド1つで導入でき、Claude Code、Codex、Grok Build、Antigravity、QwenPawにはネイティブのプラグインパッケージも用意しています。正典の`SKILL.md`は1つだけで、プラットフォーム別のフォークはありません。操作は**write**、**review**（診断のみ）、**refactor**（最小限の修正）、**recreate**（全面書き直し）の4つです。

## 目次

- [なぜ別のhumanizerが必要なのか](#なぜ別のhumanizerが必要なのか)
- [操作エントリ](#操作エントリ)
- [実験的機能：ボイススキルとの組み合わせ](#実験的機能ボイススキルとの組み合わせ)
- [文長のリズムと中国語キャリブレーション](#文長のリズムと中国語キャリブレーション)
- [インストール](#インストール)
- [アンインストール](#アンインストール)
- [ディレクトリ構成](#ディレクトリ構成)
- [Star History](#star-history)
- [出典](#出典)
- [支援](#支援)
- [ライセンス](#ライセンス)

---

## なぜ別のhumanizerが必要なのか

定番のhumanizerはいずれも語彙と構文を書き換えます。しかし[StoryScope](https://arxiv.org/abs/2604.03136)（Russell et al., 2026：人間と5つのフロンティアLLMによる61,608編の小説を分析）では、**物語構造の特徴だけ**を使う分類器がAI小説を93.2% macro-F1で検出しました。同研究のLAMP編集条件（人間の編集者が表層の文体を書き直した場合）でも、検出率は95.5%から93.9%へ下がっただけです。残る痕跡は構造の層にあります。語り手によるテーマの解説、単線で因果がきれいに収まりすぎる筋書き、身体感覚だけで描かれる感情、現実世界への言及の欠如、読み手の不在、線形の時間進行、主人公の成長と受容で閉じる結末です。

sepiaはこうした実測上のギャップと、[`research/`](research/)に整理した関連研究をまとめ、小説向けの3パス執筆・改稿プロトコルに落とし込んでいます。

| パス | 層 | 具体例 |
|---|---|---|
| 1 | 物語構造（小説） | テーマを語り手に説明させない、因果の鎖を緩める、開示を後ろに置く、感情表現のモードを混ぜる、登場人物ネットワークを疎にする、現実の固有名を出す |
| 2 | 談話の流れ | 段落ごとの問いかけテンプレートを崩す、中盤のだれを直す、リズムと配置を変える |
| 3 | 表層文体 | 従来のhumanizerが扱う層：決まり文句、構文の定型、語彙、文体レジスタ |

執筆モデルや実行モデルがわかっている場合は、30項目の診断ルーブリックと2層に分けたモデル別フィンガープリントを適用します。

| モデル系統 | 物語構造層（StoryScope） | 文レベルの散文層（各社プロンプトガイド） |
|---|---|---|
| Claude | 実測済み | Claude Fable 5.1とMythos 5.1、Fable 5とMythos 5、Opus 5、Opus 4.8 |
| GPT | 実測済み | GPT-5.6、GPT-6 Astra |
| Gemini | 実測済み | Gemini 3と3.1 |
| DeepSeek | 実測済み | 調査済み（ガイド未公開） |
| Kimi | 実測済み | 調査済み（ガイド未公開） |

> **注意：** プロンプトガイドを公開していないベンダーは「調査済み」として記録し、推測では埋めません。

実務文書では破綻の出方が違いますが、構造層に痕跡が残る点は同じです。2026年にStoryScopeを企業ブログ記事2,250本とAIのミラー記事11,250本へ追試した研究でも、構造特徴だけで両者を98.0 macro-F1で分離しました。AI側の特徴は「整然として自己予告的」と記述されています（台帳ID `SLOPSHAPE-2026`、arXiv:2609.15369；特徴量をLLMで採点したプレプリントで、原文とモデル自身が書き換えた版しか測っておらず、人間による編集は試していません）。[`research/`](research/)にまとめた各研究が挙げているのは、情報量のない埋め草、判断が要る場面での腰の引けた留保、チャットボット特有の言い回し残り、場に合わない文体、型抜きのように画一的なレイアウトです。文書種別ごとに共通チェックリストの上へ薄いルールファイルを1枚重ねています。

| 領域 | 要点 |
|---|---|
| リリースノート／告知 | ユーザー影響を先頭に置く、主張ごとに根拠となる成果物を示す、誇張表現を避ける |
| PR／issueへの返信 | 結論を先に書く、`file:line`を示す、反射的な称賛を入れない、重要度に見合った長さにする |
| ポストモーテム | 人を責めず仕組みを徹底的に追う；タイムスタンプ、行き止まりになった調査経路、担当者付きのアクションアイテムを残す |
| チケット／作業指示書 | タイトルで成果を表す、検証可能な受け入れ条件を書く、重複させずリンクする |
| 技術記事 | 課題から入る、実際に踏んだ行き止まりを1つ残す、立場を明確に1つ取る、数値には前提条件を添える |
| 長編ジャーナリズム（特集、調査報道、データ記事） | リードと本文でレジスタを分ける、引用は話し言葉の質感を残す、規模感が伝わりにくい数値には比較対象を添える、まとめの段落で締めない |

> **基本原則：** AIの分布を反転させるのではなく、人間の分布に合わせて調整します。人間の文章は極端ではなく中庸な値に収まります。全ルールを適用した小説はそれ自体が新しい指紋になるため、sepiaは1編につき3–5手だけを選び、余白を残します。

## 操作エントリ

完全なプラグインパッケージを入れると、Claude Code、Codex、Grok Build、Antigravity、QwenPawに汎用ルーターと5つの直接エントリが追加されます。QwenPawではパッケージ独自のコマンドは登録せず、ホスト側の`/<skill-name>`ディスパッチからインストール済みスキルを呼び出します。

| 操作 | Claude Code | Codex | Grok Build | Antigravity | QwenPaw | 役割 |
|---|---|---|---|---|---|---|
| write | `/sepia-write` | `$sepia-write` | `/sepia-write` | `/sepia-write` | `/sepia-write` | 新規に文章を書く |
| review | `/sepia-review` | `$sepia-review` | `/sepia-review` | `/sepia-review` | `/sepia-review` | 編集せずに診断だけ行う |
| refactor | `/sepia-refactor` | `$sepia-refactor` | `/sepia-refactor` | `/sepia-refactor` | `/sepia-refactor` | 原文を保ちつつ最小限の修正を行う |
| recreate | `/sepia-recreate` | `$sepia-recreate` | `/sepia-recreate` | `/sepia-recreate` | `/sepia-recreate` | 元の事実と意図から書き直す |
| hemingway | `/sepia-hemingway` | `$sepia-hemingway` | `/sepia-hemingway` | `/sepia-hemingway` | `/sepia-hemingway` | 内蔵のヘミングウェイ・ボイスで小説を書く／改稿する |

汎用ルーターの`/sepia`（Claude Code、Grok Build、Antigravity、QwenPaw）および`$sepia`（Codex）も引き続き使えます。各プラットフォームで検証した範囲は[インストール](#インストール)に記しています。

> **注意：** ラッパーの単独インストールは非対応です。各操作ラッパーは同一パッケージ内の正典スキルに依存するため、完全なプラグインパッケージをインストールしてください。

## 実験的機能：ボイススキルとの組み合わせ

v0.4.0以降、sepiaはミニマリズム手法、ブランドボイス、ペルソナガイドといったボイス／スタイル系スキルを上に重ねるためのインターフェースを定義しています。オプトイン制で、使用するボイススキルを明示したときだけ通常ルートの上へ`references/voice-skills.md`を読み込みます。指定がなければ外部ボイスは読み込みません。

このインターフェース契約は、操作やルートをまたいで固定の優先規則に従います。

| ルール軸 | 契約仕様 |
|---|---|
| 構造決定 | sepiaの物語・文書構造の判断が最優先。 |
| 手法の選択 | ボイス手法は選択的に適用する（1編あたり代表的な3–5手、簡素な型や事実が少ない場合はさらに絞る；定型の結末も意図的に崩すことがある）。 |
| レビュー診断 | reviewはボイスの既知のコストを報告するにとどめ、勝手に書き直さない。 |
| 均一性の監視 | 均一性に関する指摘は弱めない：ボイスを理由にメトロノーム調を許さない。 |
| 実務レジスタ | 実務ルートでは、文体レジスタは引き続き掲載先に合わせる。 |
| 競合の解決 | 直接の競合はユーザーへ確認を戻す。 |

> **注意：** ボイススキル・インターフェースは、厳格なミニマリズム標本を使った1件のブラインドレビュー実験に基づいています。動作例であり、実測に基づく根拠ではありません。

`references/voices/`には2つの内蔵プロファイルに加え、明示的な上書き権限を持つペルソナプロファイル形式を同梱しています。

| プロファイル | 対象ルート | 出典と特徴 | オプトインと呼び出し |
|---|---|---|---|
| ヘミングウェイ（`references/voices/hemingway.md`） | 小説および実務文書 | 小説は氷山理論による省略、実務文書はカンザスシティ・スター紙の規則を採用し、各手法に出典を明記 | 直接エントリ`/sepia-hemingway`（または`$sepia-hemingway`）。小説では「強めの脱AI」を求めた時点でオプトインとみなす（適用プロファイルと解除方法をsepiaが告知）。オプトインがない場合、小説のreviewは適性を知らせるだけで何も読み込まない。 |
| 台湾長編ジャーナリズム（`references/voices/tw-journalism.md`） | 実務ルートのみ | 非公開の人間側ジャーナリズム計測と精読から抽出した9つの語り型と手法 | オプトイン語句：`"apply the Taiwan journalism voice"`。ヘミングウェイと同じ規則に従う。 |
| ペルソナテンプレート（`references/voices/PERSONA-TEMPLATE.md`） | 著者定義 | 明示的な上書き権限を持つ単一著者の文体定義；`scripts/check_persona.py`で検証 | 著者自身が作成するプロファイル。テンプレートは`references/voices/PERSONA-TEMPLATE.md`。 |
| Nyaneko（`references/voices/personas/nyaneko.md`） | 実務ルートのみ | メンテナ自身のボイス仕様と実例から作成した内蔵コンパニオン・ボイス | オプトイン語句：`"apply persona Nyaneko"` または `「套用 persona Nyaneko」`。 |

### ペルソナを使って書く：簡単な手順

sepiaのルールが落とすのはAI特有の痕跡です。文章の温かみは別のところから来ます。「誰が誰に向けて話しているか」を書き手がわかっていることです。実測データはありませんが、このプロジェクト自身のリリースから一例を挙げます。v0.12.0のThreads投稿を、同じモデル・同じリリースノートで2回下書きしました。1回目は骨格（バージョン行、箇条書き、修正点、技術メモ、更新案内）をそのまま渡し、返ってきたのは穴埋めフォームでした。2回目に渡したのは立場です。「私はこのプロジェクトのメンテナで、いまv0.12.0を出したところだ。フォロワーに向けて自分の口調で話してほしい。構成は任せる」——それに、唯一の事実源となるリリースノートとプラットフォームの制約を添えると、メンテナがそのまま残した投稿になりました。その下書きをsepiaのreviewにかけたところ、痕跡は冒頭と末尾（経緯の前置き、格言めいた結び、いくつかの断定表現）に固まっており、refactorで中盤には触れず取り除けました。

うまくいった順序は次の通りです。

1. 最初に立場（アイデンティティ）を渡す。
2. 事実は分離し、唯一の情報源として渡す。
3. 制約はプラットフォーム上の制限だけにとどめ、構成はモデルに任せる。
4. 最後にsepiaで検査する。

```text
ツールは使わず、必要な情報は下の内容だけを使ってください。
私は〈誰〉で、〈誰〉に向けて〈いま起きたこと〉について書きます。私自身の口調で書いてください。構成は任せます。
プラットフォームの制約：〈文字数、マークアップ、メンション〉。
事実は下のnotesだけを使い、数値と識別子は必ず一致させてください。
===== notes =====
〈元ドキュメント〉
```

ペルソナプロファイルは、この立場を一度書き出しておき、以後のすべての文章をそこから始められるようにしたものです。読み手との関係、最初の一文の役割、温かみをどの事実に載せるか、絶対にやらないこと、そして本人の声で書かれた実例を含めます。テンプレートは`references/voices/PERSONA-TEMPLATE.md`、内蔵の`references/voices/personas/nyaneko.md`が実例になっており、プロファイル構造は検証スクリプトで検査できます。

```bash
python3 scripts/check_persona.py <file>
```

自分のプロファイルを書いてみてください。説明文より実例のほうが多くを伝えます。

## 文長のリズムと中国語キャリブレーション

表層スタイルパスでは文長の*ばらつき*を検査します。計測したすべての研究で方向性が一致する唯一の統語指標であり、英語でも中国語でも人間の文章のほうが段落内の文長分散が大きくなります。

| 統語指標 | 扱い | 実証根拠 |
|---|---|---|
| 文長のばらつき | 検査シグナル | 英語・中国語いずれの研究でも、人間の文章は段落内分散が一貫して高い。根拠と数値は[`research/rhythm-syntax.md`](research/rhythm-syntax.md)を参照。 |
| 平均文長 | 不採用 | コーパス間で測定方向が矛盾する。 |
| 句読点の数 | 不採用 | コーパス間で測定方向が矛盾する。 |
| 段落の長さ | 不採用 | コーパス間で測定方向が矛盾する。 |

中国語テキストでは`references/languages/zh.md`を読み込み、性質の異なる4つの根拠層でスタイルパスを調整します。

| 層／出典 | 根拠の性質 | コーパスと調整内容 |
|---|---|---|
| HC3 (2023) | 実測コーパス | 人間対機械の中国語コーパス基準。 |
| 繁体字中国語ジャーナリズム | 人間側の実証計測 | 社名非公開の台湾メディア1社による約10年分・約2,000本の記事（コーパス自体は非公開；要約は[`research/zh-news-corpus.md`](research/zh-news-corpus.md)）。 |
| 対照群 | 機械側の実証対照 | 3モデルによる合成記事119本。共通のベースプロンプトを使用し、1モデルのみ1行の差分を付与。 |
| 台湾の文章慣例 | 規範基準 | 公的基準と主要な合意に基づく台湾の文章慣例を短くまとめた規範セクション。 |

> **注意：** 3つの中国語実証データそれぞれの限界は`references/languages/zh.md`に明記しています。

## インストール

> **注意：** 以下のコマンドはすべて**ユーザースコープ**向けです。一度入れれば全プロジェクトで使えます。

### 任意のエージェント（Skills CLI、77+対応）

```bash
npx skills add Nanako0129/sepia -g     # -g = ユーザースコープ；デフォルトはプロジェクトスコープ
npx skills update sepia -g             # 更新
npx skills remove sepia -g             # アンインストール
```

[Skills CLI](https://skills.sh)が対応するエージェント（Cursor、Cline、Windsurf、Copilot、OpenCode、gooseなど）に一通り入れられます。プロンプトに従って対象を選んでください。下の5プラットフォーム以外での動作はこちらで試していませんが、本体はAgent Skills標準のプレーンなMarkdownなので、うまく動かなければissueを立ててください。

> **注意：** ここでの「検証済み」は、インストールが完了してsepiaのエントリが表示されることを指します。5つのネイティブプラグインインストーラはいずれも実機インストールで確認済みです（QwenPawはコントリビュータによる確認）。各エントリがドキュメント通りに動作するかまではプラットフォームごとに網羅検証していません。

### Claude Code

```bash
# インストール
claude plugin marketplace add Nanako0129/sepia
claude plugin install sepia@sepia --scope user

# 更新
claude plugin marketplace update sepia
claude plugin update sepia
```

> **ヒント：** セッション内で`/plugin install`ダイアログから入れる場合は、スコープ選択で**User**を選んでください。

### Codex

```bash
# インストール
codex plugin marketplace add Nanako0129/sepia
codex plugin add sepia@sepia

# 更新 — マーケットプレイスのスナップショットを更新し、再追加して新バージョンを取り込む
codex plugin marketplace upgrade sepia
codex plugin add sepia@sepia
```

### Grok Build

```bash
# インストール
grok plugin install Nanako0129/sepia --trust

# 更新
grok plugin update
```

Claude Code版のsepiaが既に入っていればGrokはそれも自動検出します。どちらの経路でも動作します。

### Antigravity

```bash
# GitHubから直接インストール
agy plugin install https://github.com/Nanako0129/sepia
```

### QwenPaw

```bash
# インストール：qwenpawはローカルディレクトリ（またはzip URL）を取るため先にcloneする；
# パッケージ内のskillsシンボリックリンクはclone内で解決される
git clone https://github.com/Nanako0129/sepia
qwenpaw plugin install ./sepia/.qwenpaw-plugin

# アンインストール
qwenpaw plugin uninstall sepia
```

> **注意：** コントリビュータがQwenPaw 2.2.1上で実機検証済み（#250、#289；メンテナ側では未再現）：インストールは完了し、同梱の`skills`シンボリックリンクは`shutil.copytree`によって実体ディレクトリへ展開され、`/sepia <text>`と`/sepia-write <text>`がいずれもホストのスキルディスパッチ経由でエージェントのターンを開始します。残り4エントリも同じディスパッチを使うため個別実行は行っていません。スキルを読み込めない場合（zipインストールやシンボリックリンク非対応のチェックアウト）はエラーを1件出力して何も登録しないため、git cloneからインストールしてください。

### プロジェクトスコープ（代替手段）

特定のリポジトリで独自にバージョンを固定したい場合は、`skills/sepia/`をそのリポジトリ内へ`.agents/skills/sepia`（Codex + Antigravity）または`.claude/skills/sepia`（Claude Code）としてコミットしてください。

## アンインストール

各ツールのネイティブコマンドを使います。

```bash
# Claude Code
claude plugin uninstall sepia@sepia --scope user

# Codex
codex plugin remove sepia@sepia

# Grok Build
grok plugin uninstall sepia

# Antigravity
agy plugin uninstall sepia

# QwenPaw
qwenpaw plugin uninstall sepia
```

## ディレクトリ構成

```text
sepia/
├── plugin.json              # Antigravity用パッケージ定義
├── skills/
│   ├── sepia/                # 正典スキル（Agent Skills標準）
│   │   ├── SKILL.md          # ルーティング、操作、調整ルール、ガードレール
│   │   └── references/       # パス定義、ルーブリック、フィンガープリント、領域別ルール、languages/zh.md、voice-skills（実験的）
│   ├── sepia-write/SKILL.md  # 単一操作に固定した薄いラッパー
│   ├── sepia-review/SKILL.md
│   ├── sepia-refactor/SKILL.md
│   ├── sepia-recreate/SKILL.md
│   └── sepia-hemingway/SKILL.md  # 内蔵ボイス付き小説write/refactor
├── .claude-plugin/          # Claude Code用パッケージ（plugin.json, marketplace.json）
├── .codex-plugin/           # Codex用パッケージ
├── .qwenpaw-plugin/         # QwenPaw用パッケージ（plugin.json, plugin.py, skillsシンボリックリンク）
├── .agents/                 # Codex/Antigravityワークスペース探索 + Antigravityワークフロー
└── research/                # 出典付きで整理した根拠ベース
```

## Star History

<a href="https://www.star-history.com/?repos=nanako0129%2Fsepia&type=date&legend=top-left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=nanako0129%2Fsepia&type=date&theme=dark&legend=top-left&sealed_token=tvzQmDPYfGPfGtBVAmiPEqqGYMMK8T1SUMAXlEaJL1B2Me9ZcXDPNjPj0qV3TVzyz-_uYj4Xh25L3X81y9pimzDevwlWTlJQKZr38HogEqXFAPRbtrv8NFnNCrguM2lvqNG5_DS_1W_8rttYAiJEOaGd1onyFf4NYmmQPGoHuwTyhiJDPdmiYOL3AOKK">
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=nanako0129%2Fsepia&type=date&legend=top-left&sealed_token=tvzQmDPYfGPfGtBVAmiPEqqGYMMK8T1SUMAXlEaJL1B2Me9ZcXDPNjPj0qV3TVzyz-_uYj4Xh25L3X81y9pimzDevwlWTlJQKZr38HogEqXFAPRbtrv8NFnNCrguM2lvqNG5_DS_1W_8rttYAiJEOaGd1onyFf4NYmmQPGoHuwTyhiJDPdmiYOL3AOKK">
    <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=nanako0129%2Fsepia&type=date&legend=top-left&sealed_token=tvzQmDPYfGPfGtBVAmiPEqqGYMMK8T1SUMAXlEaJL1B2Me9ZcXDPNjPj0qV3TVzyz-_uYj4Xh25L3X81y9pimzDevwlWTlJQKZr38HogEqXFAPRbtrv8NFnNCrguM2lvqNG5_DS_1W_8rttYAiJEOaGd1onyFf4NYmmQPGoHuwTyhiJDPdmiYOL3AOKK">
  </picture>
</a>

Nanako0129/sepiaのGitHub Star推移。

## 出典

リンク付きの完全な要約は[`research/`](research/)にあります。主な一次研究は以下の通りです。

| 出典 | 掲載先／識別子 |
|---|---|
| StoryScope | [arXiv:2604.03136](https://arxiv.org/abs/2604.03136) |
| LAMP | [CHI 2025](https://arxiv.org/abs/2409.14509) |
| Measuring AI Slop | [arXiv:2509.19163](https://arxiv.org/abs/2509.19163) |
| Reinhart et al. | [PNAS 2025](https://arxiv.org/abs/2410.16107) |
| Russell et al. | [ACL 2025](https://arxiv.org/abs/2501.15654) |
| NarraBench | [arXiv:2510.09869](https://arxiv.org/abs/2510.09869) |
| Echoes in AI | [PNAS 2025](https://arxiv.org/abs/2501.00273) |
| QUDsim | [COLM 2025](https://arxiv.org/abs/2504.09373) |
| Beguš | [2024](https://arxiv.org/abs/2310.12902) |
| Beyond Checkmate | [EMNLP 2025](https://arxiv.org/abs/2501.19301) |
| Nonaka & Perry | [2025](https://arxiv.org/abs/2510.18932) |
| Chakrabarty et al. | [2026](https://arxiv.org/abs/2510.13939) |
| Shan, Lee & Hao | [2026](https://arxiv.org/abs/2608.27855) |
| Rohrbacher et al. | [2026](https://arxiv.org/abs/2609.02482) |
| Sourati et al. | [2026](https://arxiv.org/abs/2502.11266) |

## 支援

sepiaは無料・アカウント不要で使えて、すべてのルールの裏付けとなる研究も公開しています。継続的にかかるのはメンテナの時間と2種類のモデル利用枠だけです。一次論文を読むリサーチエージェントに文献調査を任せる分と、リリース前に実モデルでルール変更をA/B小説比較やクロスプラットフォームのE2Eレビューにかける分に使います。Patreonから支援できます。

[![Support sepia on Patreon](https://img.shields.io/badge/Support_on_Patreon-FF424D?style=for-the-badge&logo=patreon&logoColor=white)](https://www.patreon.com/cw/Nanako0129/membership)

## ライセンス

MIT
