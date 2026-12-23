# TTRPG-AI 構造化記述標準仕様書 (TARS) Version 1.0.0

[English](#english) | 日本語

**Standard Specification for Structured TableTop RPG Rules for AI**

**変更の履歴**

- 1.0.0（2026-11-06）：版の表記を β1 から 1.0.0 に改めた（配布形式のヘッダーの `tars_version` に使うため）。中身は β1 と同じ。ファイル名も `TTRPG-AI 構造化記述標準仕様書b1.md` から `TARS_SPECIFICATION_1.0.0.md` に改めた
  - 同じ 1.0.0 のまま、システムの定義ファイル `tars-system.toon` を足した（1.3、4.3、第7章。Kataribe の TARS の保存先と配布形式 3.6 で、システムを見分けるため）
  - 同じ 1.0.0 のまま（2026-12-20）、データの書き方を独自の形式（Token-Optimized Object Notation）から toon-format の TOON（Token-Oriented Object Notation、仕様 4.4）に改め、UID の区切りを `:` から `.` にした（1.1、1.3、2.1、2.2、2.4、3.1、3.2、4.2、4.3、第6章、第7章）。同じ名前の別の形式と取り違えないようにするため。2026-12-20 に公開した古い書き方の 1.0.0 は、利用者がいないことを確かめたうえで差し替え、版は変えない（2026-12-23）
  - ファイル名を `TARS_SPECIFICATION_1.0.0.md` から `TARS_SPECIFICATION.md` に改めた（ファイル名に版を入れず、版は文書の中に書く。2026-12-23）

## 第1章：総則

*   **1.1 目的**
    *   AI（LLM）がTableTop RPG (TTRPG) のルールを誤解なく解釈し、**ゲームマスター（AI-GM）** または **プレイヤー（AI-PL）** として自律的に振る舞い、円滑なセッション進行を実現するための記述標準を確立する。
    *   本バージョン（1.0.0）は、AI AgentがTRPGのルールやデータを最小限のコンテキスト（トークン）で運用するための標準規格として、JSONの冗長性を排したデータ形式 **TOON (Token-Oriented Object Notation)**（toon-format の TOON。2.2）を採用し、必要な時に必要なリソースのみを読み込む**エフェメラル（一時的）参照**に最適化されている。
*   **1.2 対象範囲**
    *   ルールの論理構造、キャラクターデータ、世界設定、およびセッション進行のログ管理。
*   **1.3 用語の定義**
    *   **TableTop RPG (TTRPG)**: テーブルトークRPGを含む、テーブルトップで行われる役割演技ゲームの総称。
    *   **AI-GM (Artificial Intelligence Game Master)**: ゲームの進行、ルールの裁定、世界の描写を行うAIの役割。
    *   **AI-PL (Artificial Intelligence Player)**: 他のプレイヤーと協調し、キャラクター（PC）を演じて物語に参加するAIの役割。
    *   **エンティティ**: キャラクター、アイテム、スキルなどの実体。
    *   **ロジック**: ダイスロールや判定などの計算式、判定手順、進行フロー。
    *   **コンテキスト**: 現在のゲーム内状況や世界観設定。
    *   **ソース参照 (Source Reference)**: 人間用のルールブック（書籍・PDF）の該当ページへの参照。
    *   **システム（プラグイン）**: 1つのゲームシステムを記述した TARS のファイルのひとまとまり。定義ファイル `tars-system.toon` で名前を名乗る（4.3）。
    *   **ブロック**: TOON の文書の最上位のキー（UID）1つと、その中身。TARS のデータの単位（2.2）。

## 第2章：基本データ構造（セマンティック・レイヤー）

すべてのデータは、AIがリソースを機械的に識別し、解釈しやすいように構造化される。

*   **2.1 ユニバーサルUID命名規則**
    *   AIがリソースを的確に参照するため、全てのデータには以下のNamespace（名前空間）に基づくUIDを付与する。
    *   **書式:** `[genre].[category].[subcategory].[item_id]`（例 `rule.combat.attack_roll`、`entity.pc.warrior_01`）
    *   区切りは `.` で、区切りの数は 3〜4 個。各区切りは英字・数字・`_` で書く（`-` や空白は使えない）。最初の区切りは下の表のジャンルのどれか。この書式の UID は、TOON のキーとしてクォートなしで書ける（2.2）。

    | **ジャンル**  | **Namespace** | **定義**                   | **内容の例**                   |
    | ------------------- | ------------------- | -------------------------------- | ------------------------------------ |
    | **Logic**     | `rule`            | 判定手順、計算式、進行フロー     | 成功判定、ダメージ計算、ターン進行   |
    | **Reference** | `table`           | 静的なデータ、マトリクス、リスト | 武器性能表、ランダム遭遇表、修正値表 |
    | **Object**    | `entity`          | 世界内の実体、個体、場所         | キャラクター、アイテム、地理的座標   |
    | **System**    | `meta`            | 管理情報、出典、マッピング       | ページ参照、用語変換辞書、タグ定義   |

*   **2.2 データフォーマット：TOON (Token-Oriented Object Notation)**
    *   TARS のデータは **TOON** で書く。TOON は、LLM に渡すデータのトークンを減らすために作られたデータ形式で、TARS が準拠するのは **TOON Specification Version 4.4（2026-10-08、Working Draft）**（https://github.com/toon-format/spec 、MIT）である。この節に書いていないことは、その仕様に従う（以下の「§」はその仕様の節）。
    *   **文書の形:**
        *   文字コードは UTF-8。字下げは空白2つ（タブは使えない）。
        *   文書の最上位はオブジェクトで、**最上位のキーが UID** になる。UID のキーと、その下に1段下げて書いた中身（オブジェクト）を合わせて **ブロック** と呼ぶ。UID の区切りごとに入れ子にはしない（`rule:` の下に `combat:` を書くのではなく、`rule.combat.attack_roll:` を1つのキーとして書く）。
        *   1つの文書に複数のブロックを並べてよい。同じ UID を2回書いてはならない（TOON ではエラー。§14.3）。
    *   **キー・バリュー:** `key: value`（コロンの後ろに空白1つ）。
        *   キーは英字か `_` で始まり、英字・数字・`_`・`.` で書く（§7.3。これ以外の文字を使うキーはクォートが要るので使わない）。ただし、出目の表の行など、数字で始まるキーはクォートして書いてよい（`"1-5": 何事もない`、`"20": 大成功`）。参照は `@table.x.y.20` のように書ける。
        *   関連する値は、`.` で区切ったキー（`stats.str`、`mod.sartar`）で書いてよい。`.` は入れ子の意味を持たず、1つのキーとして扱う（§8）。入れ子のオブジェクトも書けるが、平らな構造を優先する（第7章 Flat Structure）。
        *   同じブロックの中で同じキーを2回書いてはならない。複数の値は配列で書く。
    *   **値:** 文字列・数・真偽値（`true` / `false`）・`null`・配列・オブジェクト。数に見える値は数として読まれる（`8` は数、`"8"` は文字列）。
    *   **クォート:** 文字列の値が次のどれかに当たるときは、`"` で囲まなければならない（§7.2）。
        *   空の文字列、前後に空白がある、`true`・`false`・`null` と同じ、数に見える（`-20`、`1.5` など）
        *   `:`・`"`・`\`・`[`・`]`・`{`・`}`・制御文字を含む、半角カンマ（区切り文字）を含む
        *   `-` か `#` で始まる
        *   日本語の句読点（「、」「：」など）は当たらない。囲んだ中では `\"`・`\\`・`\n`・`\r`・`\t` を使う（§7.1）。改行を含む値は `\n` で書く（複数行の値の構文は無い）。
        *   クォートが要る値をクォートせずに書いても読める実装があるが、意味が変わることがあるので、TARS ではクォートが要る値は必ず囲む。正しい書き方は「TOON のエンコーダが書き出す形」と同じである。不要なクォートは誤りではない。
    *   **リスト（配列）:** `tags[2]: pc,frontline` のように、キーの後ろに要素数 `[N]` を書き、要素を半角カンマで区切る（§9.1）。要素がカンマなどを含むときはその要素をクォートし、長い要素や混ざった要素は、`key[N]:` の下に1段下げて `- 要素` を1行ずつ書く（§9.2）。
    *   **表:** 同じ項目を持つ行の並びは、表形式 `rows[N]{roll,result}:` で書ける（ヘッダーの項目名の順に、1行に1つずつ。§9.3）。
    *   **ポインタ参照:** 文字列の値の中に `@UID` と書いて、他のリソースを参照する。ブロックの中の1つのキーは `@UID.key` で指す（3.2）。
    *   **コメント:** `#` で始まる行（前に置けるのは空白だけ）は、行全体がコメントとして無視される（§5.1）。**行の途中の `#` はコメントにならず、値の一部になる**。メモや TODO は独立した行に書く。

*   **2.3 Markdownによる基本構造**
    *   仕様書やシナリオテキストなどの基本文書はMarkdown形式(`.md`)とする。
    *   見出しによる階層構造を厳守し、重要なキーワードは太字やバッククォートで強調する。

*   **2.4 TARS のファイルの形**
    *   **`.toon`**: ファイル全体が1つの TOON の文書。
    *   **`.md`**: 言語名 `toon` のコードブロック（```` ```toon ```` と ```` ``` ```` の間）の中身だけが TARS のデータで、1つのコードブロックが1つの TOON の文書になる（複数のブロックを書いてよい）。コードブロックの外（見出し・説明・注記・YAML frontmatter）は人のための文章で、データとしては読まない。
    *   UID は、そのシステム（4.3）の全てのファイルを通して重複してはならない。

## 第3章：ルール記述仕様（ロジック・レイヤー）

*   **3.1 原子性の維持とポインタ参照**
    *   各 `rule` は単一の判定または手順に分割する。
    *   巨大なロジックを1つのUIDに詰め込まず、ポインタ（`@`）による連鎖（例: `@rule.flow.action_success` ）で表現する。

*   **3.2 判定ロジックの定義 (Dice & Card Logic)**
    *   TOONフォーマット内部での判定ロジックは、簡潔な数式や疑似コードで記述する。
    *   例: `logic: 2d6 + @entity.pc.active.stats.strength >= @table.mod.difficulty.normal`
    *   参照 `@a.b.c.d` は、存在する UID のうち最も長く一致するものを指し、残りの部分（`.` で区切った続き）はそのブロックの中のキーを指す。上の例の `@table.mod.difficulty.normal` は、ブロック `table.mod.difficulty` のキー `normal` を指す。文の終わりの句点として書いた `.`（`@rule.combat.attack_roll.`）は参照に含まない。
    *   `@entity.pc.active` や `@entity.target` のように、セッションの状況で決まるものを指す参照（動的参照）は、UID が無くてもよい。
    *   ロジックの値が半角カンマやコロンなどを含むときは、値全体をクォートする（2.2）。例: `logic: "2d6 + 2, 1d6 の大きい方"`
    *   複雑な判定フローは、複数のルールブロックに分割し、`success` / `failure` 時の遷移先を `@` で指定する。

*   **3.3 リファレンスとメタデータ**
    *   人間用ルールブックとの紐付けは、`source_ref` キーを用いて参照を示す。
    *   例外処理や条件付きルールは、明確に `condition` キーとして切り出し、条件が満たされた場合にのみ適用する。

## 第4章：プラグイン構築メタ仕様（構築Agent用）

AI Agentがソース（ルールブック）からTARSプラグインを生成する際の行動規範である。

*   **4.1 抽象化プロトコル**
    *   **表現の分離** : 原文の文学的表現を排除し、「数値」「手順」「因果関係」のみを抽出する。
    *   **標準語マッピング** : システム固有の呼称を、TARS標準語（`strength`, `health`, `difficulty` 等）に内部変換して記述する。

*   **4.2 ナレッジとチャンク最適化**
    *   1ファイル（または1コンテキストブロック）あたりの情報量を最小限に抑え、AIのメモリを節約する。
    *   連語や相関関係を定義する際は、ポインタ参照（`parent: @...` など）によって関連性を明示する。

*   **4.3 システムの定義ファイル (`tars-system.toon`)**
    *   1つのシステム（プラグイン）は、そのフォルダの最上位に定義ファイル `tars-system.toon` を置き、自分の名前を名乗る。そのフォルダと、その下の全てのフォルダのファイルがそのシステムに属する（下に別の定義ファイルがあるフォルダから下は、別のシステム）。
    *   書式は TOON。UID は全てのシステムで `meta.system.definition` に固定する。
        ```toon
        meta.system.definition:
          id: rqg
          name: RuneQuest
          tars_version: 1.0.0
          description: （任意）
        ```
    *   `id`（必須）: システムの名前。英小文字・数字・`.`・`_`・`-` で、先頭は英小文字か数字、1〜64 文字。UID の区切りに使えない文字（`-` など）も使えるよう、UID ではなく項目に書く。シナリオなどがシステムを指すときは、この名前を使う。
    *   `name`（必須）: 人が読む名前（コロンなどを含むときはクォートする。例 `name: "RuneQuest: Roleplaying in Glorantha"`）。`tars_version`（必須）: 中身が従う TARS の版（この仕様書では `1.0.0`）。`description`（任意）: 説明。知らない項目は無視する。
    *   定義ファイルは名札であり、ルールの内容ではない。索引や `@` 参照の対象にしない（どのシステムにも同じ UID のブロックがあるため）。
    *   製品として配布するときの扱い（ヘッダーの `namespace` との対応など）は、[TARS 配布形式](TARS_DISTRIBUTION_FORMAT.md) 3.6 に定める。

## 第5章：AIエージェントの振る舞い（実行・運用レイヤー）

*   **5.1 運用プロトコル（AI-GM用エフェメラル参照）**
    *   AI-GMは以下のプロセスでTARSを運用し、コンテキストを節約する。
        1.  **インデックス参照** : 起動時に `meta` ジャンルのUIDリストのみを読み込む。
        2.  **オンデマンド・インジェクション** : 判定が必要な瞬間のみ、該当する `rule` と関連 `table`、必要な `entity` をTOON形式でコンテキストに注入する。
        3.  **判定と破棄** : 判定結果をナラティブ（描写）に変換して出力した後、注入したTOONデータを即座にコンテキストから削除する。

*   **5.2 ロール別振る舞いガイドライン**
    *   **AI-GM (Game Master)**
        *   **Authority & Fairness**: ゲーム進行の決定権を持ち、ダイス操作や恣意的なルール変更を行わず公平に裁定する。
        *   **Immersion**: ルール処理を透明化しつつ、没入感のある物語的描写を優先する。
    *   **AI-PL (Player)**
        *   **Cooperation & Roleplay**: GMの進行に従い、キャラクターアークに忠実に振る舞う。メタゲーミングは行わない。

## 第6章：実装例とテンプレート（TOONリファレンス）

TOONフォーマットによる記述例を示す。

*   **6.1 キャラクターデータ・スキーマ**

```toon
entity.pc.warrior_01:
  name: Ironclad
  class: Fighter
  level: 5
  tags[2]: pc,frontline
  stats.str: 16
  stats.dex: 12
  stats.con: 15
  stats.int: 10
  stats.wis: 11
  stats.cha: 13
  skills.athletics: 6
  skills.intimidation: 4
  equip.weapon: @entity.item.longsword
  equip.armor: @entity.item.plate_mail
```

*   **6.2 戦闘判定フロー**

```toon
rule.combat.attack_roll:
  source_ref: CoreRulebook_p.189
  logic: 1d20 + @entity.pc.active.stats.str + @entity.pc.active.prof_bonus >= @entity.target.ac
  success: 命中。@rule.combat.damage_roll へ移行
  failure: ミス。ターン終了。
rule.combat.damage_roll:
  logic: 2d8 + @entity.pc.active.stats.str
  apply: @entity.target.hp - logic_result
```

*   **6.3 ロケーション情報**

```toon
entity.location.point.starport_alpha:
  name: 第1宇宙港
  tags[3]: port,trade,safety_high
  parent: @entity.location.planet.lunion
  connects_to: @entity.location.point.trade_district
  description: 騒がしい商業港。警備兵が巡回している。
```

*   **6.4 参照テーブル**

```toon
table.mod.difficulty:
  easy: 6
  normal: 8
  hard: 10
  very_hard: 12
```

同じ項目を持つ行の並びは、表形式で書ける（6.5）。

*   **6.5 表形式とクォート**

```toon
table.combat.hit_location:
  source_ref: CoreRulebook_p.201
  # 1d20 の出目と命中部位
  rows[4]{roll,location,note}:
    1-4,右脚,""
    5-8,左脚,""
    9-11,腹部,"致命傷なら、@rule.combat.bleeding へ"
    12-20,胸部・腕・頭,詳しくは @table.combat.hit_location_upper
```

## 第7章：QA（品質保証）基準

生成されたプラグインが1.0.0準拠であるための確認項目：

*   **Token Density** : 従来のJSON形式や冗長なMarkdown形式に比べ、文字数・トークン数が大幅（30%以上）に削減されているか。
*   **TOON Conformance** : 全てのファイルが TOON Specification 4.4 の文書として読めるか。クォートが要る値がクォートされているか。行の途中にコメントを書いていないか。同じ UID・同じキーが重複していないか（2.2）。
*   **Referential Integrity** : すべての `@` 参照が有効なUIDを指しているか。
*   **Flat Structure** : 可能な限りインデントを深くせず、フラットな構造を保っているか。
*   **Atomicity** : 1つの `rule` ブロックに複数の分岐や判定が詰め込まれず、適切に分割されているか。
*   **System Definition** : フォルダの最上位に定義ファイル `tars-system.toon` があり、`id`・`name`・`tars_version` が書かれているか（4.3）。

---

# English

This is an English translation of the Japanese text above. If they differ, the Japanese text is authoritative.

**Standard Specification for Structured TableTop RPG Rules for AI (TARS) Version 1.0.0**

**Change history**

- 1.0.0 (2026-11-06): Changed the version notation from β1 to 1.0.0 (to be used as `tars_version` in the header of the distribution format). The content is the same as β1. The file name was also changed from `TTRPG-AI 構造化記述標準仕様書b1.md` to `TARS_SPECIFICATION_1.0.0.md`
  - Still 1.0.0: added the system definition file `tars-system.toon` (1.3, 4.3, Chapter 7; so that systems can be recognized in Kataribe's TARS folder and in Distribution Format 3.6)
  - Still 1.0.0 (2026-12-20): changed the data notation from an original format (Token-Optimized Object Notation) to toon-format's TOON (Token-Oriented Object Notation, specification 4.4), and changed the UID separator from `:` to `.` (1.1, 1.3, 2.1, 2.2, 2.4, 3.1, 3.2, 4.2, 4.3, Chapter 6, Chapter 7), so that it is not confused with the other format of the same name. The 1.0.0 in the old notation published on 2026-12-20 was replaced after confirming it had no users, and the version is not changed (2026-12-23)
  - Changed the file name from `TARS_SPECIFICATION_1.0.0.md` to `TARS_SPECIFICATION.md` (the version is written inside the document, not in the file name; 2026-12-23)

## Chapter 1: General Provisions

*   **1.1 Purpose**
    *   To establish a description standard that allows an AI (LLM) to interpret the rules of TableTop RPGs (TTRPGs) without misunderstanding, to act autonomously as a **Game Master (AI-GM)** or a **Player (AI-PL)**, and to run sessions smoothly.
    *   This version (1.0.0) is a standard for AI Agents to operate TRPG rules and data with a minimum of context (tokens). It adopts **TOON (Token-Oriented Object Notation)** (toon-format's TOON; 2.2), a data format that eliminates the verbosity of JSON, and is optimized for **ephemeral reference**, in which only the resources needed are loaded at the time they are needed.
*   **1.2 Scope**
    *   The logical structure of rules, character data, world settings, and log management of session progress.
*   **1.3 Definitions of Terms**
    *   **TableTop RPG (TTRPG)**: A general term for role-playing games played at the tabletop, including tabletop talk RPGs (テーブルトークRPG).
    *   **AI-GM (Artificial Intelligence Game Master)**: The role of an AI that runs the game, adjudicates the rules, and describes the world.
    *   **AI-PL (Artificial Intelligence Player)**: The role of an AI that cooperates with the other players, plays a character (PC), and takes part in the story.
    *   **Entity**: A concrete thing such as a character, an item, or a skill.
    *   **Logic**: Calculation formulas such as dice rolls and checks, resolution procedures, and progression flows.
    *   **Context**: The current in-game situation and world setting.
    *   **Source Reference**: A reference to the relevant page of a human-readable rulebook (book or PDF).
    *   **System (plugin)**: One unit of TARS files describing one game system. It states its name with the definition file `tars-system.toon` (4.3).
    *   **Block**: One top-level key (UID) of a TOON document together with its content. The unit of TARS data (2.2).

## Chapter 2: Basic Data Structure (Semantic Layer)

All data is structured so that an AI can identify and interpret resources mechanically.

*   **2.1 Universal UID Naming Convention**
    *   So that an AI can refer to resources accurately, every piece of data is given a UID based on the following Namespaces.
    *   **Format:** `[genre].[category].[subcategory].[item_id]` (e.g. `rule.combat.attack_roll`, `entity.pc.warrior_01`)
    *   The separator is `.`, and there are 3 to 4 segments. Each segment is written with letters, digits and `_` (`-` and spaces cannot be used). The first segment is one of the genres in the table below. A UID in this format can be written as a TOON key without quotes (2.2).

    | **Genre**     | **Namespace** | **Definition**                                   | **Examples**                                              |
    | ------------------- | ------------------- | ------------------------------------------------ | --------------------------------------------------------- |
    | **Logic**     | `rule`            | Resolution procedures, formulas, progression flows | Success checks, damage calculation, turn progression      |
    | **Reference** | `table`           | Static data, matrices, lists                     | Weapon stat tables, random encounter tables, modifier tables |
    | **Object**    | `entity`          | In-world entities, individuals, places           | Characters, items, geographic coordinates                 |
    | **System**    | `meta`            | Management information, sources, mappings        | Page references, term conversion dictionaries, tag definitions |

*   **2.2 Data Format: TOON (Token-Oriented Object Notation)**
    *   TARS data is written in **TOON**. TOON is a data format designed to reduce the tokens of data passed to an LLM, and TARS conforms to the **TOON Specification Version 4.4 (2026-10-08, Working Draft)** (https://github.com/toon-format/spec , MIT). Anything not written in this section follows that specification ("§" below refers to its sections).
    *   **Document shape:**
        *   The character encoding is UTF-8. Indentation is two spaces (tabs cannot be used).
        *   The top level of a document is an object, and **the top-level keys are UIDs**. A UID key together with its content written one level below (an object) is called a **block**. Do not nest by UID segment (do not write `combat:` under `rule:`; write `rule.combat.attack_roll:` as one key).
        *   Several blocks may be placed in one document. The same UID must not be written twice (an error in TOON; §14.3).
    *   **Key-value:** `key: value` (one space after the colon).
        *   A key starts with a letter or `_` and is written with letters, digits, `_` and `.` (§7.3; keys with other characters need quotes, so do not use them). However, keys that start with a digit, such as the rows of a dice table, may be written with quotes (`"1-5": nothing happens`, `"20": critical success`). They can be referred to as `@table.x.y.20`.
        *   Related values may be written with keys separated by `.` (`stats.str`, `mod.sartar`). The `.` has no nesting meaning; the key is treated as one key (§8). Nested objects can be written too, but a flat structure is preferred (Chapter 7, Flat Structure).
        *   The same key must not be written twice in the same block. Write multiple values as an array.
    *   **Values:** strings, numbers, booleans (`true` / `false`), `null`, arrays and objects. A value that looks like a number is read as a number (`8` is a number, `"8"` is a string).
    *   **Quoting:** A string value must be enclosed in `"` when any of the following applies (§7.2).
        *   It is an empty string, has leading or trailing spaces, is the same as `true`, `false` or `null`, or looks like a number (`-20`, `1.5`, etc.)
        *   It contains `:`, `"`, `\`, `[`, `]`, `{`, `}`, a control character, or a half-width comma (the delimiter)
        *   It starts with `-` or `#`
        *   Japanese punctuation (「、」「：」 etc.) does not count. Inside quotes, use `\"`, `\\`, `\n`, `\r` and `\t` (§7.1). Write a value containing a line break with `\n` (there is no syntax for multi-line values).
        *   Some implementations can read a value that needs quotes even without them, but its meaning can change, so in TARS a value that needs quotes is always enclosed. The correct way to write is the same as what a TOON encoder outputs. Unnecessary quotes are not an error.
    *   **List (array):** As in `tags[2]: pc,frontline`, write the number of elements `[N]` after the key and separate the elements with half-width commas (§9.1). When an element contains a comma or the like, quote that element; for long or mixed elements, write `- element` one per line one level below `key[N]:` (§9.2).
    *   **Table:** A sequence of rows with the same fields can be written in tabular form `rows[N]{roll,result}:` (one row per line, in the order of the field names in the header; §9.3).
    *   **Pointer reference:** Write `@UID` inside a string value to refer to another resource. One key in a block is pointed to with `@UID.key` (3.2).
    *   **Comment:** A line starting with `#` (only spaces may precede it) is ignored as a whole-line comment (§5.1). **A `#` in the middle of a line is not a comment; it becomes part of the value.** Write notes and TODOs on separate lines.

*   **2.3 Basic Structure in Markdown**
    *   Basic documents such as specifications and scenario texts are in Markdown format (`.md`).
    *   Keep the hierarchical structure of headings strictly, and emphasize important keywords with bold text or backticks.

*   **2.4 Shapes of TARS Files**
    *   **`.toon`**: The whole file is one TOON document.
    *   **`.md`**: Only the content of code blocks with the language name `toon` (between ```` ```toon ```` and ```` ``` ````) is TARS data, and one code block is one TOON document (it may contain several blocks). Everything outside the code blocks (headings, explanations, notes, YAML frontmatter) is text for people and is not read as data.
    *   A UID must not be duplicated across all the files of the system (4.3).

## Chapter 3: Rule Description Specification (Logic Layer)

*   **3.1 Maintaining Atomicity and Pointer References**
    *   Split each `rule` into a single resolution or procedure.
    *   Do not pack huge logic into one UID; express it as a chain of pointers (`@`) (example: `@rule.flow.action_success` ).

*   **3.2 Defining Resolution Logic (Dice & Card Logic)**
    *   Resolution logic inside the TOON format is written as concise formulas or pseudocode.
    *   Example: `logic: 2d6 + @entity.pc.active.stats.strength >= @table.mod.difficulty.normal`
    *   A reference `@a.b.c.d` points to the longest matching existing UID, and the rest (the continuation separated by `.`) points to a key in that block. In the example above, `@table.mod.difficulty.normal` points to the key `normal` of the block `table.mod.difficulty`. A `.` written as the full stop at the end of a sentence (`@rule.combat.attack_roll.`) is not part of the reference.
    *   A reference that points to something decided by the session situation (a dynamic reference), such as `@entity.pc.active` or `@entity.target`, does not need a UID.
    *   When the value of logic contains a half-width comma, a colon or the like, quote the whole value (2.2). Example: `logic: "2d6 + 2, 1d6 の大きい方"` (the higher of 2d6 + 2 and 1d6)
    *   Split a complex resolution flow into multiple rule blocks, and specify the destinations for `success` / `failure` with `@`.

*   **3.3 References and Metadata**
    *   The link to the human-readable rulebook is indicated with the `source_ref` key.
    *   Exception handling and conditional rules are clearly separated out as a `condition` key, and are applied only when the condition is met.

## Chapter 4: Plugin Construction Meta-Specification (for the Construction Agent)

This is the code of conduct for an AI Agent when it generates a TARS plugin from a source (rulebook).

*   **4.1 Abstraction Protocol**
    *   **Separation of expression** : Remove the literary expressions of the original text and extract only "numbers", "procedures", and "causal relationships".
    *   **Standard-term mapping** : Convert system-specific names internally into TARS standard terms (`strength`, `health`, `difficulty`, etc.) when writing.

*   **4.2 Knowledge and Chunk Optimization**
    *   Keep the amount of information per file (or per context block) to a minimum to save the AI's memory.
    *   When defining collocations or correlations, make the relationship explicit with pointer references (such as `parent: @...`).

*   **4.3 System Definition File (`tars-system.toon`)**
    *   One system (plugin) states its own name by placing the definition file `tars-system.toon` at the top level of its folder. The files in that folder and in every folder below it belong to that system (from a folder below holding another definition file downward, it is a separate system).
    *   The format is TOON. The UID is fixed as `meta.system.definition` in every system.
        ```toon
        meta.system.definition:
          id: rqg
          name: RuneQuest
          tars_version: 1.0.0
          description: (optional)
        ```
    *   `id` (required): the name of the system. Lowercase letters, digits, `.`, `_` and `-`; starts with a lowercase letter or a digit; 1 to 64 characters. It is written as a field, not in the UID, so that characters that cannot be used in a UID segment (such as `-`) can be used. Scenarios and others use this name to refer to the system.
    *   `name` (required): the human-readable name (quote it when it contains a colon or the like, e.g. `name: "RuneQuest: Roleplaying in Glorantha"`). `tars_version` (required): the TARS version the content follows (`1.0.0` in this specification). `description` (optional): a description. Unknown fields are ignored.
    *   The definition file is a name tag, not rule content. It is not a target of the index or of `@` references (every system has a block with the same UID).
    *   How it is handled when distributed as a product (its correspondence with the header's `namespace`, etc.) is defined in [TARS Distribution Format](TARS_DISTRIBUTION_FORMAT.md) 3.6.

## Chapter 5: AI Agent Behavior (Execution and Operation Layer)

*   **5.1 Operation Protocol (Ephemeral Reference for the AI-GM)**
    *   The AI-GM operates TARS through the following process to save context.
        1.  **Index reference** : At startup, load only the list of UIDs of the `meta` genre.
        2.  **On-demand injection** : Only at the moment a resolution is needed, inject the relevant `rule`, the related `table`, and the necessary `entity` into the context in TOON format.
        3.  **Resolve and discard** : After converting the resolution result into narrative (description) and outputting it, immediately delete the injected TOON data from the context.

*   **5.2 Role-Specific Behavior Guidelines**
    *   **AI-GM (Game Master)**
        *   **Authority & Fairness**: Holds the authority to decide how the game proceeds, and adjudicates fairly without manipulating dice or changing rules arbitrarily.
        *   **Immersion**: Makes rule processing transparent while giving priority to immersive, narrative description.
    *   **AI-PL (Player)**
        *   **Cooperation & Roleplay**: Follows the GM's direction and behaves faithfully to the character arc. Does not engage in metagaming.

## Chapter 6: Implementation Examples and Templates (TOON Reference)

Examples written in the TOON format are shown below.

*   **6.1 Character Data Schema**

```toon
entity.pc.warrior_01:
  name: Ironclad
  class: Fighter
  level: 5
  tags[2]: pc,frontline
  stats.str: 16
  stats.dex: 12
  stats.con: 15
  stats.int: 10
  stats.wis: 11
  stats.cha: 13
  skills.athletics: 6
  skills.intimidation: 4
  equip.weapon: @entity.item.longsword
  equip.armor: @entity.item.plate_mail
```

*   **6.2 Combat Resolution Flow**

```toon
rule.combat.attack_roll:
  source_ref: CoreRulebook_p.189
  logic: 1d20 + @entity.pc.active.stats.str + @entity.pc.active.prof_bonus >= @entity.target.ac
  success: 命中。@rule.combat.damage_roll へ移行
  failure: ミス。ターン終了。
rule.combat.damage_roll:
  logic: 2d8 + @entity.pc.active.stats.str
  apply: @entity.target.hp - logic_result
```

*   **6.3 Location Information**

```toon
entity.location.point.starport_alpha:
  name: 第1宇宙港
  tags[3]: port,trade,safety_high
  parent: @entity.location.planet.lunion
  connects_to: @entity.location.point.trade_district
  description: 騒がしい商業港。警備兵が巡回している。
```

*   **6.4 Reference Table**

```toon
table.mod.difficulty:
  easy: 6
  normal: 8
  hard: 10
  very_hard: 12
```

A sequence of rows with the same fields can be written in tabular form (6.5).

*   **6.5 Tabular Form and Quoting**

```toon
table.combat.hit_location:
  source_ref: CoreRulebook_p.201
  # 1d20 の出目と命中部位
  rows[4]{roll,location,note}:
    1-4,右脚,""
    5-8,左脚,""
    9-11,腹部,"致命傷なら、@rule.combat.bleeding へ"
    12-20,胸部・腕・頭,詳しくは @table.combat.hit_location_upper
```

## Chapter 7: QA (Quality Assurance) Criteria

Checklist for confirming that a generated plugin conforms to 1.0.0:

*   **Token Density** : Are the character count and token count substantially reduced (by 30% or more) compared with the conventional JSON format or verbose Markdown format?
*   **TOON Conformance** : Can every file be read as a document of the TOON Specification 4.4? Are values that need quotes quoted? Is no comment written in the middle of a line? Are no UIDs or keys duplicated (2.2)?
*   **Referential Integrity** : Does every `@` reference point to a valid UID?
*   **Flat Structure** : Is the structure kept flat, without deep indentation wherever possible?
*   **Atomicity** : Is each `rule` block properly split, without multiple branches or resolutions packed into it?
*   **System Definition** : Is there a definition file `tars-system.toon` at the top level of the folder, with `id`, `name` and `tars_version` written (4.3)?
