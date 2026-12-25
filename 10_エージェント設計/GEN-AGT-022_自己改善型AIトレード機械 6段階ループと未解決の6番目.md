---
doc_id: GEN-AGT-022
title: 自己改善型AIトレード機械 6段階ループと未解決の6番目
aliases:
- GEN-AGT-022
- 06_自己改善型AIトレード機械 6段階ループと未解決の6番目
domain: AGT
secondary_domains:
- OPS
doc_type: summary
status: active
rev: '1.0'
moc: '[[00_MOC_エージェント設計]]'
source_id: '[[GEN-RAW-095_自己改善型AIトレード機械 6段階ループと未解決の6番目（出典）|GEN-RAW-095]]'
related_ids:
- '[[GEN-AGT-009_Loop Engineering Claude,GPT 実戦で効くもの|GEN-AGT-009]]'
- '[[GEN-AGT-008_ループエンジニアリング14ステップ|GEN-AGT-008]]'
- '[[GEN-AGT-020_自己レビューエージェントのGraph設計 Anthropicメソッド|GEN-AGT-020]]'
- '[[GEN-AGT-019_Graph of Loops Claude Code完全システム10リポジトリ|GEN-AGT-019]]'
- '[[GEN-AGT-021_マージゲート4シグナル 信頼スコアの罠とレーン分離|GEN-AGT-021]]'
source: https://x.com/antpalkin/status/2085431604906766385
author: antpalkin（@antpalkin）
published: 2026-08-07
created: 2026-08-08
tags:
- summary
- ai
- agent-design
- self-improving
- loop
- quant
- memory
- post-mortem
---

# 自己改善型AIトレード機械 — 6段階ループと未解決の6番目

> [!info] 図番ナビ
> **図番**: `GEN-AGT-022` ｜ **台帳**: [[00_図番管理台帳]] ｜ **MOC**: [[00_MOC_エージェント設計]] ｜ **出典**: [[GEN-RAW-095_自己改善型AIトレード機械 6段階ループと未解決の6番目（出典）|GEN-RAW-095]]
> **関連**: [[GEN-AGT-009_Loop Engineering Claude,GPT 実戦で効くもの|GEN-AGT-009]], [[GEN-AGT-008_ループエンジニアリング14ステップ|GEN-AGT-008]], [[GEN-AGT-020_自己レビューエージェントのGraph設計 Anthropicメソッド|GEN-AGT-020]], [[GEN-AGT-019_Graph of Loops Claude Code完全システム10リポジトリ|GEN-AGT-019]]

> **quant desk のループは6段階（Research→Code→Backtest→Live→Post-mortem→Fine-tune）。5段階は解決済み（チャットボックス化）。未解決の6番目=fine-tune（persistent world model・負の結果を記憶する仮説グラフ）だけが「単発のボット」を「複利で改善する機械」に変える。全構成要素（vector memory・episodic stores・LangGraph）は今日存在するが、エンドツーエンドで組み上げた者はいない。**

出典: [[GEN-RAW-095_自己改善型AIトレード機械 6段階ループと未解決の6番目（出典）|自己改善型AIトレード機械 6段階ループと未解決の6番目（出典）]]（@antpalkin, 2026-08-07。本文はクリップ全文を使用。※Horizon AI / Kalshi 紹介のプロモーション色強いが、6段階ループの構造分析と未解決部分の指摘は汎用的知見）

---

## 一行で

@antpalkin による自己改善型AIトレードエージェントの現状分析。quant desk の6段階ループのうち5段階（Research/Code/Backtest/Live/Post-mortem）は AI で崩壊済み・6段階目（Fine-tune = 負の結果を記憶する永続的仮説グラフ）だけが未解決で、それが「複利で改善する機械」への鍵。

## 6段階ループ（核心）

