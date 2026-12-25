---
doc_id: GEN-OPS-011
title: Grokbot PMをエージェント同僚化するワークフロー
aliases:
- GEN-OPS-011
- 11_Grokbot PMをエージェント同僚化するワークフロー
domain: OPS
doc_type: summary
status: active
rev: '1.0'
moc: '[[00_MOC_運用・ガバナンス・インフラ]]'
source_id: '[[GEN-RAW-121_Grokbot PMをエージェント同僚化するワークフロー（出典）|GEN-RAW-121]]'
related_ids:
- '[[GEN-PRJ-003_ccc関連事例調査 ボルト内の同じアプローチ|GEN-PRJ-003]]'
- '[[GEN-CCD-024_1チャットをエージェントチームへ Opus5 12ステップ|GEN-CCD-024]]'
- '[[GEN-CCD-014_Boris Cherny 講演 Claude Codeハーネスとproduct overhang|GEN-CCD-014]]'
- '[[GEN-CCD-017_Memory Engineering 最も見過ごされる層|GEN-CCD-017]]'
- '[[GEN-AGT-007_Harness Engineering 壊れないAIエージェントの作り方|GEN-AGT-007]]'
source: Grokbot 製品チーム トーク
speaker: Kevin DeParrco ほか
created: 2026-10-04
tags:
- summary
- ai
- grokbot
- multi-agent
- pm-workflow
- agent-colleagues
- product
---

# Grokbot — PM をエージェント同僚化するワークフロー

> [!info] 図番ナビ
> **図番**: `GEN-OPS-011` ｜ **台帳**: [[00_図番管理台帳]] ｜ **MOC**: [[00_MOC_運用・ガバナンス・インフラ]] ｜ **出典**: [[GEN-RAW-121_Grokbot PMをエージェント同僚化するワークフロー（出典）|GEN-RAW-121]]
> **関連**: [[GEN-PRJ-003_ccc関連事例調査 ボルト内の同じアプローチ|GEN-PRJ-003]], [[GEN-CCD-024_1チャットをエージェントチームへ Opus5 12ステップ|GEN-CCD-024]], [[GEN-CCD-014_Boris Cherny 講演 Claude Codeハーネスとproduct overhang|GEN-CCD-014]], [[GEN-CCD-017_Memory Engineering 最も見過ごされる層|GEN-CCD-017]]

> **エージェントを「同僚」として扱う: 複数ツール横断・on the job で学ぶ長期文脈・自分のコンピュータ・ラピッドメッセージング。EM はコーディングせず5エンジニアを管理し検証ループを走らせる。「結果≠テキスト。仕事を終わらせる」。記憶のスコープダウンで性能向上。ノーオペレーション指示でノイズ削減。teach a task（録画で教える）。agents all the way down。**

出典: [[GEN-RAW-121_Grokbot PMをエージェント同僚化するワークフロー（出典）|Grokbot PMをエージェント同僚化するワークフロー（出典）]]（Grokbot 製品チーム。本文はユーザー提供トランスクリプト tc/output/20260929_080351 から主題別に再構成。※製品デモ色が強いが設計思想は汎用）

---

## 一行で

Grokbot 製品チームによる、PM の日常（データ分析→PRD→デザイン→実装→検証）を名前付きエージェント同僚チームで回すワークフローの実演と設計思想。

## 「同僚」の4要素（核心）
1. **複数ツールを横断**（チケット/CRM/ドキュメント/デザイン）
2. **長期文脈・on the job 学習**（教える→フィードバック→上達）
3. **自律完遂・自分のコンピュータ**
4. **メッセージング**（待たせないマルチスレッド）

## チームとワークフロー
**Emily**（EM・**コーディングせず5人のエンジニアを管理し検証ループ実行**）／**Ashley**（DS・クエリ生成実行・チャート。**人間のデータ誤読を訂正**）／**PMP**（PRD）／**Pixel**（デザイナー・**デザインシステム参照で一発目からほぼ正しい**）／**Ray**（採用）。
データの気づき→Ashley が PMP へ連携（**ボット同士のメッセージ**）→PRD→Pixel モック→人間が選択→Emily が分解し各エンジニアへ（**各々がクラウドエージェントを起動・リポジトリコピーで PR**）→検証ループ。**人間の関与量を選べる**。

