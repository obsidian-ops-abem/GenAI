---
doc_id: GEN-CCD-010
title: Learn Claude Code ハーネスエンジニアリング学習
aliases:
- GEN-CCD-010
- 03_Learn Claude Code ハーネスエンジニアリング学習
domain: CCD
secondary_domains:
- DEV
doc_type: summary
status: active
rev: '1.0'
moc: '[[00_MOC_ClaudeCode・開発実践]]'
source_id: '[[GEN-RAW-050_Learn Claude Code ハーネスエンジニアリング学習（出典）|GEN-RAW-050]]'
related_ids:
- '[[GEN-AGT-001_LOOP vs GRAPH vs HARNESS ENGINEERING|GEN-AGT-001]]'
- '[[GEN-AGT-004_Agent Harness vs Loop vs Graph Engineering|GEN-AGT-004]]'
- '[[GEN-AGT-014_Graph Architectへの20ステップ5フェーズ|GEN-AGT-014]]'
- '[[GEN-AGT-020_自己レビューエージェントのGraph設計 Anthropicメソッド|GEN-AGT-020]]'
- '[[GEN-OPS-002_24時間自走する自律型AIエージェントの設計図|GEN-OPS-002]]'
source: https://x.com/DanKornas/status/2083332127546851776
author: DanKornas (@DanKornas) / shareAI-lab
repo: https://github.com/shareAI-lab/learn-claude-code
published: 2026-08-01
created: 2026-08-01
tags:
- summary
- ai
- claude-code
- harness-engineering
- oss
- learning
- mit
---

# Learn Claude Code —— ハーネスエンジニアリング学習

> [!info] 図番ナビ
> **図番**: `GEN-CCD-010` ｜ **台帳**: [[00_図番管理台帳]] ｜ **MOC**: [[00_MOC_ClaudeCode・開発実践]] ｜ **出典**: [[GEN-RAW-050_Learn Claude Code ハーネスエンジニアリング学習（出典）|GEN-RAW-050]]
> **関連**: [[GEN-AGT-001_LOOP vs GRAPH vs HARNESS ENGINEERING|GEN-AGT-001]], [[GEN-AGT-004_Agent Harness vs Loop vs Graph Engineering|GEN-AGT-004]], [[GEN-AGT-014_Graph Architectへの20ステップ5フェーズ|GEN-AGT-014]], [[GEN-AGT-020_自己レビューエージェントのGraph設計 Anthropicメソッド|GEN-AGT-020]]

> **「コーディングエージェントがなぜ機能するのかを理解したいなら、プロンプトでなくハーネスを見る」** — エージェント環境がどう組み立てられるかを20レッスンで学ぶ、0-to-1 ハーネスエンジニアリング学習プロジェクト（MIT）。

出典: [[GEN-RAW-050_Learn Claude Code ハーネスエンジニアリング学習（出典）|Learn Claude Code ハーネスエンジニアリング学習（出典）]]（DanKornas @DanKornas / shareAI-lab, 2026-08-01。本文はユーザー提供クリップのポストから再構成。※紹介のみ、詳細はリポジトリ要確認）

---

## 一行で

コーディングエージェントの**ハーネス（エージェント環境）がどう組み立てられるか**を学ぶ、ビルダー向け 0-to-1 学習プロジェクト（shareAI-lab/learn-claude-code・MIT）。**20の段階的レッスン**で、基本ループから豊かな機能へ、一度に1つのハーネス機構を追加しながら構築。キャッチコピーは "Bash is all you need"。

## 核心: プロンプトでなくハーネスを見る

> コーディングエージェントがなぜ機能するのかを理解したいなら、**ハーネスを見る**のが役立つ —— プロンプトだけでなく。

エージェントの挙動は プロンプト（モデルへの指示）だけで決まるのでなく、**ループ・ツール・許可・コンテキスト・操作**のハーネス機構で決まる。本プロジェクトはそのハーネスを1から構築して理解させる。

## 5領域・20レッスン

| 領域 | 内容 |
|---|---|
| **エージェントループ** | ツール呼び出しを実行し結果をモデルに返す**実行可能なループ**から開始 |
| **ツール使用** | ループを保ちつつ**ハンドラーとディスパッチマップ**を追加 |
| **許可システム** | 境界・停止条件・承認要件 |
| **コンテキストとメモリ** | スキル読み込み・コンテキスト圧縮・メモリ機構 |
| **エージェント操作** | タスクシステム・バックグラウンドタスク・チーム・**ワークツリー分離**・MCP |

