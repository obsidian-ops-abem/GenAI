---
doc_id: GEN-AGT-000
title: "00_MOC_エージェント設計"
aliases:
  - "GEN-AGT-000"
domain: AGT
doc_type: moc
status: active
rev: "1.0"
created: 2026-12-26
updated: 2026-12-26
tags:
  - moc
  - domain-agt
---

# 00_MOC_エージェント設計（`AGT`）

> [!info] 図番ナビ
> **図番**: `GEN-AGT-000` ｜ **台帳**: [[00_図番管理台帳]] ｜ **フォルダ**: `10_エージェント設計/` ｜ **所管件数**: 22件

**領域概要**: Harness/Loop/Graph設計論・Loop実践・Graph実装・検証器・マージゲート

## 推奨読み順

[[GEN-AGT-001_LOOP vs GRAPH vs HARNESS ENGINEERING|GEN-AGT-001]]（3層概念）→ [[GEN-AGT-002_Prompt to Graph Engineering 5層の統一モデル|GEN-AGT-002]]（5層）→ [[GEN-AGT-007_Harness Engineering 壊れないAIエージェントの作り方|GEN-AGT-007]]（Harness）→ [[GEN-AGT-008_ループエンジニアリング14ステップ|GEN-AGT-008]]（Loop）→ [[GEN-AGT-011_Graph Engineering エージェントを行列から解放する|GEN-AGT-011]]（Graph）→ [[GEN-AGT-018_Graph Engineering 最大の間違い Loop↔Graph判断|GEN-AGT-018]]（判断）

## 所属ノート一覧（22件）

