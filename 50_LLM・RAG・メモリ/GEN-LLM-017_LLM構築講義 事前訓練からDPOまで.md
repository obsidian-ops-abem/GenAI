---
doc_id: GEN-LLM-017
title: LLM構築講義 事前訓練からDPOまで
aliases:
- GEN-LLM-017
- 18_LLM構築講義 事前訓練からDPOまで
domain: LLM
doc_type: summary
status: active
rev: '1.0'
moc: '[[00_MOC_LLM・RAG・メモリ]]'
source_id: '[[GEN-RAW-120_LLM構築講義 事前訓練からDPOまで（出典）|GEN-RAW-120]]'
related_ids:
- '[[GEN-LLM-010_LLM数学基礎 トークン化からTransformerまで|GEN-LLM-010]]'
- '[[GEN-LLM-012_RAGの基礎 知識カットオフからneedle in a haystackまで|GEN-LLM-012]]'
- '[[GEN-LLM-016_Karpathy講演 Software 3.0とTransformerの全史|GEN-LLM-016]]'
- '[[GEN-JEV-007_Jevエコシステム 9層マップと週末プラン|GEN-JEV-007]]'
- '[[GEN-AGT-021_マージゲート4シグナル 信頼スコアの罠とレーン分離|GEN-AGT-021]]'
source: Stanford 講義「Building LLMs」（Alpaca チーム関係者）
speaker: Stanford 講師
created: 2026-10-04
tags:
- summary
- ai
- llm
- pre-training
- scaling-laws
- rlhf
- dpo
- alpaca
- systems
---

# LLM 構築講義 — 事前訓練から DPO まで

> [!info] 図番ナビ
> **図番**: `GEN-LLM-017` ｜ **台帳**: [[00_図番管理台帳]] ｜ **MOC**: [[00_MOC_LLM・RAG・メモリ]] ｜ **出典**: [[GEN-RAW-120_LLM構築講義 事前訓練からDPOまで（出典）|GEN-RAW-120]]
> **関連**: [[GEN-LLM-010_LLM数学基礎 トークン化からTransformerまで|GEN-LLM-010]], [[GEN-LLM-012_RAGの基礎 知識カットオフからneedle in a haystackまで|GEN-LLM-012]], [[GEN-LLM-016_Karpathy講演 Software 3.0とTransformerの全史|GEN-LLM-016]], [[GEN-JEV-007_Jevエコシステム 9層マップと週末プラン|GEN-JEV-007]]

> **LLM 構築の5要素（アーキテクチャ/損失/データ/評価/システム）のうち実務で効くのはデータ・評価・システム。データパイプライン（Wikipedia 参照分類器・ドメイン重み付け）・スケーリング則（Chinchilla 20トークン/パラメータ・Llama3-405B≈7,500万ドル）・SFT はフォーマット学習（LIMA）・ハルシネーションの SFT 起源仮説・DPO は PPO と同最適解で実装が桁違いに簡単・LM as judge は人間の50倍安く一致率も上（ただし長さバイアス制御要）。**

出典: [[GEN-RAW-120_LLM構築講義 事前訓練からDPOまで（出典）|LLM構築講義 事前訓練からDPOまで（出典）]]（Stanford Alpaca チーム関係者。本文はユーザー提供トランスクリプト tc/output/20260929_081451 から主題別に再構成）

---

## 一行で

Stanford の Alpaca チーム関係者による LLM 構築の全体像講義。pre-training（トークナイザー・データ・スケーリング則）から post-training（SFT→RLHF→DPO→LM as judge）まで、実務の数字つきで押さえる基礎講座。

## 核心知見（抜粋）

| トピック | 要点 |
|---|---|
| **5要素** | 学術界はアーキテクチャ/損失に集中しすぎ。**実務で効くのはデータ・評価・システム** |
| **トークナイザー** | BPE（最頻ペア反復マージ）。**数学が苦手なのは数字がトークン化され合成できないため**。GPT-4 の大変更点=コードのトークン化 |
| **データ** | Wikipedia 参照ページ由来かを分類する分類器で濾過。**コードを増やすと推論が向上**。終盤は高品質データで低学習率 |
| **スケーリング則** | 小モデルで則を当てはめ外挿→巨大モデルを長く訓練。**アーキテクチャ小差は切片だけ（10時間長く訓練が勝る）。良いデータは則自体を改善** |
| **Chinchilla** | 訓練最適=20トークン/パラメータ・**推論考慮=150**（小モデルを長く使う方が安い） |
| **Llama3-405B** | 3.8e25 flops（**1e26 の規制審査線をわざと下回る**）・16k H100×70日・**計約7,500万ドル** |
| **SFT（LIMA）** | 2,000→32,000 で変わらず。**SFT はフォーマット学習**（事前訓練分布内のユーザータイプ選択） |
| **ハルシネーション起源仮説** | 人間の答えに事前訓練で知らない事実があると「もっともらしい作り話」を学習する |
| **DPO** | RL なしで選好の尤度を直接最大化。**PPO と同じ大域最適解・実装桁違いに簡単**→標準に |
| **LM as judge** | 人間との一致率 66%（人間自身と同じ）・**50倍安い**。ただし**長さバイアス**（verbose 指示だけで勝率+14.4pt）→回帰で制御 |
| **システム** | MFU 50%で上出来。混合精度（計算16bit/重み32bit）・**オペレータ融合**（DRAM 往復を1回に） |

