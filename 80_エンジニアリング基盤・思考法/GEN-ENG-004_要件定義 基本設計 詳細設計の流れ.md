---
doc_id: GEN-ENG-004
title: 要件定義 基本設計 詳細設計の流れ
aliases:
- GEN-ENG-004
- 03_要件定義 基本設計 詳細設計の流れ
domain: ENG
secondary_domains:
- AGT
- OPS
doc_type: summary
status: active
rev: '1.0'
moc: '[[00_MOC_エンジニアリング基盤・思考法]]'
source_id: '[[GEN-RAW-066_要件定義 基本設計 詳細設計の流れを総復習（出典）|GEN-RAW-066]]'
related_ids:
- '[[GEN-CCD-004_Stop Vibe Coding Spec駆動開発の5ブロック|GEN-CCD-004]]'
- '[[GEN-AGT-004_Agent Harness vs Loop vs Graph Engineering|GEN-AGT-004]]'
- '[[GEN-PRJ-002_ccc-forgejo-actions自動配備|GEN-PRJ-002]]'
- '[[GEN-PRJ-003_ccc関連事例調査 ボルト内の同じアプローチ|GEN-PRJ-003]]'
- '[[GEN-CCD-025_CLINEに全部賭けろ コーディングエージェント時代のプログラマ|GEN-CCD-025]]'
source: https://zenn.dev/nyanchu/articles/27a3f95d98df45
author: nyanchu
published: 2023-12-07
created: 2026-08-02
tags:
- summary
- software-engineering
- requirements
- design
- process
---

# 要件定義・基本設計・詳細設計の流れ

> [!info] 図番ナビ
> **図番**: `GEN-ENG-004` ｜ **台帳**: [[00_図番管理台帳]] ｜ **MOC**: [[00_MOC_エンジニアリング基盤・思考法]] ｜ **出典**: [[GEN-RAW-066_要件定義 基本設計 詳細設計の流れを総復習（出典）|GEN-RAW-066]]
> **関連**: [[GEN-CCD-004_Stop Vibe Coding Spec駆動開発の5ブロック|GEN-CCD-004]], [[GEN-AGT-004_Agent Harness vs Loop vs Graph Engineering|GEN-AGT-004]], [[GEN-PRJ-002_ccc-forgejo-actions自動配備|GEN-PRJ-002]], [[GEN-PRJ-003_ccc関連事例調査 ボルト内の同じアプローチ|GEN-PRJ-003]]

> **「何を（What）」作るか（要件定義・ビジネス側面）と「どう（How）」実現するか（基本設計・IT側面）と「プログラムの詳細」（詳細設計・エンジニア向け）の3層。機能要件/非機能要件（可用性・性能・拡張性・セキュリティ・移行性・運用保守性）の峻別と、要件定義6ステップ。**

出典: [[GEN-RAW-066_要件定義 基本設計 詳細設計の流れを総復習（出典）|要件定義 基本設計 詳細設計の流れを総復習（出典）]]（nyanchu / ラクス Advent Calendar 2023, Zenn。本文はクリップを構造化）

---

## 一行で

ソフトウェア開発のプロセス（要件定義→基本設計→詳細設計）を、それぞれの役割・成果物・違いを体系的に復習した入門記事。

## 3層の峻別（核心）

| 層 | 問い | 側面 | 対象 |
|---|---|---|---|
| **要件定義** | **何を（What）** 作るか | ビジネス | ステークホルダー・開発チーム |
| **基本設計** | **どう（How）** 実現するか | IT全体像 | 非エンジニアにも分かるレベル |
| **詳細設計** | プログラムの詳細 | 実装 | エンジニア向け |

## 要件定義の核心

### 機能要件 / 非機能要件
- **機能要件**: システムが「何ができるか」（ユーザー登録・商品検索・決済等）
- **非機能要件**（6群）: **可用性・性能・拡張性・セキュリティ・移行性・運用保守性**

### 要件定義の流れ（6ステップ）
1. **スコープと目的の明確化** — 何のため・誰のため・何を解決するか
2. **ステークホルダーの識別と関与** — 役割・影響度
3. **要望の調査** — ヒアリング・アンケート・既存資料
4. **要求の細分化** — 要望を要件へ（MECE・優先順位）
5. **要件のドキュメント化** — 要件定義書
6. **要件の承認** — 合意・ベースライン設定

### なぜ必要か
認識のズレ防止・スコープ明確化（やる/やらない）・進行基準

## 基本設計 vs 詳細設計

- **基本設計**: システム全体構造・画面遷移・DB概要（ER図）・API仕様。**IT全体像**
- **詳細設計**: クラス設計・メソッド・DB カラム型・正規化・テスト仕様。**プログラム詳細**

