# TARSコンバートガイドライン (Conversion Guidelines) Version 1.0.0

[English](#english) | 日本語

このドキュメントは、既存のTTRPGルールブックをTARS（[TTRPG-AI 構造化記述標準仕様書 1.0.0](TARS_SPECIFICATION.md)）形式に変換する際の作業手順と注意点をまとめたものです。
**「抜け漏れなく、かつ原文にないルールを勝手に追加しない（幻覚を見ない）」** ことを最優先とします。

**変更の履歴**

- 1.0.0（2026-11-06）：Kataribe のリポジトリに収録する際に、TARS 本体 1.0.0 と tars-mcp の読み方に合わせて直した（版の表記、UID の書き方、`.md` での注釈と TODO の書き方、動的参照の名前、QA での `tars_validate` の使い方、特定のツールに依存した記述、作った TARS の扱い）
  - 同じ 1.0.0 のまま、システムの定義ファイル `tars-system.toon` の作り方（Step 2）と確かめ方（Step 6）、TARS の保存先での読み込みを足した
  - 同じ 1.0.0 のまま（2026-12-20）、TARS 本体がデータの書き方を toon-format の TOON（仕様 4.4）に改め、UID の区切りを `.` にしたのに合わせて、例と書き方を直した（Step 2、Step 3 の「TOON の書き方の注意」、Step 5、Step 6、Step B、Step D、第4章「古い書き方からの移行」）
  - 同じ 1.0.0 のまま（2026-12-23）、第4章に `-` を `_` に変えることと、そのために UID や id が重なったときは変換を止めることを足した

> **作った TARS の扱い**：自分の持っているルールブックから作った TARS は、自分で使うためのものです。平文の `*.toon` と `*.md` のまま、tars-mcp の TARS の保存先（一括起動アプリの「設定」。定義ファイル `tars-system.toon` が要る）や `extra_plugins` で読み込みます。権利者の許諾なく配布・公開しないでください。出版社が製品として配布する場合は、[TARS 配布形式](TARS_DISTRIBUTION_FORMAT.md)を使います。

## 1. コンバートの基本原則 (Principles)

1. **原文忠実 (Fidelity)**: ルールブックに書かれていることをそのまま構造化する。書かれていないことは「未定義 (Undefined)」または「GM裁量 (GM Discretion)」として明記し、勝手に創作しない。
2. **網羅性 (Completeness)**: どんなに些細なルールやデータも、必ずどこかのTARSファイルにマッピングする。
3. **分離 (Separation)**: 「ルール（メカニクス）」と「データ（数値・リスト）」を明確に分ける。
4. **抽象化 (Abstraction)**: 原文の文学的表現を排除し、「数値」「手順」「因果関係」のみを抽出する（プラグイン構築メタ仕様）。
5. **原子性の維持 (Atomicity)**: 大きな判定フローやロジックは、1つのUIDに詰め込まず、ポインタ（`@`）による連鎖で単一手順ごとに分割する。

## 2. コンバート手順 (Reference Workflow)

以下のステップに従って作業を進めてください。

### Step 1: 要素の抽出とリスト化 (Extraction)

まず原文を通読し、TARSの構成要素にマッピングするための「ソース要素リスト (Source Elements List)」を作成します。
このリストはコンバート作業の設計図となり、後の網羅性チェックに使用します。

**リスト化すべき項目**:

1. **用語 (Terms)**: ゲーム固有の用語（例: 「イテレーション」「行動回数」「ストレスチェック」）。
2. **ルール (Mechanics)**: 判定式、リソース変動、状態遷移などのロジック。
3. **データ (Data)**: スキル名、アイテム名、イベント表などのリストデータ。
4. **未定義項目 (Undefined)**: 明記されていないがプレイに必要な要素（例: 具体的な経験点テーブル）。

**作成成果物**: `source_elements.md`

### Step 2: UID設計とNamespaceの付与 (Design & Namespace)

`source_elements.md` で抽出した要素に対し、ユニバーサルUID命名規則に基づきNamespaceとID（UID）を割り当てます。
これを基準にファイル分割を行います。

| ジャンル (Namespace) | 記載すべき内容                             | ファイル種別例                          | TOON記述例                 |
| :------------------- | :----------------------------------------- | :-------------------------------------- | :------------------------- |
| `rule`             | 判定手順、計算式、進行フロー               | `rule_core.md`, `rule_combat.toon`  | `rule.combat.attack:`   |
| `table`            | 静的なデータ、マトリクス、リスト           | `data_events.md`, `data_weapons.toon` | `table.mod.difficulty:` |
| `entity`           | 世界内の実体、キャラクター、場所、アイテム | `character_template.md`, `items.toon` | `entity.pc.warrior_01:` |
| `meta`             | 管理情報、出典、用語変換・タグ定義         | `system_meta.md`                      | `meta.term.iteration:`  |

**UID の書き方**（tars-mcp が検査します）:

- 書式は `[genre].[category].[subcategory].[item_id]`。区切りは `.` で 3〜4 個（`rule.combat.attack` のように subcategory を省いてもよい）
- 各区切りに使える文字は、半角の英数字と `_` だけ。`-`、日本語、空白は使わない（日本語の名前は `name` キーに書く。`-` は `_` に置き換える）
- 最初の区切りのジャンルは `rule` / `table` / `entity` / `meta` のどれか
- `active`、`target`、`self`、`actor`、`current` は、実行時に決まる**動的参照**の名前です（例: `@entity.pc.active.stats.str` は「いま行動しているPCの筋力」）。これらを UID の区切りに使ったブロックは作らないでください（`entity.pc.active:` のようなブロックを作ると、動的参照と区別できなくなります）

**ファイルの種類**:

- `.toon`：ファイル全体が1つの TOON の文書。コメントは `#` で始まる行
- `.md`：```` ```toon ```` のコードブロックの中だけが TARS のデータ。1つのコードブロックに複数のブロックを書いてよい。コードブロックの外（見出し・説明・注記）は人のための文章で、データとしては読まれない（```` ```text ```` や、コードブロックの外に直接書いたブロックは読まれない）

**システムの定義ファイル**（[TARS 仕様書](TARS_SPECIFICATION.md) 4.3）: 変換したファイルを置くフォルダの最上位に、`tars-system.toon` を1つ作ります。この中の `id` がシステムの名前になり、シナリオの `rules` などにはこの名前を書きます。フォルダの名前を変えても、`id` は変わりません。

```toon
meta.system.definition:
  id: rqg
  name: RuneQuest
  tars_version: 1.0.0
  description: （任意）
```

- `id` は英小文字・数字・`.`・`_`・`-`（先頭は英小文字か数字、1〜64 文字）。ほかのシステムと重ならない名前にする
- `name` には人が読む名前を、`tars_version` には `1.0.0` を書く（コロンなどを含む名前はクォートする。例 `name: "RuneQuest: Roleplaying in Glorantha"`）
- UID `meta.system.definition` は定義ファイルのための予約です。ほかのファイルで使わないでください

### Step 3: TOONフォーマットへの変換実装 (Implementation in TOON)

設計したUIDに基づき、`.toon` ファイル、または Markdown ファイルの ```` ```toon ```` のコードブロックの中に、**TOON (Token-Oriented Object Notation)**（toon-format の TOON。[TARS 仕様書](TARS_SPECIFICATION.md) 2.2）でデータを実装します。

- **チェックリスト方式**: 実装したら `source_elements.md` の項目に `[x]` を付ける。
- **TOONへの変換**:
  - 表形式データは、従来のMarkdownの表ではなく、UIDのブロックの中のキー・バリュー（例: `easy: 6`）か、TOON の表形式（例: `rows[3]{roll,result}:`）に変換する。
  - 「XXページ参照」や「XXへ移行」は、原文表記をそのままにせず、必ず `@UID`（ポインタ参照）を用いた記述（例: `@rule.flow.action_success`）へと置き換える。人間用のルールブックのページは `source_ref` キーに残す（例: `source_ref: CoreRulebook_p.189`。複数あるときは配列 `source_ref[2]: p.189,p.201`）。
  - ルール処理で「能力値+スキル」のような判定がある場合は、`logic` キーに擬似コードや数式として簡潔に記述する。1つの `rule` ブロックに `logic` は1つだけにする（同じキーは2回書けない）。
- **TOON の書き方の注意**（toon-format の TOON の規則。詳しくは [TARS 仕様書](TARS_SPECIFICATION.md) 2.2）:
  - 書き方は `key: value`（コロンの後ろに空白1つ）。字下げは空白2つ。最上位のキーが UID で、その下に1段下げて中身を書く。
  - **コメントは行全体だけ**。`#` で始まる行だけがコメントになる。行の途中の `#`（例 `logic: 2d6  # TODO`）はコメントにならず、値の一部として読まれる。メモは独立した行に書く。
  - **クォートが要る値**: 半角のコロン `:`・カンマ `,`・`[ ]`・`{ }`・`"`・`\` を含む値、`-` か `#` で始まる値、数に見える値（`-20` など）、`true`・`false`・`null`、空の値、前後に空白がある値は、`"` で囲む。日本語の「、」「：」はそのままでよい。例: `example: "〈回避〉35%、修正+5: 出目87 → 92 で成功"`、`failure: "-20"`（数として扱いたいなら `failure: -20`）
  - **同じキーは2回書けない**。複数の値は配列にする: `tags[2]: pc,frontline`。要素がカンマを含むときはその要素をクォートし、長い要素は `- ` で1行ずつ書く:
    ```toon
    rule.rqg.experience.check:
      source_ref[2]:
        - "RQG_TARS_FULL/01_core_between_adventures.md#経験チェック"
        - "RQG/RQG_part_042.md#Between Adventures (冒険の幕間)"
    ```
  - 関連する値をまとめるときは `.` で区切ったキー（`stats.str: 16`、`mod.sartar: 10`）を使う。キーにはコロン・`-`・日本語を使わない。出目の表の行など、数字で始まるキーはクォートして書く（`"1-5": 何事もない`）。
  - 数に見える値は数として読まれる（`level: 5` は数）。文字列として扱いたいときはクォートする。
  - 改行を含む値は `"1行目\n2行目"` と書く（複数行の値の構文は無い）。
- **標準語マッピング**: ゲーム固有の造語（例: 「筋力(STR)」が「剛力(POW)」と呼ばれている場合など）は、内部判定用には極力TARS標準語（`strength`, `health` など）へと抽象化マッピングを行う。

### Step 4: 網羅性チェック (Coverage Check)

すべてのファイル作成後、`source_elements.md` を見直し、チェックが付いていない項目（実装漏れ）がないか確認します。
これにより、「スキル成長ルールの記述漏れ」などを防ぎます。

### Step 5: 未定義項目の処理 (Handling Undefined)

原文に明記がないが、プレイに必要な要素が見つかった場合：

- **NG**: AIが勝手にバランス調整してルールを作る（「品質 = 作業量 / 時間」など）。
- **OK**: 「GM裁量」とするか、ユーザーに確認を求める注釈を残す。
  - `.md` では、注釈は ```` ```toon ```` のコードブロックの**外**に書く（例 `> [!WARNING] Undefined in Source`）。コードブロックの外はデータとして読まれない
  - `.toon`（と、コードブロックの中）では、`# Undefined in Source: ...` のように独立した行のコメントで書く

### Step 6: QA検証 (Quality Assurance)

作成したファイル群がTARS 1.0.0 仕様に適合しているか、以下の基準で検証する。

1. **Token Density**: 冗長な記述や説明文が排除され、コンテキスト（文字数）が軽量化されているか。
2. **TOON Conformance**: 全てのファイルが TOON（仕様 4.4）として読めるか。クォートが要る値がクォートされているか。行の途中にコメントを書いていないか。同じ UID・同じキーが重複していないか（Step 3 の「TOON の書き方の注意」）。
3. **Referential Integrity**: 記述されたすべてのポインタ（`@UID`）が、他のどこかのファイル・ブロックに実在する有効なUIDを指しているか（デッドリンクがないか）。動的参照（`active` など）は対象外。
4. **Flat Structure**: インデントが深く複雑化していないか。フラットな「キー・バリュー」構造を保っているか。
5. **Atomicity (原子性)**: 1つの `rule` ブロックに大きすぎる分岐や処理が詰め込まれておらず、適切にポインタ連鎖で分割できているか。
6. **System Definition**: フォルダの最上位に定義ファイル `tars-system.toon` があり、`id`・`name`・`tars_version` が書かれているか。

**tars-mcp での確かめ方**: 作ったフォルダを TARS の保存先の下に置くか、tars-mcp の `extra_plugins` に登録し（[Kataribe の services/tars-mcp の README](https://github.com/Yasabihhagure/kataribe-aigm/blob/main/services/tars-mcp/README.md)。**準備中**で、まだ開けません）、`tars_validate` を呼びます。保存先では、定義ファイルが無い・書き方が誤っている・`id` がほかと重なるシステムは読まれず、`file_errors` や `notices` に理由が出ます（6）。TOON として読めない箇所・クォートが要るのに無い値・行の途中の `#`・コロン入りのキー・重複 UID（2）、解決できない参照（3）、UID の書き方の誤りが、ファイル名と行番号つきで返ります。1・4・5 は目で確かめます。

## 3. 実践的コンバート手順 (Practical Conversion Workflow)

大規模なルールブックを効率的かつ抜け漏れなくコンバートするための実践的なワークフローです。あらゆるTTRPGシステムに適用可能です。

### Step A: ソースファイルの特定とフェーズ分け

1. **関連ファイルの特定**: ファイル名の検索や全文検索（grep など、使っている AI エージェントの検索機能）を使って、特定のトピック（例：「戦闘」「魔法」「アイテム」）に関連するソーステキストファイルをすべて特定します。
2. **タスク管理**: `task.md` にフェーズ（Phase）を作成し、特定したソースファイルに基づき、作成すべきファイルリストをタスクとして登録します。

### Step B: データの抽出と統合 (Extraction & Synthesis)

ソースから新しいファイルを作成する際は、単なるコピー＆ペーストではなく、情報の統合を行います。

1. **TOON構造化**: TOONのブロック（最上位のキー `UID:`）単位でデータを整理し、キー・バリュー形式に落とし込みます。
2. **散在する情報の集約**:
   - あるルールが複数のページや章にまたがって記述されている場合、それらを論理的な1つのTopic・一連のポインタ連鎖にまとめます。
3. **クロスリファレンスの確認**:
   - 「XXページ参照」といった記述がある場合、その参照先がすでにコンバート済みか、これからコンバートするファイルに含まれるかを確認します。参照先には適切なUIDを振り、`@` でリンクさせます。
   - 重要な用語や固有名詞は全文検索で探し、訳語や定義の一貫性を保ちます。

### Step C: 網羅性の検証 (Coverage Verification)

ファイル作成後、以下の観点でチェックを行います。

1. **ソース対比**: ソースファイル（PDF抽出テキストなど）を開き、作成したファイルと見比べます。読み飛ばした段落や、記述漏れがないか確認します。
2. **リストの完全性**: 呪文、アイテム、モンスターなどのリストデータの場合、ソースにある項目がすべてTOONブロックとしてリストアップされているか数を数えて確認します（`tars_index` で UID の数を数えられます）。
3. **タスク更新**: 検証が完了して初めて、`task.md` のチェックボックスを `[x]` にします。

### Step D: 未解決事項のメモ (To-Do / FIXME)

コンバート中に不明点や、今は実装できない参照先（まだ作っていないファイルへのポインタなど）が見つかった場合：

- `# TODO:` または `# FIXME:` というTOONコメントを、**独立した行で**ブロック内に残します（`.toon` でも、`.md` の ```` ```toon ```` のコードブロックの中でも同じ）。
  ```toon
  rule.combat.attack:
    # TODO: 修正値を確認
    logic: 2d6 + @entity.pc.active.stats.str
  ```
  - 値の後ろに書いた `# TODO: ...` はコメントにならず、値の一部として読まれます（TOON のコメントは行全体だけ）。
- 必要に応じて `task.md` にサブタスクを追加し、忘れないようにします。

## 4. 古い書き方からの移行 (Migration)

2026-12-20 より前の TARS（`[rule:combat:attack]` の見出しと `key value` の行、`.md` の ```` ```text ```` のブロック）は、今の tars-mcp では読めません。手で書き換えず、変換スクリプト `tars-convert`（[Kataribe の packages/tarsx](https://github.com/Yasabihhagure/kataribe-aigm/tree/main/packages/tarsx)。**準備中**で、まだ開けません）で新しい書き方に移します。

- UID と `@参照` の `:` を `.` に、ブロックの中のコロン入りのキー（`stats:str`）をドット入りのキー（`stats.str`）に変える
- UID の区切りの `-` を `_` に変える（変えたものは報告する）。そのために別の UID と同じになるとき（`rule:a-b:c` と `rule:a_b:c`。ファイルをまたいでも）は、変換の前後の違いとして両方の場所を報告し、終了コード 1 にする。先に、どちらかの UID を変えてから変換し直す。scenario-mcp のシナリオの npc と map の id も同じ
- 同じキーの繰り返しと、キーだけの行＋字下げの行（リスト）を、配列にする。出目の表の行など、数字で始まるキーはクォートして残す
- クォートが要る値をクォートする。行の途中のコメントは、その行の上の独立した行に移す
- `.md` のブロックを ```` ```toon ```` のコードブロックに入れる。コードブロックの外の文章とコメントの中の `@参照` も新しい書き方にそろえる。閉じ忘れたコードブロック（開いたまま次の ```` ```text ```` が来る）は、直前の見出しの前で閉じて報告する。コードブロックの後ろに続けて書いた注釈（古い tars-mcp はキーとして読んでいた）は、データにせず文章として残して報告する
- 変換した結果は別のフォルダに書き出す（元のファイルは上書きしない）。書き出した後に読み直し、元と同じ中身（UID・キー・値・参照）になっているかを確かめて、違いを一覧にする

変換の後は、Step 6 のとおり `tars_validate` で確かめます。

---

# English

This is an English translation of the Japanese text above. If they differ, the Japanese text is authoritative.

**TARS Conversion Guidelines Version 1.0.0**

This document summarizes the work procedure and points of caution for converting an existing TTRPG rulebook into the TARS ([Standard Specification for Structured TableTop RPG Rules for AI, Version 1.0.0](TARS_SPECIFICATION.md)) format.
The top priority is **"no omissions, and no adding rules that are not in the original text (no hallucination)"**.

**Change history**

- 1.0.0 (2026-11-06): When including this in the Kataribe repository, revised it to match the TARS core 1.0.0 and the way tars-mcp reads files (version notation, how to write UIDs, how to write annotations and TODOs in `.md`, names of dynamic references, how to use `tars_validate` in QA, descriptions that depended on specific tools, handling of the TARS you create)
  - Still 1.0.0: added how to create the system definition file `tars-system.toon` (Step 2) and how to check it (Step 6), and loading from the TARS folder
  - Still 1.0.0 (2026-12-20): following the TARS core changing its data notation to toon-format's TOON (specification 4.4) and the UID separator to `.`, revised the examples and how to write (Step 2, "Notes on writing TOON" in Step 3, Step 5, Step 6, Step B, Step D, Chapter 4 "Migrating from the old notation")
  - Still 1.0.0 (2026-12-23): added to Chapter 4 that `-` is changed to `_`, and that the conversion stops when this makes UIDs or ids collide

> **Handling of the TARS you create**: A TARS made from a rulebook you own is for your own use. Load it as plain-text `*.toon` and `*.md` from tars-mcp's TARS folder (the launcher's Settings; the definition file `tars-system.toon` is required) or with `extra_plugins`. Do not distribute or publish it without the permission of the rights holder. When a publisher distributes it as a product, use the [TARS Distribution Format](TARS_DISTRIBUTION_FORMAT.md).

## 1. Basic Principles of Conversion (Principles)

1. **Fidelity**: Structure what is written in the rulebook as it is. Anything not written is explicitly marked as "Undefined" or "GM Discretion", and is never invented.
2. **Completeness**: Map even the most trivial rule or data to some TARS file without fail.
3. **Separation**: Clearly separate "rules (mechanics)" from "data (numbers and lists)".
4. **Abstraction**: Remove the literary expressions of the original text and extract only "numbers", "procedures", and "causal relationships" (plugin construction meta-specification).
5. **Atomicity**: Do not pack a large resolution flow or logic into one UID; split it into single procedures with a chain of pointers (`@`).

## 2. Conversion Procedure (Reference Workflow)

Proceed with the work by following the steps below.

### Step 1: Extraction and Listing (Extraction)

First read through the original text and create a "Source Elements List" for mapping to the components of TARS.
This list becomes the blueprint of the conversion work and is used for the later completeness check.

**Items to list**:

1. **Terms**: Game-specific terms (e.g., "iteration", "number of actions", "stress check").
2. **Rules (Mechanics)**: Logic such as resolution formulas, resource changes, and state transitions.
3. **Data**: List data such as skill names, item names, and event tables.
4. **Undefined items (Undefined)**: Elements that are not stated but are needed for play (e.g., a concrete experience point table).

**Deliverable**: `source_elements.md`

### Step 2: UID Design and Namespace Assignment (Design & Namespace)

For the elements extracted in `source_elements.md`, assign a Namespace and ID (UID) based on the Universal UID naming convention.
Split the files based on this.

| Genre (Namespace) | What to write                                          | Example file types                    | TOON example               |
| :------------------- | :----------------------------------------- | :-------------------------------------- | :------------------------- |
| `rule`             | Resolution procedures, formulas, progression flows | `rule_core.md`, `rule_combat.toon`  | `rule.combat.attack:`   |
| `table`            | Static data, matrices, lists               | `data_events.md`, `data_weapons.toon` | `table.mod.difficulty:` |
| `entity`           | In-world entities, characters, places, items | `character_template.md`, `items.toon` | `entity.pc.warrior_01:` |
| `meta`             | Management information, sources, term conversion and tag definitions | `system_meta.md`                      | `meta.term.iteration:`  |

**How to write UIDs** (checked by tars-mcp):

- The format is `[genre].[category].[subcategory].[item_id]`. The separator is `.`, with 3 to 4 segments (the subcategory may be omitted, as in `rule.combat.attack`)
- The only characters allowed in each segment are half-width alphanumerics and `_`. Do not use `-`, Japanese or spaces (write Japanese names in the `name` key; replace `-` with `_`)
- The first segment, the genre, must be one of `rule` / `table` / `entity` / `meta`
- `active`, `target`, `self`, `actor`, and `current` are the names of **dynamic references**, which are determined at run time (example: `@entity.pc.active.stats.str` means "the strength of the PC who is acting now"). Do not create blocks that use these as segments of a UID (if you create a block such as `entity.pc.active:`, it can no longer be distinguished from a dynamic reference)

**File types**:

- `.toon`: The whole file is one TOON document. Comments are lines starting with `#`
- `.md`: Only the inside of ```` ```toon ```` code blocks is TARS data. One code block may hold several blocks. Everything outside the code blocks (headings, explanations, notes) is text for people and is not read as data (```` ```text ```` blocks and blocks written directly outside a code block are not read)

**The system definition file** ([TARS Specification](TARS_SPECIFICATION.md) 4.3): create one `tars-system.toon` at the top level of the folder holding the converted files. Its `id` becomes the system's name, and you write this name in a scenario's `rules` and so on. Renaming the folder does not change the `id`.

```toon
meta.system.definition:
  id: rqg
  name: RuneQuest
  tars_version: 1.0.0
  description: (optional)
```

- `id` uses lowercase letters, digits, `.`, `_` and `-` (starting with a lowercase letter or a digit, 1 to 64 characters). Choose a name that does not overlap with other systems
- Write the human-readable name in `name`, and `1.0.0` in `tars_version` (quote a name that contains a colon or the like, e.g. `name: "RuneQuest: Roleplaying in Glorantha"`)
- The UID `meta.system.definition` is reserved for the definition file. Do not use it in other files

### Step 3: Implementation in TOON Format (Implementation in TOON)

Based on the designed UIDs, implement the data in **TOON (Token-Oriented Object Notation)** (toon-format's TOON; [TARS Specification](TARS_SPECIFICATION.md) 2.2) in `.toon` files or inside ```` ```toon ```` code blocks in Markdown files.

- **Checklist method**: Once something is implemented, mark its item in `source_elements.md` with `[x]`.
- **Conversion to TOON**:
  - Tabular data is converted, not into the conventional Markdown table, but into key-values inside a UID block (example: `easy: 6`) or into TOON's tabular form (example: `rows[3]{roll,result}:`).
  - Do not leave "see page XX" or "go to XX" as written in the original; always replace them with a description that uses `@UID` (pointer reference) (example: `@rule.flow.action_success`). The page of the human-readable rulebook is kept in the `source_ref` key (example: `source_ref: CoreRulebook_p.189`; when there are several, an array `source_ref[2]: p.189,p.201`).
  - When a rule process has a resolution such as "ability score + skill", write it concisely as pseudocode or a formula in the `logic` key. Use only one `logic` per `rule` block (the same key cannot be written twice).
- **Notes on writing TOON** (rules of toon-format's TOON; for details see [TARS Specification](TARS_SPECIFICATION.md) 2.2):
  - Write `key: value` (one space after the colon). Indent with two spaces. The top-level key is the UID, and its content is written one level below.
  - **Comments are whole-line only**. Only a line starting with `#` is a comment. A `#` in the middle of a line (e.g. `logic: 2d6  # TODO`) is not a comment; it is read as part of the value. Write notes on separate lines.
  - **Values that need quotes**: enclose in `"` any value that contains a half-width colon `:`, comma `,`, `[ ]`, `{ }`, `"` or `\`; that starts with `-` or `#`; that looks like a number (such as `-20`); that is `true`, `false` or `null`; that is empty; or that has leading or trailing spaces. Japanese 「、」「：」 can be written as they are. Examples: `example: "〈回避〉35%、修正+5: 出目87 → 92 で成功"`, `failure: "-20"` (write `failure: -20` if you want it treated as a number)
  - **The same key cannot be written twice**. Make multiple values an array: `tags[2]: pc,frontline`. When an element contains a comma, quote that element; write long elements one per line with `- `:
    ```toon
    rule.rqg.experience.check:
      source_ref[2]:
        - "RQG_TARS_FULL/01_core_between_adventures.md#経験チェック"
        - "RQG/RQG_part_042.md#Between Adventures (冒険の幕間)"
    ```
  - To group related values, use keys separated by `.` (`stats.str: 16`, `mod.sartar: 10`). Do not use colons, `-` or Japanese in keys. Write keys that start with a digit, such as the rows of a dice table, with quotes (`"1-5": nothing happens`).
  - A value that looks like a number is read as a number (`level: 5` is a number). Quote it if you want it treated as a string.
  - Write a value containing a line break as `"line 1\nline 2"` (there is no syntax for multi-line values).
- **Standard-term mapping**: Game-specific coined terms (e.g., when "Strength (STR)" is called "Might (POW)") should, as far as possible, be abstracted and mapped to TARS standard terms (`strength`, `health`, etc.) for internal resolution.

### Step 4: Coverage Check (Coverage Check)

After all files are created, review `source_elements.md` and confirm that there are no unchecked items (missed implementations).
This prevents things such as "omitting the skill growth rules".

### Step 5: Handling Undefined Items (Handling Undefined)

When you find an element that is not stated in the original text but is needed for play:

- **NG**: The AI makes up a rule by adjusting the balance on its own (such as "quality = amount of work / time").
- **OK**: Mark it as "GM discretion", or leave an annotation asking the user to confirm.
  - In `.md`, write the annotation **outside** the ```` ```toon ```` code block (e.g. `> [!WARNING] Undefined in Source`). Text outside code blocks is not read as data
  - In `.toon` (and inside code blocks), write it as a comment on its own line, such as `# Undefined in Source: ...`

### Step 6: QA Verification (Quality Assurance)

Verify that the created set of files conforms to the TARS 1.0.0 specification using the following criteria.

1. **Token Density**: Are verbose descriptions and explanatory text eliminated, and is the context (character count) lightweight?
2. **TOON Conformance**: Can every file be read as TOON (specification 4.4)? Are values that need quotes quoted? Is no comment written in the middle of a line? Are no UIDs or keys duplicated ("Notes on writing TOON" in Step 3)?
3. **Referential Integrity**: Does every pointer (`@UID`) that is written point to a valid UID that actually exists in some other file or block (no dead links)? Dynamic references (such as `active`) are excluded.
4. **Flat Structure**: Is the indentation kept from becoming deep and complicated? Is a flat "key-value" structure maintained?
5. **Atomicity**: Is each `rule` block free of overly large branches or processing, and properly split with a pointer chain?
6. **System Definition**: Is there a definition file `tars-system.toon` at the top level of the folder, with `id`, `name` and `tars_version` written?

**How to check with tars-mcp**: Place the created folder under the TARS folder, or register it in tars-mcp's `extra_plugins` ([README of services/tars-mcp in Kataribe](https://github.com/Yasabihhagure/kataribe-aigm/blob/main/services/tars-mcp/README.md); **in preparation**, not available yet), and call `tars_validate`. In the TARS folder, a system whose definition file is missing or malformed, or whose `id` overlaps with another, is not read, and the reason appears in `file_errors` or `notices` (6). It returns, with file names and line numbers, places that cannot be read as TOON, values that need quotes but have none, `#` in the middle of a line, keys containing colons, duplicate UIDs (2), unresolvable references (3), and mistakes in how UIDs are written. Check 1, 4 and 5 by eye.

## 3. Practical Conversion Workflow (Practical Conversion Workflow)

This is a practical workflow for converting a large rulebook efficiently and without omissions. It can be applied to any TTRPG system.

### Step A: Identifying Source Files and Dividing into Phases

1. **Identify the relevant files**: Use file name searches and full-text search (such as grep, i.e., the search functions of the AI agent you are using) to identify all the source text files related to a specific topic (e.g., "combat", "magic", "items").
2. **Task management**: Create phases (Phase) in `task.md`, and register the list of files to be created as tasks based on the identified source files.

### Step B: Extraction and Synthesis (Extraction & Synthesis)

When creating a new file from the source, do not simply copy and paste; integrate the information.

1. **TOON structuring**: Organize the data in units of TOON blocks (top-level keys `UID:`) and break it down into key-value form.
2. **Gathering scattered information**:
   - When a rule is described across multiple pages or chapters, combine them into one logical Topic, a single chain of pointers.
3. **Checking cross-references**:
   - When there is a description such as "see page XX", check whether the referenced item has already been converted or is included in a file that is yet to be converted. Assign an appropriate UID to the referenced item and link to it with `@`.
   - Search for important terms and proper nouns with full-text search, and keep the translations and definitions consistent.

### Step C: Coverage Verification (Coverage Verification)

After creating the files, check from the following viewpoints.

1. **Comparison with the source**: Open the source file (such as text extracted from a PDF) and compare it with the file you created. Check that there are no paragraphs you skipped and no omissions in the description.
2. **Completeness of lists**: For list data such as spells, items, and monsters, count and confirm that every item in the source is listed as a TOON block (you can count the number of UIDs with `tars_index`).
3. **Task update**: Only after the verification is complete, mark the checkboxes in `task.md` with `[x]`.

### Step D: Notes on Unresolved Matters (To-Do / FIXME)

When you find something unclear during conversion, or a reference that cannot be implemented now (such as a pointer to a file that has not yet been created):

- Leave a TOON comment such as `# TODO:` or `# FIXME:` inside the block, **on its own line** (the same in `.toon` and inside ```` ```toon ```` code blocks in `.md`).
  ```toon
  rule.combat.attack:
    # TODO: Check the modifier
    logic: 2d6 + @entity.pc.active.stats.str
  ```
  - A `# TODO: ...` written after a value is not a comment; it is read as part of the value (TOON comments are whole-line only).
- If necessary, add subtasks to `task.md` so that you do not forget.

## 4. Migrating from the Old Notation (Migration)

TARS made before 2026-12-20 (`[rule:combat:attack]` headings with `key value` lines, and ```` ```text ```` blocks in `.md`) cannot be read by the current tars-mcp. Do not rewrite them by hand; move them to the new notation with the conversion script `tars-convert` ([packages/tarsx in Kataribe](https://github.com/Yasabihhagure/kataribe-aigm/tree/main/packages/tarsx); **in preparation**, not available yet).

- It changes the `:` in UIDs and `@references` to `.`, and keys containing colons inside blocks (`stats:str`) to dotted keys (`stats.str`)
- It changes `-` in UID segments to `_` (and reports what it changed). When this makes a UID the same as another (`rule:a-b:c` and `rule:a_b:c`, even across files), it reports both places as a difference between before and after the conversion and ends with exit code 1. Change one of the UIDs first, then convert again. The same applies to the npc and map ids of scenario-mcp scenarios
- It turns repeated keys, and key-only lines with indented lines (lists), into arrays. Keys that start with a digit, such as the rows of a dice table, are kept with quotes
- It quotes values that need quotes, and moves comments in the middle of a line to a separate line above it
- It puts the blocks of `.md` into ```` ```toon ```` code blocks. It also changes the `@references` in the text outside code blocks and in comments to the new notation. A code block left unclosed (another ```` ```text ```` starts while it is open) is closed just before the heading that precedes that next block, and reported. An annotation written right after a code block (which the old tars-mcp read as a key) is not made into data but kept as text, and reported
- It writes the result to a separate folder (it does not overwrite the original files). After writing, it reads the result back, checks that it has the same content as the original (UIDs, keys, values, references), and lists any differences

After the conversion, check with `tars_validate` as in Step 6.