---

## 本ボルト内の位置付け

- **[[GEN-LLM-010_LLM数学基礎 トークン化からTransformerまで|LLM数学基礎 トークン化からTransformerまで]]（数学側）の実務側の対**。同系列の [[GEN-LLM-012_RAGの基礎 知識カットオフからneedle in a haystackまで|RAGの基礎 知識カットオフからneedle in a haystackまで]]（同コースの別回）と続き物
- **「アーキテクチャでなくデータ/評価/システム」** は [[GEN-LLM-016_Karpathy講演 Software 3.0とTransformerの全史|Karpathy講演 Software 3.0とTransformerの全史]]（2012 AlexNet で「アルゴリズムの工夫→計算とデータ」へ）の講義版裏付け
- **DPO の簡単さ・PPO の人脈起源（PPO 著者チームが ChatGPT を作った）** は [[GEN-LLM-016_Karpathy講演 Software 3.0とTransformerの全史|Karpathy講演 Software 3.0とTransformerの全史]]（Diogo Almeida=RLHF 共同発明者が TypeSafe で決定モデルへ）と共通の「RLHF 系人脈の流れ」を示す
- **LM as judge の長さバイアス** は [[GEN-JEV-007_Jevエコシステム 9層マップと週末プラン|Jevエコシステム 9層マップと週末プラン]]（jevals の独立評価・参照モデルでなく人間ラベル）・[[GEN-AGT-021_マージゲート4シグナル 信頼スコアの罠とレーン分離|マージゲート4シグナル 信頼スコアの罠とレーン分離]]（評価の作られ方を疑う）と同根
- **SFT=フォーマット学習・事前訓練=初期化** の視点は [[GEN-AGT-003_AIエージェントの正体はプロンプトだった|AIエージェントの正体はプロンプトだった]]（エージェント=構造化プロンプト）を重み側から補強
- **合成データの限界と人間+LM 協働（LM 生成+人間編集が情報量的に有望）** は [[GEN-CCD-019_Lmas講演 Context EngineeringとMemory Systemsの祭具|Lmas講演 Context EngineeringとMemory Systemsの祭具]]（dreaming）・[[GEN-AGT-022_自己改善型AIトレード機械 6段階ループと未解決の6番目|自己改善型AIトレード機械 6段階ループと未解決の6番目]]（fine-tune の6番目）に接続
- **Chinchilla の推論考慮 150 トークン/パラメータ** は [[GEN-LLM-006_Everything Fable 5 Mythosクラスとプロンプトガイド|Everything Fable 5 Mythosクラスとプロンプトガイド]]・モデル選定系ノートの背景知識

---

## 関連

- 数学側の対 → [[GEN-LLM-010_LLM数学基礎 トークン化からTransformerまで|LLM数学基礎 トークン化からTransformerまで]]
- 同コース別回 → [[GEN-LLM-012_RAGの基礎 知識カットオフからneedle in a haystackまで|RAGの基礎 知識カットオフからneedle in a haystackまで]]
- Karpathy 講演（計算とデータの歴史） → [[GEN-LLM-016_Karpathy講演 Software 3.0とTransformerの全史|Karpathy講演 Software 3.0とTransformerの全史]]
- 独立評価（人間ラベル） → [[GEN-JEV-007_Jevエコシステム 9層マップと週末プラン|Jevエコシステム 9層マップと週末プラン]]
- LM judge の信頼性 → [[GEN-AGT-021_マージゲート4シグナル 信頼スコアの罠とレーン分離|マージゲート4シグナル 信頼スコアの罠とレーン分離]]
- 合成データ → [[GEN-CCD-019_Lmas講演 Context EngineeringとMemory Systemsの祭具|Lmas講演 Context EngineeringとMemory Systemsの祭具]]