### 詳細設計が不要なケース
アジャイル（実装と並行）・プロトタイプ/PoC・小規模。**DDD ではドメインモデルが詳細設計を担う**ことがある（実装と設計の境界が薄い）。

---

## 本ボルト内の位置付け

本記事は AI 直接関係ないが、**「計画と実行の分離・spec・研究手法・作法」の系譜**として配置（ユーザー指示）。AI 時代の開発プロセスと対比する基準となる。

- **「What（要件定義）と How（設計）の分離」** → [[GEN-CCD-004_Stop Vibe Coding Spec駆動開発の5ブロック|Stop Vibe Coding Spec駆動開発の5ブロック]]（PRD=人・design doc=エンジニア・spec=エージェント の3文書峻別）の前身。spec 駆動は「要件定義（What）をエージェント向けに実行計画化」する作業で、本記事の要件定義6ステップは spec の Why/What/Constraints/Out of scope/Tasks に直接対応
- **「機能要件/非機能要件の6群」** → [[GEN-AGT-004_Agent Harness vs Loop vs Graph Engineering|Agent Harness vs Loop vs Graph Engineering]]（Harness の Safety And Governance・least-privilege・isolation・allowlists）や ccc（[[GEN-PRJ-002_ccc-forgejo-actions自動配備|ccc-forgejo-actions自動配備]] の Tier1-3 権限分離）は非機能要件（セキュリティ・可用性・運用保守性）の具体化
- **「認識のズレ防止・スコープ明確化・承認」** → ccc の Redmine チケットによる合意形成・ベースライン・[[GEN-PRJ-003_ccc関連事例調査 ボルト内の同じアプローチ|ccc関連事例調査 ボルト内の同じアプローチ]] の HITL gate（Step14「不可逆なものは全てこれを通す」）と同根。要件の承認＝採の決裁
- **「詳細設計が不要なケース・DDD」** → [[GEN-CCD-025_CLINEに全部賭けろ コーディングエージェント時代のプログラマ|CLINEに全部賭けろ コーディングエージェント時代のプログラマ]]（コンテキスト記述・ドメイン記述・DDD が核心スキル）と接続。AI が実装する時代、詳細設計（コード詳細）は AI が担い、人間は要件定義（What）と基本設計（How の全体像）に集中する構図を示す
- **「段取り八分」** → [[GEN-ENG-003_段取り八分とリスク・備えの3段階|段取り八分とリスク・備えの3段階]]（生産技術のリスク管理・不確実性の切り分け）と同系の「作法」。要件定義は「事前に分かること」を確定する作業で、段取り八分の土台

## AI 時代への示唆

本記事（2023・ウォーターフォール前提）と [[GEN-CCD-004_Stop Vibe Coding Spec駆動開発の5ブロック|Stop Vibe Coding Spec駆動開発の5ブロック]]（2026・spec 駆動・AI が実装）を対比すると:
- **要件定義（What）は人間のまま** — ステークホルダー合意・ビジネス目的は AI に任せられない
- **基本設計（How の全体像）も人間が担う** — アーキテクチャ判断
- **詳細設計（コード詳細）は AI へ** — [[GEN-CCD-014_Boris Cherny 講演 Claude Codeハーネスとproduct overhang|Boris Cherny 講演 Claude Codeハーネスとproduct overhang]]「コーディングは終わった（自分がやる種類は）」
- つまり AI 時代は「要件定義＋基本設計＝spec」に人間の工数が集中し、詳細設計＝実装は AI が担う

---

## 関連

- spec 駆動（PRD/design doc/spec の3文書） → [[GEN-CCD-004_Stop Vibe Coding Spec駆動開発の5ブロック|Stop Vibe Coding Spec駆動開発の5ブロック]]
- 計画と実行の分離 → [[GEN-CCD-002_Claude Code 計画と実行を分けるワークフロー|Claude Code 計画と実行を分けるワークフロー]]
- 段取り八分・研究手法の作法 → [[GEN-ENG-003_段取り八分とリスク・備えの3段階|段取り八分とリスク・備えの3段階]]
- HITL gate・承認 → [[GEN-PRJ-003_ccc関連事例調査 ボルト内の同じアプローチ|ccc関連事例調査 ボルト内の同じアプローチ]]
- DDD・ドメイン記述が核心 → [[GEN-CCD-025_CLINEに全部賭けろ コーディングエージェント時代のプログラマ|CLINEに全部賭けろ コーディングエージェント時代のプログラマ]]
- コーディングは終わった（詳細設計=実装は AI へ） → [[GEN-CCD-014_Boris Cherny 講演 Claude Codeハーネスとproduct overhang|Boris Cherny 講演 Claude Codeハーネスとproduct overhang]]
