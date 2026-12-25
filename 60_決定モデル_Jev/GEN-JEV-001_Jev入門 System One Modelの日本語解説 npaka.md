---
doc_id: GEN-JEV-001
title: Jev入門 System One Modelの日本語解説 npaka
aliases:
- GEN-JEV-001
- 01_Jev入門 System One Modelの日本語解説 npaka
domain: JEV
doc_type: summary
status: active
rev: '1.0'
moc: '[[00_MOC_決定モデル_Jev]]'
source_id: '[[GEN-RAW-114_Jev入門 System One Modelの日本語解説 npaka（出典）|GEN-RAW-114]]'
related_ids:
- '[[GEN-JEV-002_Jev Engineering 決定と生成を分離するSystem One|GEN-JEV-002]]'
- '[[GEN-JEV-003_Jev Engineering実践ガイド 分割と失敗モード|GEN-JEV-003]]'
- '[[GEN-JEV-004_Jevは誰のためのモデルか 汎用Decision Model|GEN-JEV-004]]'
- '[[GEN-AGT-021_マージゲート4シグナル 信頼スコアの罠とレーン分離|GEN-AGT-021]]'
- '[[GEN-OPS-014_スマホからPCのcodexとccをリモート操作|GEN-OPS-014]]'
source: https://note.com/npaka/n/n6f8dd30a5fa4
author: npaka
published: 2026-09-16
created: 2026-09-24
tags:
- summary
- ai
- jev
- system-one
- intro
- japanese
- parallel-sampler
---

# Jev 入門 — System One Model の日本語解説（npaka）

> [!info] 図番ナビ
> **図番**: `GEN-JEV-001` ｜ **台帳**: [[00_図番管理台帳]] ｜ **MOC**: [[00_MOC_決定モデル_Jev]] ｜ **出典**: [[GEN-RAW-114_Jev入門 System One Modelの日本語解説 npaka（出典）|GEN-RAW-114]]
> **関連**: [[GEN-JEV-002_Jev Engineering 決定と生成を分離するSystem One|GEN-JEV-002]], [[GEN-JEV-003_Jev Engineering実践ガイド 分割と失敗モード|GEN-JEV-003]], [[GEN-JEV-004_Jevは誰のためのモデルか 汎用Decision Model|GEN-JEV-004]], [[GEN-AGT-021_マージゲート4シグナル 信頼スコアの罠とレーン分離|GEN-AGT-021]]

> **Jev の日本語入門決定版。「非構造化された状態を入力し、型付きの確率的な判断を出力」。高速性の源泉は parallel sampler（複数判断の並列出力）+ 新アーキテクチャ + RLCD。DOOM を10Hz・約7ドル/時で操作。「型が正しい」と「判断が正しい」は別。日本からの利用ではNW遅延に注意。「スマートなif文」として全所に配置。**

出典: [[GEN-RAW-114_Jev入門 System One Modelの日本語解説 npaka（出典）|Jev入門 System One Modelの日本語解説 npaka（出典）]]（npaka / note, 2026-09-16。本文はクリップ全文を使用）

---

## 一行で

npaka による Jev の体系的日本語入門。概念（System One）・高速性の技術的説明（parallel sampler・RLCD）・DOOM リアルタイムデモ・LLM との違い・組み合わせ方を整理。日本語読者の最初の一篇に最適。

## 核心 — Jev ノート群における本記事の役割

| 他の Jev ノート | 本記事の差分 |
|---|---|
| [[GEN-JEV-002_Jev Engineering 決定と生成を分離するSystem One\|Jev Engineering 決定と生成を分離するSystem One]]（10ステップ） | 実装前の**概念の体系的理解** |
| [[GEN-JEV-003_Jev Engineering実践ガイド 分割と失敗モード\|Jev Engineering実践ガイド 分割と失敗モード]]（実務） | **parallel sampler・RLCD の技術説明**が最も明確 |
| [[GEN-JEV-004_Jevは誰のためのモデルか 汎用Decision Model\|Jevは誰のためのモデルか 汎用Decision Model]]（ポジショニング） | **リアルタイム応用**（ロボット・10Hz）の具体像 |

## 技術的ポイント

