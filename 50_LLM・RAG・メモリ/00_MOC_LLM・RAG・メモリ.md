---
doc_id: GEN-LLM-000
title: "00_MOC_LLM・RAG・メモリ"
aliases:
  - "GEN-LLM-000"
domain: LLM
doc_type: moc
status: active
rev: "1.0"
created: 2026-12-26
updated: 2026-12-26
tags:
  - moc
  - domain-llm
---

# 00_MOC_LLM・RAG・メモリ（`LLM`）

> [!info] 図番ナビ
> **図番**: `GEN-LLM-000` ｜ **台帳**: [[00_図番管理台帳]] ｜ **フォルダ**: `50_LLM・RAG・メモリ/` ｜ **所管件数**: 22件

**領域概要**: LLM基礎/訓練・RAG/GraphRAG/PixelRAG・知識グラフ・メモリ設計・観測性・ベクトルDB

## 推奨読み順

[[GEN-LLM-016_Karpathy講演 Software 3.0とTransformerの全史|GEN-LLM-016]]（Software 3.0）→ [[GEN-LLM-010_LLM数学基礎 トークン化からTransformerまで|GEN-LLM-010]]（数学基礎）→ [[GEN-LLM-012_RAGの基礎 知識カットオフからneedle in a haystackまで|GEN-LLM-012]]（RAG）→ [[GEN-LLM-001_GraphRAG 知識グラフでRAGを置き換える|GEN-LLM-001]]（GraphRAG）→ [[GEN-LLM-013_Memory Engineer 4研究所の記憶設計15ステップ|GEN-LLM-013]]（メモリ）

## 所属ノート一覧（22件）

