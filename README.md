# TARS (TTRPG-AI 構造化記述標準仕様書)

[English](#english) | 日本語

## プロジェクト概要
TARS (Standard Specification for Structured TableTop RPG Rules for AI) は、AI（LLM）がTableTop RPG (TTRPG) のルールを誤解なく解釈し、ゲームマスター（AI-GM）またはプレイヤー（AI-PL）として自律的に振る舞い、円滑なセッション進行を実現するための構造化データ記述標準仕様です。

## 主要な特徴
*   **TOON (Token-Oriented Object Notation) フォーマット**: LLM に渡すデータのトークンを減らすために作られたデータ形式 [TOON](https://github.com/toon-format/spec)（TOON Specification 4.4、MIT）で書きます。JSON と同じデータを、より少ない記号で表せます。公式の実装でそのまま読めるので、AI が書き方を取り違えにくくなります。
*   **ユニバーサルUIDに基づくデータ構造**: 全てのデータリソース（ルール、データテーブル、キャラクターエンティティなど）に `[genre].[category].[subcategory].[item_id]` の形式（例 `rule.combat.attack_roll`）で一意のID（UID）を割り当てます。AIが必要な時に必要なリソースのみをピンポイントで読み込む「エフェメラル（一時的）参照」を実現しています。
*   **ロジックとデータの分離**: 「判定式や手順（ルール）」と「数値やリスト（データ）」を明確に分離することで、AIの理解度向上と幻覚（ハルシネーション）の抑制を図ります。

## 提供ドキュメント
本リポジトリでは以下のドキュメントを提供しています。

*   [`TARS_SPECIFICATION.md`](./TARS_SPECIFICATION.md)
    *   TARSの基本仕様、TOONの書き方、UID命名規則、システムの定義ファイル（`tars-system.toon`）、AIエージェントの運用プロトコルなどを定義したコア・ドキュメント（バージョン 1.0.0）。
*   [`TARS_CONVERSION_GUIDE.md`](./TARS_CONVERSION_GUIDE.md)
    *   既存のTTRPGルールブックをTARS（TOONフォーマット）に変換・構造化するための、具体的な作業手順や原則、AIエージェント用ワークフローをまとめたガイドライン。古い書き方からの移行の手順も含みます。
*   [`TARS_DISTRIBUTION_FORMAT.md`](./TARS_DISTRIBUTION_FORMAT.md)
    *   TARS を製品として配布するための形式（`.tarsx`。署名・暗号化・解錠・透かし）の仕様書（Version 1.0.0）。

参照実装（tars-mcp、変換スクリプト `tars-convert` など）は [Kataribe](https://github.com/Yasabihhagure/kataribe-aigm) で公開します（**準備中**。リポジトリはまだ空です）。

## 古い書き方について
2026-12-20 に公開した最初の 1.0.0 は、独自の形式「Token-Optimized Object Notation」（`[rule:check:action]` の見出しと `key value` の行、UID の区切りは `:`）で書いていました。同じ名前の TOON と取り違えないよう、2026-12-23 に今の書き方に差し替えました（利用者がいないことを確かめたうえで、版は 1.0.0 のまま）。古い書き方の TARS は、`tars-convert` で新しい書き方に移せます（準備中。変換ガイド第4章）。

## ライセンス・注意事項
本リポジトリの文書は [Apache License 2.0](LICENSE) で提供します（日本語の参考訳: [LICENSE.ja.md](LICENSE.ja.md)。正は英語の原文）。

各TTRPG専用のルールデータ（TARS化されたもの）自体のライセンスは、元となる各ゲームシステムの出版元・権利者に帰属します。データの取り扱いや公開にあたっては、各権利元のガイドラインに従ってください。

---

## English

This is an English translation of the Japanese text above. If they differ, the Japanese text is authoritative.

### Overview
TARS (Standard Specification for Structured TableTop RPG Rules for AI) is a standard for describing TableTop RPG (TTRPG) rules as structured data, so that an AI (LLM) can interpret the rules without misunderstanding, act autonomously as a game master (AI-GM) or a player (AI-PL), and run sessions smoothly.

### Key features
*   **TOON (Token-Oriented Object Notation) format**: Data is written in [TOON](https://github.com/toon-format/spec) (TOON Specification 4.4, MIT), a data format made to reduce the tokens of data passed to an LLM. It expresses the same data as JSON with fewer symbols. Because the official implementations read it as it is, AIs are less likely to get the notation wrong.
*   **Data structure based on universal UIDs**: Every data resource (rules, data tables, character entities, etc.) is given a unique ID (UID) in the form `[genre].[category].[subcategory].[item_id]` (example: `rule.combat.attack_roll`). This enables "ephemeral (temporary) reference", in which the AI loads only the resources it needs, exactly when it needs them.
*   **Separation of logic and data**: Clearly separating "check formulas and procedures (rules)" from "numbers and lists (data)" improves the AI's understanding and helps suppress hallucinations.

### Documents
This repository provides the following documents.

*   [`TARS_SPECIFICATION.md`](./TARS_SPECIFICATION.md)
    *   The core document defining the basic specification of TARS, how to write TOON, the UID naming rules, the system definition file (`tars-system.toon`), and the operating protocol for AI agents (version 1.0.0).
*   [`TARS_CONVERSION_GUIDE.md`](./TARS_CONVERSION_GUIDE.md)
    *   Guidelines that set out concrete procedures, principles, and an AI-agent workflow for converting and structuring existing TTRPG rulebooks into TARS (TOON format). It also includes how to migrate from the old notation.
*   [`TARS_DISTRIBUTION_FORMAT.md`](./TARS_DISTRIBUTION_FORMAT.md)
    *   The specification of the format for distributing TARS as a product (`.tarsx`: signing, encryption, unlocking, watermarks) (Version 1.0.0).

The reference implementation (tars-mcp, the conversion script `tars-convert`, etc.) will be published in [Kataribe](https://github.com/Yasabihhagure/kataribe-aigm) (**in preparation**; the repository is still empty).

### About the old notation
The first 1.0.0 published on 2026-12-20 was written in an original format, "Token-Optimized Object Notation" (`[rule:check:action]` headings with `key value` lines, and `:` as the UID separator). To avoid confusion with the TOON of the same name, it was replaced with the current notation on 2026-12-23 (after confirming it had no users, keeping the version at 1.0.0). TARS in the old notation can be moved to the new notation with `tars-convert` (in preparation; Chapter 4 of the conversion guide).

### License and notes
The documents in this repository are provided under the [Apache License 2.0](LICENSE) (Japanese reference translation: [LICENSE.ja.md](LICENSE.ja.md); the English original is authoritative).

The rights to the rule data for each TTRPG (converted into TARS) belong to the publisher or rights holder of the original game system. When handling or publishing such data, follow the guidelines of the respective rights holder.