- **「unstructured state in, typed probabilistic decisions out」** — TypeSafe の公式表現
- **parallel sampler**: LLM はトークン毎の逐次生成。Jev は**複数の判断を並列出力**（敵がいる？0.96 / 攻撃？0.84 / 左？0.13 / 右？0.81）。これが高速性の設計上の源泉
- **DOOM デモ**: 10Hz（平均100ms/判断）・**約7ドル/時**。画面でなく**構造化データ+テキスト**のゲーム状態を渡す
- **応用範囲**: 100ms 前後はモーター直接のサーボ制御には向かないが、**対象物選択・行動切替・異常検出など数Hz〜10Hzの上位判断**は可能
- **日本からの注意**: 70ms は米国西海岸測定。**クラウド API では NW 遅延が加わる**

## LLM との違い（Structured Outputs との本質差）

- LLM は「生成 → 必要なら出力形式を制約」。Jev は**最初から型付き判断+確率を出力する設計**
- **「ハルシネーションしない」= 定義済み型・選択肢以外を出力しない、の意**。「判断を間違えない」ではない
- **「型が正しい」ことと「判断が正しい」ことは別**

## 組み合わせ

- ユーザー → Agent →（Jev: 高速分類・判断 ／ LLM: 推論・文章・コード生成）
- **「スマートなif文」（smart if-statements）** — AI 版 if 文としてアプリの各所に配置

---

## 本ボルト内の位置付け

- **Jev ノート群の日本語入門**: 他が英語一次資料（ガイド・実務・ポジショニング）なのに対し、本記事は日本語で概念→技術→応用を一通り押さえる。Jev 系5ノートの「読み順」は本記事→05_→07_→08_→14_
- **「parallel sampler で複数判断を並列出力」** は [[GEN-JEV-002_Jev Engineering 決定と生成を分離するSystem One|Jev Engineering 決定と生成を分離するSystem One]]（全質問を並行評価）・[[GEN-JEV-003_Jev Engineering実践ガイド 分割と失敗モード|Jev Engineering実践ガイド 分割と失敗モード]]（「全部一度に聞く・LLMの直感が反転」）の技術的根拠
- **「型が正しい≠判断が正しい」** は [[GEN-JEV-003_Jev Engineering実践ガイド 分割と失敗モード|Jev Engineering実践ガイド 分割と失敗モード]]（「ハルシネーション不能」は語感より狭い・構成による主張）の日本語版。**構造化出力を信用しすぎない**視点は [[GEN-AGT-021_マージゲート4シグナル 信頼スコアの罠とレーン分離|マージゲート4シグナル 信頼スコアの罠とレーン分離]] とも通底
- **「10Hz・上位判断は可能・サーボ制御は不可」** の写实的能力境界は [[GEN-JEV-003_Jev Engineering実践ガイド 分割と失敗モード|Jev Engineering実践ガイド 分割と失敗モード]]（jaggedness・失敗モード）と同じ「形のある道具」観
- **「小さなAI判断を大量かつ高速に」** は [[GEN-JEV-004_Jevは誰のためのモデルか 汎用Decision Model|Jevは誰のためのモデルか 汎用Decision Model]]（1日20億 decision）の原則宣言版
- **日本からの NW 遅延** は実務上の重要注記。[[GEN-OPS-014_スマホからPCのcodexとccをリモート操作|スマホからPCのcodexとccをリモート操作]] 等のネットワーク設計と同様の配慮

---

## 関連

- Jev ガイド（10ステップ） → [[GEN-JEV-002_Jev Engineering 決定と生成を分離するSystem One|Jev Engineering 決定と生成を分離するSystem One]]
- 失敗モード・実務 → [[GEN-JEV-003_Jev Engineering実践ガイド 分割と失敗モード|Jev Engineering実践ガイド 分割と失敗モード]]
- ポジショニング → [[GEN-JEV-004_Jevは誰のためのモデルか 汎用Decision Model|Jevは誰のためのモデルか 汎用Decision Model]]
- コンテキスト圧縮実践 → [[GEN-JEV-005_Claude Code×Jev コンテキスト91%節約|Claude Code×Jev コンテキスト91%節約]]
- オープン替代（自作） → [[GEN-JEV-006_自作Jevを17ドルでファインチューニング Together Tev|自作Jevを17ドルでファインチューニング Together Tev]]
