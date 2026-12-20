# TARS (TTRPG-AI 構造化記述標準仕様書)

[English](#english) | 日本語

## プロジェクト概要
TARS (Standard Specification for Structured TableTop RPG Rules for AI) は、AI（LLM）がTableTop RPG (TTRPG) のルールを誤解なく解釈し、ゲームマスター（AI-GM）またはプレイヤー（AI-PL）として自律的に振る舞い、円滑なセッション進行を実現するための構造化データ記述標準仕様です。

## 主要な特徴
*   **TOON (Token-Optimized Object Notation) フォーマット**: JSONやXMLのような一般的なデータ記述言語の冗長性を排除し、記号を極限まで減らしたAIフレンドリーな独自フォーマットを採用。これにより、プロンプトの消費トークンを大幅に削減し、限られたコンテキストウィンドウを有効活用します。
*   **ユニバーサルUIDに基づくデータ構造**: 全てのデータリソース（ルール、データテーブル、キャラクターエンティティなど）に `[genre]:[category]:[subcategory]:[item_id]` の形式で一意のID（UID）を割り当てます。AIが必要な時に必要なリソースのみをピンポイントで読み込む「エフェメラル（一時的）参照」を実現しています。
*   **ロジックとデータの分離**: 「判定式や手順（ルール）」と「数値やリスト（データ）」を明確に分離することで、AIの理解度向上と幻覚（ハルシネーション）の抑制を図ります。

## 提供ドキュメント
本リポジトリでは以下のドキュメントを提供しています。

*   [`TTRPG-AI 構造化記述標準仕様書.md`](./TTRPG-AI%20構造化記述標準仕様書.md)
    *   TARSの基本仕様、TOONの構文規則、UID命名規則、AIエージェントの運用プロトコルなどを定義したコア・ドキュメント（バージョン 1.0.0）。
*   [`TARS_CONVERSION_GUIDE.md`](./TARS_CONVERSION_GUIDE.md)
    *   既存のTTRPGルールブックをTARS（TOONフォーマット）に変換・構造化するための、具体的な作業手順や原則、AIエージェント用ワークフローをまとめたガイドライン。

## ライセンス・注意事項
本リポジトリの文書は [Apache License 2.0](LICENSE) で提供します（日本語の参考訳: [LICENSE.ja.md](LICENSE.ja.md)。正は英語の原文）。

各TTRPG専用のルールデータ（TARS化されたもの）自体のライセンスは、元となる各ゲームシステムの出版元・権利者に帰属します。データの取り扱いや公開にあたっては、各権利元のガイドラインに従ってください。

---

## English

This is an English translation of the Japanese text above. If they differ, the Japanese text is authoritative.

### Overview
TARS (Standard Specification for Structured TableTop RPG Rules for AI) is a standard for describing TableTop RPG (TTRPG) rules as structured data, so that an AI (LLM) can interpret the rules without misunderstanding, act autonomously as a game master (AI-GM) or a player (AI-PL), and run sessions smoothly.

### Key features
*   **TOON (Token-Optimized Object Notation) format**: An original, AI-friendly format that removes the redundancy of general-purpose data languages such as JSON and XML and keeps symbols to a minimum. This greatly reduces the tokens a prompt consumes and makes the most of a limited context window.
*   **Data structure based on universal UIDs**: Every data resource (rules, data tables, character entities, etc.) is given a unique ID (UID) in the form `[genre]:[category]:[subcategory]:[item_id]`. This enables "ephemeral (temporary) reference", in which the AI loads only the resources it needs, exactly when it needs them.
*   **Separation of logic and data**: Clearly separating "check formulas and procedures (rules)" from "numbers and lists (data)" improves the AI's understanding and helps suppress hallucinations.

### Documents
This repository provides the following documents.

*   [`TTRPG-AI 構造化記述標準仕様書.md`](./TTRPG-AI%20構造化記述標準仕様書.md)
    *   The core document defining the basic specification of TARS, the TOON syntax rules, the UID naming rules, and the operating protocol for AI agents (version 1.0.0).
*   [`TARS_CONVERSION_GUIDE.md`](./TARS_CONVERSION_GUIDE.md)
    *   Guidelines that set out concrete procedures, principles, and an AI-agent workflow for converting and structuring existing TTRPG rulebooks into TARS (TOON format).

### License and notes
The documents in this repository are provided under the [Apache License 2.0](LICENSE) (Japanese reference translation: [LICENSE.ja.md](LICENSE.ja.md); the English original is authoritative).

The rights to the rule data for each TTRPG (converted into TARS) belong to the publisher or rights holder of the original game system. When handling or publishing such data, follow the guidelines of the respective rights holder.