## ライセンス・状況

- GitHub: shareAI-lab/learn-claude-code
- **MIT ライセンス**（OSS）
- キャッチコピー: "Bash is all you need"

> [!note] ポストが紹介のみのため詳細は推定
> ポストは OSS 紹介のみで README 転記がない。正確なレッスン構成・コード例は [GitHub リポジトリ](https://github.com/shareAI-lab/learn-claude-code) で要確認。

---

## 本ボルト内の位置付け

**ハーネスエンジニアリングの学習教材**。本ボルトの Harness/Loop/Graph 3層ノート群の「Harness 層」を具体化:

- [[GEN-AGT-001_LOOP vs GRAPH vs HARNESS ENGINEERING|LOOP vs GRAPH vs HARNESS ENGINEERING]]・[[GEN-AGT-004_Agent Harness vs Loop vs Graph Engineering|Agent Harness vs Loop vs Graph Engineering]] が「Harness はエージェントが立つ床・必須の併用レイヤー」と概念論じるのに対し、本プロジェクトは**その Harness を20レッスンで1から構築**する実装教材
- **エージェントループ → ツール → 許可 → コンテキスト → 操作** の5領域は、[[GEN-AGT-014_Graph Architectへの20ステップ5フェーズ|Graph Architectへの20ステップ5フェーズ]]（@eng_khairallah1）の5フェーズ（Loop→グラフモデル→パターン→信頼性→判断）と対になる学習パス。前者が「概念を学ぶ」、本プロジェクトが「ハーネスを実装する」
- **許可システム（境界・停止条件・承認）** は [[GEN-AGT-020_自己レビューエージェントのGraph設計 Anthropicメソッド|自己レビューエージェントのGraph設計 Anthropicメソッド]]（judge・ルールブック）・[[GEN-OPS-002_24時間自走する自律型AIエージェントの設計図|24時間自走する自律型AIエージェントの設計図]]（Guardrail・安全な停止）のハーネス版
- **ワークツリー分離** は [[GEN-CCD-024_1チャットをエージェントチームへ Opus5 12ステップ|1チャットをエージェントチームへ Opus5 12ステップ]]・[[GEN-AGT-019_Graph of Loops Claude Code完全システム10リポジトリ|Graph of Loops Claude Code完全システム10リポジトリ]]・[[GEN-OPS-015_ephemeral-sandbox 並列エージェント用OSSサンドボックス基盤|ephemeral-sandbox 並列エージェント用OSSサンドボックス基盤]] と同概念の学習実装
- **コンテキストとメモリ**（スキル読み込み・圧縮）は [[GEN-CCD-013_Context Engineering Claude Codeの文脈設計|Context Engineering Claude Codeの文脈設計]]・[[GEN-CCD-008_Agent Skillsを作る完全プロンプト|Agent Skillsを作る完全プロンプト]] のハーネス統合

## 関連

- Harness の概念（3層） → [[GEN-AGT-001_LOOP vs GRAPH vs HARNESS ENGINEERING|LOOP vs GRAPH vs HARNESS ENGINEERING]]・[[GEN-AGT-004_Agent Harness vs Loop vs Graph Engineering|Agent Harness vs Loop vs Graph Engineering]]
- 学習ロードマップ（対になる軸） → [[GEN-AGT-014_Graph Architectへの20ステップ5フェーズ|Graph Architectへの20ステップ5フェーズ]]
- 許可・judge・Guardrail → [[GEN-AGT-020_自己レビューエージェントのGraph設計 Anthropicメソッド|自己レビューエージェントのGraph設計 Anthropicメソッド]]・[[GEN-OPS-002_24時間自走する自律型AIエージェントの設計図|24時間自走する自律型AIエージェントの設計図]]
- ワークツリー分離 → [[GEN-CCD-024_1チャットをエージェントチームへ Opus5 12ステップ|1チャットをエージェントチームへ Opus5 12ステップ]]・[[GEN-OPS-015_ephemeral-sandbox 並列エージェント用OSSサンドボックス基盤|ephemeral-sandbox 並列エージェント用OSSサンドボックス基盤]]
- コンテキスト・スキル → [[GEN-CCD-013_Context Engineering Claude Codeの文脈設計|Context Engineering Claude Codeの文脈設計]]・[[GEN-CCD-008_Agent Skillsを作る完全プロンプト|Agent Skillsを作る完全プロンプト]]