| 図番 | タイトル | 種別 | 状態 | 出典 | 要旨 |
|---|---|---|---|---|---|
| `GEN-AGT-001` | [[GEN-AGT-001_LOOP vs GRAPH vs HARNESS ENGINEERING\|LOOP vs GRAPH vs HARNESS ENGINEERING]] | summary | active (未読) | [[GEN-RAW-008_LOOP vs GRAPH vs HARNESS ENGINEERING（出典）\|GEN-RAW-008]] | AIエージェント設計をHarness/Loop/Graphの3層で診断するフレームの要約 |
| `GEN-AGT-002` | [[GEN-AGT-002_Prompt to Graph Engineering 5層の統一モデル\|Prompt to Graph Engineering 5層の統一モデル]] | summary | active (未読) | [[GEN-RAW-012_Prompt to Graph Engineering 5層モデル（出典）\|GEN-RAW-012]] | Prompt/Context/Harness/Loop/Graphの5層を「作業単位」で統一するフレームの要約 |
| `GEN-AGT-003` | [[GEN-AGT-003_AIエージェントの正体はプロンプトだった\|AIエージェントの正体はプロンプトだった]] | summary | active (未読) | [[GEN-RAW-020_AIエージェントの正体はプロンプトだった（出典）\|GEN-RAW-020]] | エージェントの自律性の正体は「高度に構造化されたプロンプト」にあると喝破する概念解説の要約 |
| `GEN-AGT-004` | [[GEN-AGT-004_Agent Harness vs Loop vs Graph Engineering\|Agent Harness vs Loop vs Graph Engineering]] | summary | active | [[GEN-RAW-027_Agent Harness vs Loop vs Graph Engineering（出典）\|GEN-RAW-027]] | Harness(基盤)/Loop(線形)/Graph(非線形)を「競合ではなく同じシステムの異なる部分」と整理。LoopとGraphは… |
| `GEN-AGT-005` | [[GEN-AGT-005_Graph Engineering 入門 What It Is\|Graph Engineering 入門 What It Is]] | summary | active | [[GEN-RAW-057_Graph Engineering What It Is and How to Actually Use It（出典）\|GEN-RAW-057]] | Mahaximus(@Mahaximus_)によるGraph Engineering入門。node（作業単位）とedge（真の依存）の… |
| `GEN-AGT-006` | [[GEN-AGT-006_5層モデル各層の作業単位 プロンプトからグラフへ\|5層モデル各層の作業単位 プロンプトからグラフへ]] | summary | active | [[GEN-RAW-073_5層モデル各層の作業単位 プロンプトからグラフへ（出典）\|GEN-RAW-073]] | @nicos_aiによる5層（Prompt/Context/Harness/Loop/Graph）の精緻解説。各層は置き換えでなく包み… |
| `GEN-AGT-007` | [[GEN-AGT-007_Harness Engineering 壊れないAIエージェントの作り方\|Harness Engineering 壊れないAIエージェントの作り方]] | summary | active | [[GEN-RAW-116_Harness Engineering 壊れないAIエージェントの作り方（出典）\|GEN-RAW-116]] | @0xwhrrari(LOOP vs GRAPH vs HARNESS ENGINEERINGと同一著者)によるHarness Eng… |
| `GEN-AGT-008` | [[GEN-AGT-008_ループエンジニアリング14ステップ\|ループエンジニアリング14ステップ]] | summary | active (未読) | [[GEN-RAW-010_Loop engineering 14-step roadmap（出典）\|GEN-RAW-010]] | プロンプターからループ設計者への14ステップ・3段階ロードマップの要約 |
| `GEN-AGT-009` | [[GEN-AGT-009_Loop Engineering Claude,GPT 実戦で効くもの\|Loop Engineering Claude,GPT 実戦で効くもの]] | summary | active | [[GEN-RAW-029_Loop Engineering Claude,GPT 実戦で効くもの（出典）\|GEN-RAW-029]] | Khairallah(@eng_khairallah1)によるloop engineering実戦解説。Loop vs Chainの判… |
| `GEN-AGT-010` | [[GEN-AGT-010_ループ仕様 論文 コーディングエージェントの実行レイヤ\|ループ仕様 論文 コーディングエージェントの実行レイヤ]] | summary | active | [[GEN-RAW-126_ループ仕様 論文 arxiv 2607.00038（出典）\|GEN-RAW-126]] | beamnxw(@beamnxw)紹介のCS論文(arXiv 2607.00038)。コーディングエージェントのための「欠けていた実行… |
| `GEN-AGT-011` | [[GEN-AGT-011_Graph Engineering エージェントを行列から解放する\|Graph Engineering エージェントを行列から解放する]] | summary | active (未読) | [[GEN-RAW-005_Graph Engineering How to Stop Building AI Agents That Wait i\|GEN-RAW-005]] | ノード/エッジ/6トポロジーでエージェントをグラフとして設計する実践ガイドの要約 |
| `GEN-AGT-012` | [[GEN-AGT-012_Graph Engineering Clearly Explained\|Graph Engineering Clearly Explained]] | summary | active (未読) | [[GEN-RAW-024_Graph Engineering Clearly Explained（出典）\|GEN-RAW-024]] | 5層モデル(02_Prompt to Graph)の続編。Graph層を掘り下げ、nodes/edges/shared state・始… |
| `GEN-AGT-013` | [[GEN-AGT-013_Graph Engineering with Claude 14-Step roadmap\|Graph Engineering with Claude 14-Step roadmap]] | summary | active | [[GEN-RAW-043_Graph Engineering with Claude 14-Step roadmap（出典）\|GEN-RAW-043]] | 0xCodez(@0xCodez)によるGraph版14ステップ完全コース。ループエンジニアリング14ステップ(Loop版)の対。直線… |
| `GEN-AGT-014` | [[GEN-AGT-014_Graph Architectへの20ステップ5フェーズ\|Graph Architectへの20ステップ5フェーズ]] | summary | active | [[GEN-RAW-044_Graph Architectへの20ステップ5フェーズ（出典）\|GEN-RAW-044]] | Khairallah(@eng_khairallah1)によるグラフアーキテクトへの20ステップ5フェーズ学習ロードマップ。Loop … |
| `GEN-AGT-015` | [[GEN-AGT-015_LangGraphワークショップ 信頼性のあるエージェントの構築とテスト\|LangGraphワークショップ 信頼性のあるエージェントの構築とテスト]] | summary | active | [[GEN-RAW-059_LangGraphワークショップ 信頼性のあるエージェントの構築とテスト（出典）\|GEN-RAW-059]] | LangChainチームによる3時間ワークショップ(文字起こし)。Chain vs React agentの中間としてLangGrap… |
| `GEN-AGT-016` | [[GEN-AGT-016_ADKワークショップ 仮想試着室とADK2グラフワークフロー\|ADKワークショップ 仮想試着室とADK2グラフワークフロー]] | summary | active | [[GEN-RAW-119_ADKワークショップ 仮想試着室とADK2グラフワークフロー（出典）\|GEN-RAW-119]] | Google WS(前半: ADK Go×Flutterで仮想試着室・4エージェント・session/artifacts・state=… |
| `GEN-AGT-017` | [[GEN-AGT-017_LOOP→GRAPH→HARNESSパイプラインを一気通貫で実装する\|LOOP→GRAPH→HARNESSパイプラインを一気通貫で実装する]] | summary | active (未読) | [[GEN-RAW-009_LOOP→GRAPH→HARNESSパイプラインを一気通貫で実装する（出典）\|GEN-RAW-009]] | 同じ3層フレームをコード実装まで一気通貫でやってみせるチュートリアルの要約 |
| `GEN-AGT-018` | [[GEN-AGT-018_Graph Engineering 最大の間違い Loop↔Graph判断\|Graph Engineering 最大の間違い Loop↔Graph判断]] | summary | active | [[GEN-RAW-031_Graph Engineering 最大の間違い Loop↔Graph判断（出典）\|GEN-RAW-031]] | wandermist(@wandermist)による「最大の間違い＝必要でないのにグラフを作ること」。ループは1ノードのグラフ、グラフ… |
| `GEN-AGT-019` | [[GEN-AGT-019_Graph of Loops Claude Code完全システム10リポジトリ\|Graph of Loops Claude Code完全システム10リポジトリ]] | summary | active | [[GEN-RAW-037_Graph of Loops Claude Code完全システム10リポジトリ（出典）\|GEN-RAW-037]] | Granite0x(@Granite0x)によるGraph+Loop二層統合の実践ガイド。Graph(G1-G4)とLoop(L1-L… |
| `GEN-AGT-020` | [[GEN-AGT-020_自己レビューエージェントのGraph設計 Anthropicメソッド\|自己レビューエージェントのGraph設計 Anthropicメソッド]] | summary | active | [[GEN-RAW-048_自己レビューエージェントのGraph設計 Anthropicメソッド（出典）\|GEN-RAW-048]] | undefinedKi(@undefinedKi)による自己レビューエージェントのGraph構築8ステップ完全ガイド。Anthropi… |
| `GEN-AGT-021` | [[GEN-AGT-021_マージゲート4シグナル 信頼スコアの罠とレーン分離\|マージゲート4シグナル 信頼スコアの罠とレーン分離]] | summary | active | [[GEN-RAW-068_マージゲート4シグナル 信頼スコアの罠（出典）\|GEN-RAW-068]] | @hanakoxbtによるマージゲート設計。4シグナル(決定論的チェック/評価の軌跡/リバート履歴/信頼スコア)のうちエージェントが影… |
| `GEN-AGT-022` | [[GEN-AGT-022_自己改善型AIトレード機械 6段階ループと未解決の6番目\|自己改善型AIトレード機械 6段階ループと未解決の6番目]] | summary | active | [[GEN-RAW-095_自己改善型AIトレード機械 6段階ループと未解決の6番目（出典）\|GEN-RAW-095]] | @antpalkinによる自己改善型AIトレードエージェント分析。quant deskの6段階ループ(Research→Code→Ba… |

## 他機能からの横断参照（`secondary_domains: [AGT]`・13件）

| 図番 | 主機能 | タイトル | 要旨 |
|---|---|---|---|
| `GEN-OPS-001` | `OPS` | [[GEN-OPS-001_エージェントファクトリの作り方 ビルダーズガイド\|エージェントファクトリの作り方 ビルダーズガイド]] | Av1dlive(@Av1dlive)によるAgent Factory完全構築ガイド(約5400語)。5ステーション(ABOM/組立/… |
| `GEN-OPS-004` | `OPS` | [[GEN-OPS-004_YC QM マルチプレイヤーエージェントハーネス\|YC QM マルチプレイヤーエージェントハーネス]] | Y Combinator(@ycombinator)が社内使用していたマルチエージェントハーネス「QM」をMITでOSS化(yc-so… |
| `GEN-OPS-009` | `OPS` | [[GEN-OPS-009_ジェネレータ×エバリュエータハーネスで長時間走るエージェント\|ジェネレータ×エバリュエータハーネスで長時間走るエージェント]] | Ash×Andrew(Anthropic Claude Codeチーム)によるエンジニアカンファレンス(文字起こし)。長時間走る3障害… |
| `GEN-LLM-002` | `LLM` | [[GEN-LLM-002_LangChain エージェント・エンジニアリング・プラットフォーム\|LangChain エージェント・エンジニアリング・プラットフォーム]] | LLMアプリを組むための基盤ライブラリ群（Core/Deep Agents/LangGraph）の要約 |
| `GEN-LLM-007` | `LLM` | [[GEN-LLM-007_LangGraph Academy エージェント構築のコース\|LangGraph Academy エージェント構築のコース]] | LangChain公式LangGraph Academyコース(Module1-6)。Chain(固定制御)vs Agent(LLM定… |
| `GEN-LLM-014` | `LLM` | [[GEN-LLM-014_OmniAppワークショップ マルチモーダルAIエージェント\|OmniAppワークショップ マルチモーダルAIエージェント]] | Google Cloud Space Class(Annie・3時間ハンズオン)。OmniApp(perceive→reason→ex… |
| `GEN-JEV-002` | `JEV` | [[GEN-JEV-002_Jev Engineering 決定と生成を分離するSystem One\|Jev Engineering 決定と生成を分離するSystem One]] | @0xMovez紹介/Jev by TypeSafe AI。System One決定特化モデル(状態+定義済み質問→型付き回答+確率・… |
| `GEN-JEV-003` | `JEV` | [[GEN-JEV-003_Jev Engineering実践ガイド 分割と失敗モード\|Jev Engineering実践ガイド 分割と失敗モード]] | Khairallah(@eng_khairallah1)によるJevビルドガイド。@0xMovez版(02_)の補完で失敗モードとスコ… |
| `GEN-ENG-003` | `ENG` | [[GEN-ENG-003_段取り八分とリスク・備えの3段階\|段取り八分とリスク・備えの3段階]] | pokamaru3(@pokamaru3)による生産技術のリスクマネジメント作法。段取り八分を土台に不確実性を事前に分かる/推定できる… |
| `GEN-ENG-004` | `ENG` | [[GEN-ENG-004_要件定義 基本設計 詳細設計の流れ\|要件定義 基本設計 詳細設計の流れ]] | nyanchu(Zenn・ラクスAC2023)によるソフトウェア開発プロセスの体系復習。要件定義(What・ビジネス)／基本設計(Ho… |
| `GEN-ENG-005` | `ENG` | [[GEN-ENG-005_リモートワーカーとしての振る舞い\|リモートワーカーとしての振る舞い]] | sat(satoru-takeuchi・はてなブログ)による10年フルリモートの実務知見。リモートは難易度がオフィスより高い(コミュニ… |
| `GEN-ENG-006` | `ENG` | [[GEN-ENG-006_Randomnessを測る 定量思考が確率を形にする\|Randomnessを測る 定量思考が確率を形にする]] | @0xTrackmindによる定量思考の6側面。ランダムさは理解の敵でなく最後に学ぶ測定対象。中心極限定理(カオスは平均化で秩序)・信… |
| `GEN-PRJ-003` | `PRJ` | [[GEN-PRJ-003_ccc関連事例調査 ボルト内の同じアプローチ\|ccc関連事例調査 ボルト内の同じアプローチ]] | ccc関連事例調査 — ボルト内の同型マルチエージェント事例横断分析 |

## 未要約出典キュー（`raw-pending`・5件）

| 出典図番 | タイトル | 備考 |
|---|---|---|
| `GEN-RAW-100` | [[GEN-RAW-100_ループエンジニアリング実践 Cloud Loggingエラー検知→修正（出典）\|ループエンジニアリング実践 Cloud Loggingエラー検知→修正（出典）]] | 未要約: Claude Codeループエンジニアリング実践（Cloud Logging検知→修正） |
| `GEN-RAW-106` | [[GEN-RAW-106_Claude Loop Engineering 寝ている間に働くエージェント（出典）\|Claude Loop Engineering 寝ている間に働くエージェント（出典）]] | 未要約: Claude Loop Engineering 寝ている間に働くエージェント |
| `GEN-RAW-107` | [[GEN-RAW-107_Graph Engineering con Opus 5 14ステップ（スペイン語版）（出典）\|Graph Engineering con Opus 5 14ステップ（スペイン語版）（出典）]] | 未要約: Graph Engineering con Opus 5 14ステップ（スペイン語版） |
| `GEN-RAW-096` | [[GEN-RAW-096_Graph Engineering 11-Step Roadmap Obsidian→Fable5（出典）\|Graph Engineering 11-Step Roadmap Obsidian→Fable5（出典）]] | 未要約: Graph Engineering 11ステップロードマップ（Obsidian→Fable 5） |
| `GEN-RAW-134` | [[GEN-RAW-134_Loops and Graphs 最終承認のみへ自動化する完全コース（出典）\|Loops and Graphs 最終承認のみへ自動化する完全コース（出典）]] | 新規クリップ クイック登録（未要約・暫定:AGT） |

---
← [[00_図番管理台帳]] へ戻る
