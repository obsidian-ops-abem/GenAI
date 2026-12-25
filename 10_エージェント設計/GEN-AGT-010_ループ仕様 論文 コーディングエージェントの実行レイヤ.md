---
doc_id: GEN-AGT-010
title: ループ仕様 論文 コーディングエージェントの実行レイヤ
aliases:
- GEN-AGT-010
- 03_ループ仕様 論文 コーディングエージェントの実行レイヤ
domain: AGT
doc_type: summary
status: active
rev: '1.0'
moc: '[[00_MOC_エージェント設計]]'
source_id: '[[GEN-RAW-126_ループ仕様 論文 arxiv 2607.00038（出典）|GEN-RAW-126]]'
related_ids:
- '[[GEN-AGT-009_Loop Engineering Claude,GPT 実戦で効くもの|GEN-AGT-009]]'
- '[[GEN-AGT-020_自己レビューエージェントのGraph設計 Anthropicメソッド|GEN-AGT-020]]'
- '[[GEN-AGT-013_Graph Engineering with Claude 14-Step roadmap|GEN-AGT-013]]'
- '[[GEN-AGT-014_Graph Architectへの20ステップ5フェーズ|GEN-AGT-014]]'
- '[[GEN-OPS-002_24時間自走する自律型AIエージェントの設計図|GEN-OPS-002]]'
source: https://x.com/beamnxw/status/2083539500165149086
author: beamnxw (@beamnxw)
published: 2026-07-25
created: 2026-08-02
tags:
- summary
- ai
- loop-engineering
- paper
- loop-spec
- verifier
- stopping-rule
paper: https://arxiv.org/pdf/2607.00038v1
---

# ループ仕様 —— コーディングエージェントのための実行レイヤ

> [!info] 図番ナビ
> **図番**: `GEN-AGT-010` ｜ **台帳**: [[00_図番管理台帳]] ｜ **MOC**: [[00_MOC_エージェント設計]] ｜ **出典**: [[GEN-RAW-126_ループ仕様 論文 arxiv 2607.00038（出典）|GEN-RAW-126]]
> **関連**: [[GEN-AGT-009_Loop Engineering Claude,GPT 実戦で効くもの|GEN-AGT-009]], [[GEN-AGT-020_自己レビューエージェントのGraph設計 Anthropicメソッド|GEN-AGT-020]], [[GEN-AGT-013_Graph Engineering with Claude 14-Step roadmap|GEN-AGT-013]], [[GEN-AGT-014_Graph Architectへの20ステップ5フェーズ|GEN-AGT-014]]

> **「再利用可能なループ仕様は、明示的トリガー・検証可能目標・停止ルール・メモリをバンドルして、手動のステップバイステッププロンプティングを排除する」** — 手動プロンプティングを境界付き自己修正ループで置き換える、CS 論文（arXiv 2607.00038）が定義する「欠けていた実行レイヤ」。

出典: [[GEN-RAW-126_ループ仕様 論文 arxiv 2607.00038（出典）|ループ仕様 論文 arxiv 2607.00038（出典）]]（beamnxw @beamnxw, 2026-07-25。本文はユーザー提供クリップのポストから再構成。※論文本文未取得、詳細は arXiv に依存）

---

## 一行で

コーディングエージェントのための**「欠けていた実行レイヤ」**として **ループ仕様（loop spec）** を定義した CS 論文（arXiv 2607.00038）。ループ仕様は4要素（明示的トリガー・検証可能目標・停止ルール・メモリ）をバンドルし、**手動のステップバイステッププロンプティングを境界付き自己修正ループで置き換える**。実世界のループの70%が決定論的チェッカー・明示的終端状態・メイカー・クリティック分割で「自律ゾーン」で実行される。

## 核心: 手動プロンプティング → 境界付き自己修正ループ

ほとんどの開発者は今でも、実行のあらゆるステップでコーディングエージェントを**手動でプロンプト**している。本フレームワークはこれを:
- **境界付き自己修正エージェントループ**で置き換える
- 人間の手取り足取りを**自動化された検証ラダー**で置き換える

## ループ仕様の4要素

| 要素 | 内容 |
|---|---|
| **明示的トリガー**（explicit trigger） | ループをいつ開始するかの明示的条件 |
| **検証可能目標**（verifiable goal） | done を機械が判定できる形で定義 |
| **停止ルール**（stopping rule） | いつループを終了するかの明示的ルール |
| **メモリ**（memory） | ループ間で状態を保持 |

この4つがバンドルされることで、手動のステップバイステッププロンプティングが不要になる。

## 自律ゾーンでの実行（70%）

実世界のループの70%が以下を用いて**自律ゾーン**（人間の介入なし）で実行される:
- **決定論的チェッカー**（deterministic checkers）
- **明示的な終端状態**（explicit terminal states）
- **メイカー・クリティック分割**（maker-critic split: 生成と批評を分離）

## コメント欄の実務的洞察