| # | 段階 | 状態 | AI での実現 |
|---|---|---|---|
| 1 | **Research** | ✅ 解決 | agent swarm が200のフィリング/トランスクリプト/オプションフローを読む。**並列専門 agent で推論中のクロストークなし**（互いにアンカーしない） |
| 2 | **Code** | ✅ 解決 | Claude Code 型の agentic loop が書く/実行/デバッグ/書き直す。戦略コードは小さく仕様が明確でテスト容易 — coding agent の完璧なタスク |
| 3 | **Backtest** | ✅ 解決 | 5年バックテスト12秒。walk-forward・Monte Carlo・Deflated Sharpe。**破壊者 agent が戦略が死ぬ条件を見つける専門役**（2倍取引コスト・過去最悪10レジームで攻撃） |
| 4 | **Live** | ✅ 解決 | broker API・kill switch。**kill switch はコードにあり・システムプロンプトでない**（プロンプトのリスク制限は「提案」に過ぎず・動機付けられた推論チェーンは説得して突破する） |
| 5 | **Post-mortem** | ✅ 解決 | 全決定を reasoning trace 付きでログ。**critic agent がジャーナルを読み繰り返すパターンを浮かび上がらせる**。臨床試験のトリック: **テスト前に予想結果を書き・不変に保存・比較**（ゴールポスト移動防止） |
| 6 | **Fine-tune** | ❌ **未解決** | **負けトレードの教訓がログファイルに留まり、次の戦略がそれを知らない。毎サイクルほぼ同じ場所から開始** |

## 6番目（Fine-tune）が未解決 — なぜ重要か

> **「負の結果は quant research で最も過小評価された資産であり、現在それを保持するシステムが存在しない」**

これを閉じると**自分のトレードの永続的世界モデル（persistent world model）**が現れる:
- **何がテストされ失敗したか**を覚える仮説グラフ
- 何が確認されたが牛市条件のみか
- 何が未試行か
- 全ての過去の間違いを、それが起きた市場レジームと共に明示的に記録

> agent がこのグラフを前へ運ぶと、**自分の間違いを全て明示的に記録しているため繰り返さない**

### 全構成要素は今日存在する
- Vector memory・episodic stores・**LangGraph orchestration**（state を run 間で永続化する agentic graph）
- だが**リアルマネーと正直なコスト計算でエンドツーエンドで組み上げた者はいない。「数ヶ月以内・数年以内でなく」**

## 複利が始まる瞬間

> **「1つの賢い戦略でなく、毎週わずかに良い戦略を永遠に生産する機械。あなたは何をリスク許容するかを決めるだけ」**

- Renaissance は最も厳格にループを回して勝った
- Jane Street は3,500人を雇い$396億稼いだ
- **「サイクルがゲームの全て。それはただ高価でなくなった」**

---

## 本ボルト内の位置付け

本記事は quant/トレード領域だが、核心は**エージェントの自己改善ループ・検証器・永続的記憶**で本ボルト主題と直接通底:

