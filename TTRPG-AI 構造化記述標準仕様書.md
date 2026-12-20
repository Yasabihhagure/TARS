# TTRPG-AI 構造化記述標準仕様書 (TARS) Version 1.0.0

[English](#english) | 日本語

**Standard Specification for Structured TableTop RPG Rules for AI**

## 第1章：総則

*   **1.1 目的**
    *   AI（LLM）がTableTop RPG (TTRPG) のルールを誤解なく解釈し、**ゲームマスター（AI-GM）** または **プレイヤー（AI-PL）** として自律的に振る舞い、円滑なセッション進行を実現するための記述標準を確立する。
    *   本バージョン（1.0.0）は、AI AgentがTRPGのルールやデータを最小限のコンテキスト（トークン）で運用するための標準規格として、JSONの冗長性を排した独自フォーマット **TOON (Token-Optimized Object Notation)** を採用し、必要な時に必要なリソースのみを読み込む**エフェメラル（一時的）参照**に最適化されている。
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

## 第2章：基本データ構造（セマンティック・レイヤー）

すべてのデータは、AIがリソースを機械的に識別し、解釈しやすいように構造化される。

*   **2.1 ユニバーサルUID命名規則**
    *   AIがリソースを的確に参照するため、全てのデータには以下のNamespace（名前空間）に基づくUIDを付与する。
    *   **書式:** `[genre]:[category]:[subcategory]:[item_id]`

    | **ジャンル**  | **Namespace** | **定義**                   | **内容の例**                   |
    | ------------------- | ------------------- | -------------------------------- | ------------------------------------ |
    | **Logic**     | `rule`            | 判定手順、計算式、進行フロー     | 成功判定、ダメージ計算、ターン進行   |
    | **Reference** | `table`           | 静的なデータ、マトリクス、リスト | 武器性能表、ランダム遭遇表、修正値表 |
    | **Object**    | `entity`          | 世界内の実体、個体、場所         | キャラクター、アイテム、地理的座標   |
    | **System**    | `meta`            | 管理情報、出典、マッピング       | ページ参照、用語変換辞書、タグ定義   |

*   **2.2 データフォーマット：TOON (Token-Optimized Object Notation)**
    *   データ通信やメタデータの定義には、記号を極限まで排除したAIフレンドリーな記述形式「TOON」を用いる。これにより消費トークンを削減し、コンテキストの圧迫を防ぐ。
    *   **構文規則:**
        *   **ブロック宣言** : `[UID]` でセクションを開始する。
        *   **キー・バリュー** : `key value` （スペース区切り）。`"` や `=` は使用しない。
        *   **リスト** : 改行とインデント、またはカンマ区切り。
        *   **ポインタ参照** : `@UID` で他のリソースを参照する。
        *   **コメント** : `#` 以降は無視される。

*   **2.3 Markdownによる基本構造**
    *   仕様書やシナリオテキストなどの基本文書はMarkdown形式(`.md`)とする。
    *   見出しによる階層構造を厳守し、重要なキーワードは太字やバッククォートで強調する。

## 第3章：ルール記述仕様（ロジック・レイヤー）

*   **3.1 原子性の維持とポインタ参照**
    *   各 `rule` は単一の判定または手順に分割する。
    *   巨大なロジックを1つのUIDに詰め込まず、ポインタ（`@`）による連鎖（例: `@rule:flow:action_success` ）で表現する。

*   **3.2 判定ロジックの定義 (Dice & Card Logic)**
    *   TOONフォーマット内部での判定ロジックは、簡潔な数式や疑似コードで記述する。
    *   例: `logic 2d6 + @entity:pc:active:stats:strength >= @table:mod:difficulty:normal`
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
    *   連語や相関関係を定義する際は、ポインタ参照（`parent @...` など）によって関連性を明示する。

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

```text
[entity:pc:warrior_01]
name Ironclad
class Fighter
level 5
tags pc, frontline
stats:str 16
stats:dex 12
stats:con 15
stats:int 10
stats:wis 11
stats:cha 13
skills:athletics 6
skills:intimidation 4
equip:weapon @item:weapon:longsword
equip:armor @item:armor:plate_mail
```

*   **6.2 戦闘判定フロー**

```text
[rule:combat:attack_roll]
source_ref CoreRulebook_p.189
logic 1d20 + @entity:pc:active:stats:str + @entity:pc:active:prof_bonus >= @entity:target:ac
success 命中。@rule:combat:damage_roll へ移行
failure ミス。ターン終了。

[rule:combat:damage_roll]
logic 2d8 + @entity:pc:active:stats:str
apply @entity:target:hp - logic_result
```

*   **6.3 ロケーション情報**

```text
[entity:location:point:starport_alpha]
name 第1宇宙港
tags port, trade, safety_high
parent @entity:location:planet:lunion
connects_to @entity:location:point:trade_district
description 騒がしい商業港。警備兵が巡回している。
```

*   **6.4 参照テーブル**

```text
[table:mod:difficulty]
easy 6
normal 8
hard 10
very_hard 12
```

## 第7章：QA（品質保証）基準

生成されたプラグインが1.0.0準拠であるための確認項目：

*   **Token Density** : 従来のJSON形式や冗長なMarkdown形式に比べ、文字数・トークン数が大幅（30%以上）に削減されているか。
*   **Referential Integrity** : すべての `@` 参照が有効なUIDを指しているか。
*   **Flat Structure** : 可能な限りインデントを深くせず、フラットな構造を保っているか。
*   **Atomicity** : 1つの `rule` ブロックに複数の分岐や判定が詰め込まれず、適切に分割されているか。

---

# English

This is an English translation of the Japanese text above. If they differ, the Japanese text is authoritative.

**Standard Specification for Structured TableTop RPG Rules for AI (TARS) Version 1.0.0**

## Chapter 1: General Provisions

*   **1.1 Purpose**
    *   To establish a description standard that allows an AI (LLM) to interpret the rules of TableTop RPGs (TTRPGs) without misunderstanding, to act autonomously as a **Game Master (AI-GM)** or a **Player (AI-PL)**, and to run sessions smoothly.
    *   This version (1.0.0) is a standard for AI Agents to operate TRPG rules and data with a minimum of context (tokens). It adopts **TOON (Token-Optimized Object Notation)**, an original format that eliminates the verbosity of JSON, and is optimized for **ephemeral reference**, in which only the resources needed are loaded at the time they are needed.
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

## Chapter 2: Basic Data Structure (Semantic Layer)

All data is structured so that an AI can identify and interpret resources mechanically.

*   **2.1 Universal UID Naming Convention**
    *   So that an AI can refer to resources accurately, every piece of data is given a UID based on the following Namespaces.
    *   **Format:** `[genre]:[category]:[subcategory]:[item_id]`

    | **Genre**     | **Namespace** | **Definition**                                     | **Examples**                                                   |
    | ------------- | ------------- | -------------------------------------------------- | -------------------------------------------------------------- |
    | **Logic**     | `rule`        | Resolution procedures, formulas, progression flows | Success checks, damage calculation, turn progression           |
    | **Reference** | `table`       | Static data, matrices, lists                       | Weapon stat tables, random encounter tables, modifier tables   |
    | **Object**    | `entity`      | In-world entities, individuals, places             | Characters, items, geographic coordinates                      |
    | **System**    | `meta`        | Management information, sources, mappings          | Page references, term conversion dictionaries, tag definitions |

*   **2.2 Data Format: TOON (Token-Optimized Object Notation)**
    *   For data exchange and the definition of metadata, an AI-friendly notation called "TOON", which eliminates symbols as far as possible, is used. This reduces token consumption and prevents the context from being squeezed.
    *   **Syntax rules:**
        *   **Block declaration** : A section starts with `[UID]`.
        *   **Key-value** : `key value` (space-separated). `"` and `=` are not used.
        *   **List** : Line breaks and indentation, or comma-separated.
        *   **Pointer reference** : `@UID` refers to another resource.
        *   **Comment** : Everything after `#` is ignored.

*   **2.3 Basic Structure in Markdown**
    *   Basic documents such as specifications and scenario texts are in Markdown format (`.md`).
    *   Keep the hierarchical structure of headings strictly, and emphasize important keywords with bold text or backticks.

## Chapter 3: Rule Description Specification (Logic Layer)

*   **3.1 Maintaining Atomicity and Pointer References**
    *   Split each `rule` into a single resolution or procedure.
    *   Do not pack huge logic into one UID; express it as a chain of pointers (`@`) (example: `@rule:flow:action_success` ).

*   **3.2 Defining Resolution Logic (Dice & Card Logic)**
    *   Resolution logic inside the TOON format is written as concise formulas or pseudocode.
    *   Example: `logic 2d6 + @entity:pc:active:stats:strength >= @table:mod:difficulty:normal`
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
    *   When defining associations or correlations between items, make the relationship explicit with pointer references (such as `parent @...`).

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

```text
[entity:pc:warrior_01]
name Ironclad
class Fighter
level 5
tags pc, frontline
stats:str 16
stats:dex 12
stats:con 15
stats:int 10
stats:wis 11
stats:cha 13
skills:athletics 6
skills:intimidation 4
equip:weapon @item:weapon:longsword
equip:armor @item:armor:plate_mail
```

*   **6.2 Combat Resolution Flow**

```text
[rule:combat:attack_roll]
source_ref CoreRulebook_p.189
logic 1d20 + @entity:pc:active:stats:str + @entity:pc:active:prof_bonus >= @entity:target:ac
success Hit. Move to @rule:combat:damage_roll
failure Miss. End of turn.

[rule:combat:damage_roll]
logic 2d8 + @entity:pc:active:stats:str
apply @entity:target:hp - logic_result
```

*   **6.3 Location Information**

```text
[entity:location:point:starport_alpha]
name Starport 1
tags port, trade, safety_high
parent @entity:location:planet:lunion
connects_to @entity:location:point:trade_district
description A noisy commercial port. Guards are on patrol.
```

*   **6.4 Reference Table**

```text
[table:mod:difficulty]
easy 6
normal 8
hard 10
very_hard 12
```

## Chapter 7: QA (Quality Assurance) Criteria

Checklist for confirming that a generated plugin conforms to 1.0.0:

*   **Token Density** : Are the character count and token count substantially reduced (by 30% or more) compared with the conventional JSON format or verbose Markdown format?
*   **Referential Integrity** : Does every `@` reference point to a valid UID?
*   **Flat Structure** : Is the structure kept flat, without deep indentation wherever possible?
*   **Atomicity** : Is each `rule` block properly split, without multiple branches or resolutions packed into it?