## 運用知見
- **複数エージェントの理由**: 役割で参照先が分かる／**記憶スコープダウンで学習ループが機能**／並列化（6ボット発射→統合）
- **ノイズ削減**: 「重要でなければ報告しない（no-op）」・受信箱グルーミング
- **teach a task**: 仮想マシンでワークフローを**録画して教授**（営業の Salesforce フロー等）・使用毎に自己改良
- **「エージェントは自分たちより上手にプロンプトを書く」** — 目的の文脈を渡せば必要文脈を彼らが調整
- **検証環境+人間の検証道具**を与えるのが最大の差
- **day zero は不得手**: オンボーディングで文脈を蓄積
- 朝のダッシュボードを時間毎プッシュに置換（ローンチ追跡）

---

## 本ボルト内の位置付け

- **「同僚」の4要素と役割別チーム** は ccc（[[GEN-PRJ-003_ccc関連事例調査 ボルト内の同じアプローチ|ccc関連事例調査 ボルト内の同じアプローチ]]・采/計/作/査/析）の**個人PM版**。ccc=Redmine チケットで重厚な協調、Grokbot=メッセージングで軽量な協調。Emily=計（管理・委任・検証）、Ashley/Pixel=作、検証ループ=査に相当
- **「EM はコーディングせず管理に専念」「エンジニアがクラウドエージェントを起動」** は [[GEN-CCD-024_1チャットをエージェントチームへ Opus5 12ステップ|1チャットをエージェントチームへ Opus5 12ステップ]]（オーケストレーター→lead→ワーカー）・[[GEN-CCD-014_Boris Cherny 講演 Claude Codeハーネスとproduct overhang|Boris Cherny 講演 Claude Codeハーネスとproduct overhang]]（Claude Code 自身を保守するルーチン艦隊）と同型の階層
- **「記憶スコープダウンで性能向上」** は [[GEN-CCD-017_Memory Engineering 最も見過ごされる層|Memory Engineering 最も見過ごされる層]]（write policy=S/N比）の実例。**ボット毎に記憶を分ける=層分離**
- **「検証環境を与える・人間の検証道具も」** は [[GEN-AGT-007_Harness Engineering 壊れないAIエージェントの作り方|Harness Engineering 壊れないAIエージェントの作り方]]（センサーが品質を証拠に）・[[GEN-AGT-021_マージゲート4シグナル 信頼スコアの罠とレーン分離|マージゲート4シグナル 信頼スコアの罠とレーン分離]]（決定論的チェック）と同根
- **「人間のデータ誤読を Ashley が訂正」** は [[GEN-AGT-013_Graph Engineering with Claude 14-Step roadmap|Graph Engineering with Claude 14-Step roadmap]]（verifier）の実演
- **teach a task（録画）** は [[GEN-OPS-014_スマホからPCのcodexとccをリモート操作|スマホからPCのcodexとccをリモート操作]]（実操作による教授）・skills 系（[[GEN-CCD-016_SKILL.md入門 新人研修マニュアル|SKILL.md入門 新人研修マニュアル]]）のマルチモーダル版
- **no-op 指示・受信箱グルーミング** は [[GEN-CCD-019_Lmas講演 Context EngineeringとMemory Systemsの祭具|Lmas講演 Context EngineeringとMemory Systemsの祭具]]（dreaming の no-op 判断）と同系のノイズ制御
- **DHH「software is product management」** は [[GEN-LLM-016_Karpathy講演 Software 3.0とTransformerの全史|Karpathy講演 Software 3.0とTransformerの全史]]（英語=プログラミング言語）の PM 側からの言い換え

---

## 関連

- ccc の個人版（役割別協調） → [[GEN-PRJ-003_ccc関連事例調査 ボルト内の同じアプローチ|ccc関連事例調査 ボルト内の同じアプローチ]]
- オーケストレーター→ワーカー階層 → [[GEN-CCD-024_1チャットをエージェントチームへ Opus5 12ステップ|1チャットをエージェントチームへ Opus5 12ステップ]]
- 自律保守ルーチン艦隊 → [[GEN-CCD-014_Boris Cherny 講演 Claude Codeハーネスとproduct overhang|Boris Cherny 講演 Claude Codeハーネスとproduct overhang]]
- 記憶のスコープ分離 → [[GEN-CCD-017_Memory Engineering 最も見過ごされる層|Memory Engineering 最も見過ごされる層]]
- センサーと検証 → [[GEN-AGT-007_Harness Engineering 壊れないAIエージェントの作り方|Harness Engineering 壊れないAIエージェントの作り方]]
- ノイズ制御（no-op） → [[GEN-CCD-019_Lmas講演 Context EngineeringとMemory Systemsの祭具|Lmas講演 Context EngineeringとMemory Systemsの祭具]]