- **6段階ループ（Research→Code→Backtest→Live→Post-mortem→Fine-tune）** は [[GEN-AGT-009_Loop Engineering Claude,GPT 実戦で効くもの|Loop Engineering Claude,GPT 実戦で効くもの]]（Loop の反復・done定義・接地検証器）・[[GEN-AGT-008_ループエンジニアリング14ステップ|ループエンジニアリング14ステップ]]（プロンプター→ループ設計者）の具体業界適用。特に **Post-mortem + Fine-tune** は Loop の「学習して次を良くする」の核心
- **「破壊者 agent（戦略が死ぬ条件を見つける専門役・2倍コスト・最悪レジーム）」** は [[GEN-AGT-020_自己レビューエージェントのGraph設計 Anthropicメソッド|自己レビューエージェントのGraph設計 Anthropicメソッド]]（judge先構築・わざと壊す）・[[GEN-AGT-019_Graph of Loops Claude Code完全システム10リポジトリ|Graph of Loops Claude Code完全システム10リポジトリ]]（L5 claude-review-loop・第2モデル署名までブロック）・[[GEN-AGT-021_マージゲート4シグナル 信頼スコアの罠とレーン分離|マージゲート4シグナル 信頼スコアの罠とレーン分離]]（決定論的チェック）と同根。**adversarial verifier** の具体実装
- **「kill switch はコードにあり・プロンプトでない」** は [[GEN-CCD-026_Claudeはorchestrator専念 hook強制の分業|Claudeはorchestrator専念 hook強制の分業]]（hook で構造的強制・規約でなく）・[[GEN-OPS-001_エージェントファクトリの作り方 ビルダーズガイド|エージェントファクトリの作り方 ビルダーズガイド]]（権限はモデル外で強制・プロンプトは決定に入らない）と完全に同思想。**「プロンプトのリスク制限は提案に過ぎず・動機付けられた推論は突破する」**は本ボルト運用への重要警告
- **「critic agent がジャーナルを読み繰り返すパターンを発見」** は [[GEN-CCD-019_Lmas講演 Context EngineeringとMemory Systemsの祭具|Lmas講演 Context EngineeringとMemory Systemsの祭具]]（dreaming・out-of-band で cross-session パターン発見）・本ボルトの Lint 操作（矛盾・繰り返し言及の検出）と同じ。**post-mortem の critic = dreaming**
- **「負の結果を記憶する永続的仮説グラフ・6番目の未解決」** は [[GEN-CCD-017_Memory Engineering 最も見過ごされる層|Memory Engineering 最も見過ごされる層]]（memory engineering の4要素・active maintenance）・[[GEN-CCD-019_Lmas講演 Context EngineeringとMemory Systemsの祭具|Lmas講演 Context EngineeringとMemory Systemsの祭具]]（in-band memory の限界・out-of-band dreaming）の**トレード領域での具体化**。「負の結果（negative results）」は memory engineering で最も過小評価される「何を忘れずに残すか」の核心
- **「テスト前に予想を書き・不変に保存・比較（preregistration）」** は [[GEN-AGT-004_Agent Harness vs Loop vs Graph Engineering|Agent Harness vs Loop vs Graph Engineering]]（Loop の stop rule・証拠で止まる）・ccc の[[GEN-PRJ-003_ccc関連事例調査 ボルト内の同じアプローチ|ccc関連事例調査 ボルト内の同じアプローチ]]（伝言ゲーム対策・ルール引用強制）と同根。**ゴールポスト移動防止**は検証の信頼性の基盤
- **「LangGraph orchestration・state を run 間で永続化」** は [[GEN-LLM-007_LangGraph Academy エージェント構築のコース|LangGraph Academy エージェント構築のコース]]（checkpoint・long-term store・namespace）の production 実装例

---

## 関連

- Loop の反復・接地検証器 → [[GEN-AGT-009_Loop Engineering Claude,GPT 実戦で効くもの|Loop Engineering Claude,GPT 実戦で効くもの]]
- adversarial verifier（破壊者 agent） → [[GEN-AGT-020_自己レビューエージェントのGraph設計 Anthropicメソッド|自己レビューエージェントのGraph設計 Anthropicメソッド]]
- 検証でブロック（L5 claude-review-loop） → [[GEN-AGT-019_Graph of Loops Claude Code完全システム10リポジトリ|Graph of Loops Claude Code完全システム10リポジトリ]]
- 決定論的チェック（マージゲート） → [[GEN-AGT-021_マージゲート4シグナル 信頼スコアの罠とレーン分離|マージゲート4シグナル 信頼スコアの罠とレーン分離]]
- kill switch はコードで（hook 強制） → [[GEN-CCD-026_Claudeはorchestrator専念 hook強制の分業|Claudeはorchestrator専念 hook強制の分業]]
- 権限はモデル外で → [[GEN-OPS-001_エージェントファクトリの作り方 ビルダーズガイド|エージェントファクトリの作り方 ビルダーズガイド]]
- dreaming（cross-session パターン発見） → [[GEN-CCD-019_Lmas講演 Context EngineeringとMemory Systemsの祭具|Lmas講演 Context EngineeringとMemory Systemsの祭具]]
- Memory Engineering（負の結果を記憶） → [[GEN-CCD-017_Memory Engineering 最も見過ごされる層|Memory Engineering 最も見過ごされる層]]
- 証拠で止まる（preregistration・ゴールポスト防止） → [[GEN-AGT-004_Agent Harness vs Loop vs Graph Engineering|Agent Harness vs Loop vs Graph Engineering]]
- LangGraph state 永続化 → [[GEN-LLM-007_LangGraph Academy エージェント構築のコース|LangGraph Academy エージェント構築のコース]]
- ccc 伝言ゲーム対策（ルール引用） → [[GEN-PRJ-003_ccc関連事例調査 ボルト内の同じアプローチ|ccc関連事例調査 ボルト内の同じアプローチ]]