- **@Systeo16**: stopping rule が実務で必要だった。Hermes がサブタスクでループし、"done" の共有契約がない。台帳制約として手書きしたが正式名があった
- **@saen_dev**: 事前に検証可能な目標を定義できることが前提。オープンエンドな研究タスク（done が分からない）では?
- **@biektive**: 新しい agent 論文はすべて「**モデルに自分で採点させるのをやめろ**」という別の言い方
- **@sindikitil**: 計画と実行の間の**欠けていたピース**。"what next" を行き来するでなく done までループ

> [!note] 論文本文未取得のため詳細は推定
> ポストは論文の紹介のみ。論文の厳密な定義・実証・定式化は [arXiv 2607.00038](https://arxiv.org/pdf/2607.00038v1) で要確認。

---

## 本ボルト内の位置付け

Loop Engineering 系の**学術的定式化**。本ボルトの Loop 系ノート群に「ループ仕様」という概念の正式名を与える:

- **4要素（トリガー・検証可能目標・停止ルール・メモリ）** は、[[GEN-AGT-009_Loop Engineering Claude,GPT 実戦で効くもの|Loop Engineering Claude,GPT 実戦で効くもの]]（実戦5原則: done 定義・接地検証器・階層的終了・コスト規律・不可逆前チェック）を学術的に定式化。特に「**検証可能目標**」「**停止ルール**」は done 定義・階層的終了の正式概念化
- **「メイカー・クリティック分割」** は、[[GEN-AGT-020_自己レビューエージェントのGraph設計 Anthropicメソッド|自己レビューエージェントのGraph設計 Anthropicメソッド]]（見えない2人のレビューア・judge を先に構築）や [[GEN-AGT-013_Graph Engineering with Claude 14-Step roadmap|Graph Engineering with Claude 14-Step roadmap]]（step09 verifier 3パターン: adversarial/diverse/judge）の「生成と検証の分離」の学術名
- **「決定論的チェッカー」** は、[[GEN-AGT-020_自己レビューエージェントのGraph設計 Anthropicメソッド|自己レビューエージェントのGraph設計 Anthropicメソッド]]（退屈なチェックを決定論化・コストで配置）・[[GEN-AGT-014_Graph Architectへの20ステップ5フェーズ|Graph Architectへの20ステップ5フェーズ]]（Step 6 全ノードが LLM でない・関数で検証）と同思想の定式化
- **「境界付き自己修正ループ」** は、[[GEN-OPS-002_24時間自走する自律型AIエージェントの設計図|24時間自走する自律型AIエージェントの設計図]]（状態機械優先・7原則）・[[GEN-OPS-001_エージェントファクトリの作り方 ビルダーズガイド|エージェントファクトリの作り方 ビルダーズガイド]]（検証ステーション）が実務で主張した「境界付き」を学術的に表現
- **「欠けていた実行レイヤ」** は、[[GEN-AGT-008_ループエンジニアリング14ステップ|ループエンジニアリング14ステップ]]（@0xCodez・プロンプターからループ設計者へ）が直感的に論じた「プロンプトからループへ」の移行の、CS としての正当化
- **@biektive の「モデルに自分で採点させるのをやめろ」** は、本ボルト全体の verifier 系思想（[[GEN-AGT-009_Loop Engineering Claude,GPT 実戦で効くもの|Loop Engineering Claude,GPT 実戦で効くもの]]・[[GEN-AGT-020_自己レビューエージェントのGraph設計 Anthropicメソッド|自己レビューエージェントのGraph設計 Anthropicメソッド]]・[[GEN-AGT-013_Graph Engineering with Claude 14-Step roadmap|Graph Engineering with Claude 14-Step roadmap]]）の核心を一句で表現。**外部の検証器・決定論的チェッカーがループの信頼性の源泉**

## 関連

- Loop 実戦5原則（4要素の実戦版） → [[GEN-AGT-009_Loop Engineering Claude,GPT 実戦で効くもの|Loop Engineering Claude,GPT 実戦で効くもの]]
- メイカー・クリティック分割（verifier 3パターン） → [[GEN-AGT-020_自己レビューエージェントのGraph設計 Anthropicメソッド|自己レビューエージェントのGraph設計 Anthropicメソッド]]・[[GEN-AGT-013_Graph Engineering with Claude 14-Step roadmap|Graph Engineering with Claude 14-Step roadmap]]
- 決定論的チェッカー・全ノードが LLM でない → [[GEN-AGT-014_Graph Architectへの20ステップ5フェーズ|Graph Architectへの20ステップ5フェーズ]]
- 境界付き自己修正ループ → [[GEN-OPS-002_24時間自走する自律型AIエージェントの設計図|24時間自走する自律型AIエージェントの設計図]]・[[GEN-OPS-001_エージェントファクトリの作り方 ビルダーズガイド|エージェントファクトリの作り方 ビルダーズガイド]]
- プロンプトからループへ → [[GEN-AGT-008_ループエンジニアリング14ステップ|ループエンジニアリング14ステップ]]