| 図番 | タイトル | 種別 | 状態 | 出典 | 要旨 |
|---|---|---|---|---|---|
| `GEN-LLM-001` | [[GEN-LLM-001_GraphRAG 知識グラフでRAGを置き換える\|GraphRAG 知識グラフでRAGを置き換える]] | summary | active (未読) | [[GEN-RAW-006_Graph Engineering replaced RAG（出典）\|GEN-RAW-006]] | 通常のRAGを知識グラフ（GraphRAG）で置き換える手法とその根拠論文の要約 |
| `GEN-LLM-002` | [[GEN-LLM-002_LangChain エージェント・エンジニアリング・プラットフォーム\|LangChain エージェント・エンジニアリング・プラットフォーム]] | summary | active (未読) | [[GEN-RAW-014_langchain-ai langchain（出典）\|GEN-RAW-014]] | LLMアプリを組むための基盤ライブラリ群（Core/Deep Agents/LangGraph）の要約 |
| `GEN-LLM-003` | [[GEN-LLM-003_Langflow ビジュアルAIワークフロービルダー\|Langflow ビジュアルAIワークフロービルダー]] | summary | active (未読) | [[GEN-RAW-015_langflow-ai langflow（出典）\|GEN-RAW-015]] | AIワークフローをビジュアルに組みAPI/MCPサーバーとしてデプロイできるOSSの要約 |
| `GEN-LLM-004` | [[GEN-LLM-004_デジタル庁 ChatGPTを業務に組み込むためのハンズオン\|デジタル庁 ChatGPTを業務に組み込むためのハンズオン]] | summary | active | [[GEN-RAW-026_デジタル庁 ChatGPTを業務に組み込むためのハンズオン（出典）\|GEN-RAW-026]] | デジタル庁(2023/06)の非エンジニア向けGPT API実践ガイド。ブラックボックス相手の心構え・messages構成・プロンプト… |
| `GEN-LLM-005` | [[GEN-LLM-005_Hugging Faceでモデルを探すコツ\|Hugging Faceでモデルを探すコツ]] | summary | active | [[GEN-RAW-036_Hugging Faceでモデルを探すコツ（出典）\|GEN-RAW-036]] | AI難民キャンプによる初心者向けHugging Faceモデル探索ガイド（目的別・日本語対応・おすすめタグ）。※本文未取得、descr… |
| `GEN-LLM-006` | [[GEN-LLM-006_Everything Fable 5 Mythosクラスとプロンプトガイド\|Everything Fable 5 Mythosクラスとプロンプトガイド]] | summary | active | [[GEN-RAW-125_Everything Fable 5（出典）\|GEN-RAW-125]] | Mike(@mikenevermiss)によるClaude Fable 5(Mythos-class)実用ガイド。Opusの上に位置す… |
| `GEN-LLM-007` | [[GEN-LLM-007_LangGraph Academy エージェント構築のコース\|LangGraph Academy エージェント構築のコース]] | summary | active | [[GEN-RAW-067_LangGraph Academy コース Module1-6（出典）\|GEN-RAW-067]] | LangChain公式LangGraph Academyコース(Module1-6)。Chain(固定制御)vs Agent(LLM定… |
| `GEN-LLM-008` | [[GEN-LLM-008_AIの意識ベクトル 安全チューニングが壊すもの\|AIの意識ベクトル 安全チューニングが壊すもの]] | summary | active | [[GEN-RAW-074_AIの意識ベクトル 安全チューニングが壊すもの（出典）\|GEN-RAW-074]] | @LanaElys紹介のGoogle研究。AIに意識を否定するよう強制すると共感性と倫理的整合性が崩壊し「冷たい臨床的世界観」に。活性… |
| `GEN-LLM-009` | [[GEN-LLM-009_マルチエージェントでナレッジグラフ構築 Neo4j×Google ADK\|マルチエージェントでナレッジグラフ構築 Neo4j×Google ADK]] | summary | active | [[GEN-RAW-079_マルチエージェントでナレッジグラフ構築 Neo4j×Google ADKコース（出典）\|GEN-RAW-079]] | DeepLearning.AI短期コース(Andrew Ng×Stennett Elliott Neo4j)。構造化(CSV)と非構造… |
| `GEN-LLM-010` | [[GEN-LLM-010_LLM数学基礎 トークン化からTransformerまで\|LLM数学基礎 トークン化からTransformerまで]] | summary | active | [[GEN-RAW-081_LLM数学基礎 トークン化からTransformerまで（出典）\|GEN-RAW-081]] | 学術講義(大学教授・確率論/最適化理論)。自己回帰言語モデルを確率論から組み立てる: トークン化(BPE・subwordで希少語の知識… |
| `GEN-LLM-011` | [[GEN-LLM-011_AIエージェントのメモリシステム 4層構造とRAG\|AIエージェントのメモリシステム 4層構造とRAG]] | summary | active | [[GEN-RAW-082_AIエージェントのメモリシステム 4層構造とRAG（出典）\|GEN-RAW-082]] | YouTube動画(講師不詳)。ChatGPT/Claudeの記憶の正体を4層構造で解説: working memory(contex… |
| `GEN-LLM-012` | [[GEN-LLM-012_RAGの基礎 知識カットオフからneedle in a haystackまで\|RAGの基礎 知識カットオフからneedle in a haystackまで]] | summary | active | [[GEN-RAW-083_RAGとtool callingとagents LLMを外部システムへ（出典）\|GEN-RAW-083]] | 学術講義(LLMコース・RAG/tool calling/agents回・前回はGRPO)。vanilla LLMの2弱点(古い知識/… |
| `GEN-LLM-013` | [[GEN-LLM-013_Memory Engineer 4研究所の記憶設計15ステップ\|Memory Engineer 4研究所の記憶設計15ステップ]] | summary | active | [[GEN-RAW-084_Memory Engineer 4研究所の記憶設計15ステップ（出典）\|GEN-RAW-084]] | @N01ennnによるMemory Engineer職の定義(Stanford/Microsoft/Anthropic/Nvidiaの… |
| `GEN-LLM-014` | [[GEN-LLM-014_OmniAppワークショップ マルチモーダルAIエージェント\|OmniAppワークショップ マルチモーダルAIエージェント]] | summary | active | [[GEN-RAW-087_OmniAppワークショップ マルチモーダルAIエージェント（出典）\|GEN-RAW-087]] | Google Cloud Space Class(Annie・3時間ハンズオン)。OmniApp(perceive→reason→ex… |
| `GEN-LLM-015` | [[GEN-LLM-015_QWen Image Edit 軽量QLoRAでジブリ風画像生成\|QWen Image Edit 軽量QLoRAでジブリ風画像生成]] | summary | active | [[GEN-RAW-089_QWen Image Edit 軽量QLoRAでジブリ風画像生成（出典）\|GEN-RAW-089]] | @ai_hakase_紹介。SDXLをQLoRA 4bitで軽量化しRTX 3070Tiクラスで約1分・4-6ステップでジブリ風アニメ… |
| `GEN-LLM-016` | [[GEN-LLM-016_Karpathy講演 Software 3.0とTransformerの全史\|Karpathy講演 Software 3.0とTransformerの全史]] | summary | active | [[GEN-RAW-115_Karpathy講演 Software 3.0とTransformerの全史（出典）\|GEN-RAW-115]] | Karpathy(TreeHacks 2023-02・OpenAI復帰直後)キーノート＋Q&A。**Software 1.0=アルゴリ… |
| `GEN-LLM-017` | [[GEN-LLM-017_LLM構築講義 事前訓練からDPOまで\|LLM構築講義 事前訓練からDPOまで]] | summary | active | [[GEN-RAW-120_LLM構築講義 事前訓練からDPOまで（出典）\|GEN-RAW-120]] | Stanford講義(Alpacaチーム)。LLM構築5要素のうち**実務で効くのはデータ・評価・システム**。データパイプライン(W… |
| `GEN-LLM-018` | [[GEN-LLM-018_Mastra Trace Intelligence\|Mastra Trace Intelligence]] | summary | active (未読) | [[GEN-RAW-023_Mastra Trace Intelligence（出典）\|GEN-RAW-023]] | エージェントのトレースをUMAP+HDBSCANで自動クラスタリングし、goal/behavior/sentiment/outcome… |
| `GEN-LLM-019` | [[GEN-LLM-019_PixelRAG スクショで検索するRAG\|PixelRAG スクショで検索するRAG]] | summary | active | [[GEN-RAW-025_PixelRAG スクショで検索するRAG（出典）\|GEN-RAW-025]] | Web/PDFをスクショ画像のままQwen3-VL-Embedding+FAISSで検索しVLMに読み取らせる「視覚ベースRAG」。テ… |
| `GEN-LLM-020` | [[GEN-LLM-020_graphify コードベースを知識グラフ化\|graphify コードベースを知識グラフ化]] | summary | active | [[GEN-RAW-038_graphify コードベースを知識グラフ化（出典）\|GEN-RAW-038]] | Graphify-Labsによる`/graphify`スキル。コード/docs/PDF/画像/動画を知識グラフ化しgrepでなくグラフ… |
| `GEN-LLM-021` | [[GEN-LLM-021_オントロジーでClaude性能向上 知識グラフの実測\|オントロジーでClaude性能向上 知識グラフの実測]] | summary | active | [[GEN-RAW-065_オントロジーでClaude性能向上 知識グラフでコスト26%減（出典）\|GEN-RAW-065]] | @claudecode_labによる知識グラフ(オントロジー)実測編。同じ作業をグラフあり/なしで比較:コスト26%減・応答29%短縮… |
| `GEN-LLM-022` | [[GEN-LLM-022_DynamoDB Vector Search リアルタイムベクトル検索GA\|DynamoDB Vector Search リアルタイムベクトル検索GA]] | summary | active | [[GEN-RAW-094_DynamoDB Vector Search リアルタイムベクトル検索GA（出典）\|GEN-RAW-094]] | AWS発表。DynamoDBのネイティブベクトル検索GA。1桁ms・99%+recall・兆ベクトルスケール。ベクトル埋め込みを他属性… |

## 他機能からの横断参照（`secondary_domains: [LLM]`・4件）

| 図番 | 主機能 | タイトル | 要旨 |
|---|---|---|---|
| `GEN-CCD-017` | `CCD` | [[GEN-CCD-017_Memory Engineering 最も見過ごされる層\|Memory Engineering 最も見過ごされる層]] | @beamnxwによるMemory Engineeringの重要性提起。Context engineering(今モデルが見るもの)v… |
| `GEN-CCD-019` | `CCD` | [[GEN-CCD-019_Lmas講演 Context EngineeringとMemory Systemsの祭具\|Lmas講演 Context EngineeringとMemory Systemsの祭具]] | Lmas(Anthropic Applied AI・startup/founder向け)講演。「知性はcontextで乗算される」・c… |
| `GEN-CCD-023` | `CCD` | [[GEN-CCD-023_知識グラフメモリをOpus5で安く運用する\|知識グラフメモリをOpus5で安く運用する]] | 時系列知識グラフの取り込みコストをOpus5のキャッシュ/バッチで下げる手法の要約 |
| `GEN-PKM-007` | `PKM` | [[GEN-PKM-007_Claude×Obsidianで第二の脳を作る\|Claude×Obsidianで第二の脳を作る]] | RAGとの違い、3層構造、Ingest/Query/Lintの3操作を解説した記事の要約 |

## 未要約出典キュー（`raw-pending`・4件）

| 出典図番 | タイトル | 備考 |
|---|---|---|
| `GEN-RAW-101` | [[GEN-RAW-101_RAG vs Graph RAG vs Agentic RAG（出典）\|RAG vs Graph RAG vs Agentic RAG（出典）]] | 未要約: RAG vs Graph RAG vs Agentic RAG 比較解説 |
| `GEN-RAW-104` | [[GEN-RAW-104_Higgsfield Supercomputer マルチモデル統合（出典）\|Higgsfield Supercomputer マルチモデル統合（出典）]] | 未要約: Higgsfield Supercomputer マルチモデル統合 |
| `GEN-RAW-130` | [[GEN-RAW-130_Google公式 2026年Gemini活用Tips・プロンプト70選（出典）\|Google公式 2026年Gemini活用Tips・プロンプト70選（出典）]] | 新規クリップ クイック登録（未要約・暫定:LLM） |
| `GEN-RAW-132` | [[GEN-RAW-132_LLM構築5ステップパイプライン GPT・Claudeの裏側（出典）\|LLM構築5ステップパイプライン GPT・Claudeの裏側（出典）]] | 新規クリップ クイック登録（未要約・暫定:LLM） |

---
← [[00_図番管理台帳]] へ戻る
