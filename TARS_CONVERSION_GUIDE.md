# TARSコンバートガイドライン (Conversion Guidelines) Version 1.0.0

[English](#english) | 日本語

このドキュメントは、既存のTTRPGルールブックをTARS（TTRPG-AI 構造化記述標準仕様書 1.0.0）形式に変換する際の作業手順と注意点をまとめたものです。
**「抜け漏れなく、かつ原文にないルールを勝手に追加しない（幻覚を見ない）」** ことを最優先とします。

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
| `rule`             | 判定手順、計算式、進行フロー               | `rule_core.md`, `rule_combat.md`    | `[rule:combat:attack]`   |
| `table`            | 静的なデータ、マトリクス、リスト           | `data_events.md`, `data_weapons.md` | `[table:mod:difficulty]` |
| `entity`           | 世界内の実体、キャラクター、場所、アイテム | `character_template.md`, `items.md` | `[entity:pc:active]`     |
| `meta`             | 管理情報、出典、用語変換・タグ定義         | `system_meta.md`                      | `[meta:term:iteration]`  |

### Step 3: TOONフォーマットへの変換実装 (Implementation in TOON)

設計したUIDに基づき、Markdownファイル内に **TOON (Token-Optimized Object Notation)** 形式でデータを実装します。

- **チェックリスト方式**: 実装したら `source_elements.md` の項目に `[x]` を付ける。
- **TOONへの変換**:
  - 表形式データは、従来のMarkdownの表ではなく、UIDで宣言されたフラットなリスト形式に変換する（例: `easy 6`）。
  - 「XXページ参照」や「XXへ移行」は、原文表記をそのままにせず、必ず `@UID`（ポインタ参照）を用いた記述（例: `@rule:flow:action_success`）へと置き換える。
  - ルール処理で「能力値+スキル」のような判定がある場合は、`logic` キーに擬似コードや数式として簡潔に記述する。
- **標準語マッピング**: ゲーム固有の造語（例: 「筋力(STR)」が「剛力(POW)」と呼ばれている場合など）は、内部判定用には極力TARS標準語（`strength`, `health` など）へと抽象化マッピングを行う。

### Step 4: 網羅性チェック (Coverage Check)

すべてのファイル作成後、`source_elements.md` を見直し、チェックが付いていない項目（実装漏れ）がないか確認します。
これにより、「スキル成長ルールの記述漏れ」などを防ぎます。

### Step 5: 未定義項目の処理 (Handling Undefined)

原文に明記がないが、プレイに必要な要素が見つかった場合：

- **NG**: AIが勝手にバランス調整してルールを作る（「品質 = 作業量 / 時間」など）。
- **OK**: TARSファイル内に `> [!WARNING] Undefined in Source` などの注釈を入れ、「GM裁量」とするか、ユーザーに確認を求めるコメントを残す。（※TOONフォーマット外のドキュメント部分に記載する）

### Step 6: QA検証 (Quality Assurance)

作成したファイル群がTARS 1.0.0仕様に適合しているか、以下の基準で検証する。

1. **Token Density**: 冗長な記述や説明文が排除され、コンテキスト（文字数）が軽量化されているか。
2. **Referential Integrity**: 記述されたすべてのポインタ（`@UID`）が、他のどこかのファイル・ブロックに実在する有効なUIDを指しているか（デッドリンクがないか）。
3. **Flat Structure**: インデントが深く複雑化していないか。フラットな「キー・バリュー」構造を保っているか。
4. **Atomicity (原子性)**: 1つの `[rule:...]` ブロックに大きすぎる分岐や処理が詰め込まれておらず、適切にポインタ連鎖で分割できているか。

## 3. 実践的コンバート手順 (Practical Conversion Workflow)

大規模なルールブックを効率的かつ抜け漏れなくコンバートするための実践的なワークフローです。あらゆるTTRPGシステムに適用可能です。

### Step A: ソースファイルの特定とフェーズ分け

1. **関連ファイルの特定**: `find_by_name` や `grep_search` を使用して、特定のトピック（例：「戦闘」「魔法」「アイテム」）に関連するソーステキストファイルをすべて特定します。
2. **タスク管理**: `task.md` にフェーズ（Phase）を作成し、特定したソースファイルに基づき、作成すべきファイルリストをタスクとして登録します。

### Step B: データの抽出と統合 (Extraction & Synthesis)

ソースから新しいファイルを作成する際は、単なるコピー＆ペーストではなく、情報の統合を行います。

1. **TOON構造化**: TOONのブロック宣言（`[UID]`）単位でデータを整理し、キー・バリュー形式に落とし込みます。
2. **散在する情報の集約**:
   - あるルールが複数のページや章にまたがって記述されている場合、それらを論理的な1つのTopic・一連のポインタ連鎖にまとめます。
3. **クロスリファレンスの確認**:
   - 「XXページ参照」といった記述がある場合、その参照先がすでにコンバート済みか、これからコンバートするファイルに含まれるかを確認します。参照先には適切なUIDを振り、`@` でリンクさせます。
   - 重要な用語や固有名詞は `grep_search` で検索し、訳語や定義の一貫性を保ちます。

### Step C: 網羅性の検証 (Coverage Verification)

ファイル作成後、以下の観点でチェックを行います。

1. **ソース対比**: ソースファイル（PDF抽出テキストなど）を開き、作成したファイルと見比べます。読み飛ばした段落や、記述漏れがないか確認します。
2. **リストの完全性**: 呪文、アイテム、モンスターなどのリストデータの場合、ソースにある項目がすべてTOONブロックとしてリストアップされているか数を数えて確認します。
3. **タスク更新**: 検証が完了して初めて、`task.md` のチェックボックスを `[x]` にします。

### Step D: 未解決事項のメモ (To-Do / FIXME)

コンバート中に不明点や、今は実装できない参照先（まだ作っていないファイルへのポインタなど）が見つかった場合：

- `# TODO:` または `# FIXME:` というTOONコメントをブロック内に残します。
- 必要に応じて `task.md` にサブタスクを追加し、忘れないようにします。

---

# English

This is an English translation of the Japanese text above. If they differ, the Japanese text is authoritative.

**TARS Conversion Guidelines Version 1.0.0**

This document summarizes the work procedure and points of caution for converting an existing TTRPG rulebook into the TARS (TTRPG-AI Structured Description Standard Specification 1.0.0) format.
The top priority is **"no omissions, and no adding rules that are not in the original text (no hallucination)"**.

## 1. Basic Principles of Conversion

1. **Fidelity**: Structure what is written in the rulebook as it is. Anything not written is explicitly marked as "Undefined" or "GM Discretion", and is never invented.
2. **Completeness**: Map even the most trivial rule or data to some TARS file without fail.
3. **Separation**: Clearly separate "rules (mechanics)" from "data (numbers and lists)".
4. **Abstraction**: Remove the literary expressions of the original text and extract only "numbers", "procedures", and "causal relationships" (plugin construction meta-specification).
5. **Atomicity**: Do not pack a large resolution flow or logic into one UID; split it into single procedures with a chain of pointers (`@`).

## 2. Conversion Procedure (Reference Workflow)

Proceed with the work by following the steps below.

### Step 1: Extraction and Listing

First read through the original text and create a "Source Elements List" for mapping to the components of TARS.
This list becomes the blueprint of the conversion work and is used for the later completeness check.

**Items to list**:

1. **Terms**: Game-specific terms (e.g., "iteration", "number of actions", "stress check").
2. **Rules (Mechanics)**: Logic such as resolution formulas, resource changes, and state transitions.
3. **Data**: List data such as skill names, item names, and event tables.
4. **Undefined items**: Elements that are not stated but are needed for play (e.g., a concrete experience point table).

**Deliverable**: `source_elements.md`

### Step 2: UID Design and Namespace Assignment

For the elements extracted in `source_elements.md`, assign a Namespace and ID (UID) based on the Universal UID naming convention.
Split the files based on this.

| Genre (Namespace) | What to write | Example file types | TOON example |
| :--- | :--- | :--- | :--- |
| `rule` | Resolution procedures, formulas, progression flows | `rule_core.md`, `rule_combat.md` | `[rule:combat:attack]` |
| `table` | Static data, matrices, lists | `data_events.md`, `data_weapons.md` | `[table:mod:difficulty]` |
| `entity` | In-world entities, characters, places, items | `character_template.md`, `items.md` | `[entity:pc:active]` |
| `meta` | Management information, sources, term conversion and tag definitions | `system_meta.md` | `[meta:term:iteration]` |

### Step 3: Implementation in TOON Format

Based on the designed UIDs, implement the data in **TOON (Token-Optimized Object Notation)** format inside Markdown files.

- **Checklist method**: Once something is implemented, mark its item in `source_elements.md` with `[x]`.
- **Conversion to TOON**:
  - Tabular data is converted into a flat list format declared with a UID, not the conventional Markdown table (example: `easy 6`).
  - Do not leave "see page XX" or "go to XX" as written in the original; always replace them with a description that uses `@UID` (pointer reference) (example: `@rule:flow:action_success`).
  - When a rule process has a resolution such as "ability score + skill", write it concisely as pseudocode or a formula in the `logic` key.
- **Standard-term mapping**: Game-specific coined terms (e.g., when "Strength (STR)" is called "Might (POW)") should, as far as possible, be abstracted and mapped to TARS standard terms (`strength`, `health`, etc.) for internal resolution.

### Step 4: Coverage Check

After all files are created, review `source_elements.md` and confirm that there are no unchecked items (missed implementations).
This prevents things such as "omitting the skill growth rules".

### Step 5: Handling Undefined Items

When you find an element that is not stated in the original text but is needed for play:

- **NG**: The AI makes up a rule by adjusting the balance on its own (such as "quality = amount of work / time").
- **OK**: Put an annotation such as `> [!WARNING] Undefined in Source` in the TARS file, and mark it as "GM discretion" or leave a comment asking the user to confirm. (Note: write it in the document part outside the TOON format.)

### Step 6: QA Verification (Quality Assurance)

Verify that the created set of files conforms to the TARS 1.0.0 specification using the following criteria.

1. **Token Density**: Are verbose descriptions and explanatory text eliminated, and is the context (character count) lightweight?
2. **Referential Integrity**: Does every pointer (`@UID`) that is written point to a valid UID that actually exists in some other file or block (no dead links)?
3. **Flat Structure**: Is the indentation kept from becoming deep and complicated? Is a flat "key-value" structure maintained?
4. **Atomicity**: Is each `[rule:...]` block free of overly large branches or processing, and properly split with a pointer chain?

## 3. Practical Conversion Workflow

This is a practical workflow for converting a large rulebook efficiently and without omissions. It can be applied to any TTRPG system.

### Step A: Identifying Source Files and Dividing into Phases

1. **Identify the relevant files**: Use `find_by_name` and `grep_search` to identify all the source text files related to a specific topic (e.g., "combat", "magic", "items").
2. **Task management**: Create phases (Phase) in `task.md`, and register the list of files to be created as tasks based on the identified source files.

### Step B: Extraction and Synthesis

When creating a new file from the source, do not simply copy and paste; integrate the information.

1. **TOON structuring**: Organize the data in units of TOON block declarations (`[UID]`) and break it down into key-value form.
2. **Gathering scattered information**:
   - When a rule is described across multiple pages or chapters, combine them into one logical Topic, a single chain of pointers.
3. **Checking cross-references**:
   - When there is a description such as "see page XX", check whether the referenced item has already been converted or is included in a file that is yet to be converted. Assign an appropriate UID to the referenced item and link to it with `@`.
   - Search for important terms and proper nouns with `grep_search`, and keep the translations and definitions consistent.

### Step C: Coverage Verification

After creating the files, check from the following viewpoints.

1. **Comparison with the source**: Open the source file (such as text extracted from a PDF) and compare it with the file you created. Check that there are no paragraphs you skipped and no omissions in the description.
2. **Completeness of lists**: For list data such as spells, items, and monsters, count and confirm that every item in the source is listed as a TOON block.
3. **Task update**: Only after the verification is complete, mark the checkboxes in `task.md` with `[x]`.

### Step D: Notes on Unresolved Matters (To-Do / FIXME)

When you find something unclear during conversion, or a reference that cannot be implemented now (such as a pointer to a file that has not yet been created):

- Leave a TOON comment such as `# TODO:` or `# FIXME:` inside the block.
- If necessary, add subtasks to `task.md` so that you do not forget.
