---
doc_id: GEN-OPS-004
title: YC QM マルチプレイヤーエージェントハーネス
aliases:
- GEN-OPS-004
- 04_YC QM マルチプレイヤーエージェントハーネス
domain: OPS
secondary_domains:
- AGT
doc_type: summary
status: active
rev: '1.0'
moc: '[[00_MOC_運用・ガバナンス・インフラ]]'
source_id: '[[GEN-RAW-054_YC QM マルチプレイヤーエージェントハーネス（出典）|GEN-RAW-054]]'
related_ids:
- '[[GEN-OPS-001_エージェントファクトリの作り方 ビルダーズガイド|GEN-OPS-001]]'
- '[[GEN-CCD-010_Learn Claude Code ハーネスエンジニアリング学習|GEN-CCD-010]]'
- '[[GEN-AGT-020_自己レビューエージェントのGraph設計 Anthropicメソッド|GEN-AGT-020]]'
- '[[GEN-OPS-014_スマホからPCのcodexとccをリモート操作|GEN-OPS-014]]'
- '[[GEN-OPS-012_Vibe Kanban コーディングエージェント用Kanbanワークスペース|GEN-OPS-012]]'
source: https://x.com/ycombinator/status/2083243960684908768
author: Y Combinator (@ycombinator)
repo: https://github.com/yc-software/qm
published: 2026-08-01
created: 2026-08-01
tags:
- summary
- ai
- agent-operations
- harness
- multi-agent
- oss
- mit
- ycombinator
---

# YC QM —— マルチプレイヤーエージェントハーネス

> [!info] 図番ナビ
> **図番**: `GEN-OPS-004` ｜ **台帳**: [[00_図番管理台帳]] ｜ **MOC**: [[00_MOC_運用・ガバナンス・インフラ]] ｜ **出典**: [[GEN-RAW-054_YC QM マルチプレイヤーエージェントハーネス（出典）|GEN-RAW-054]]
> **関連**: [[GEN-OPS-001_エージェントファクトリの作り方 ビルダーズガイド|GEN-OPS-001]], [[GEN-CCD-010_Learn Claude Code ハーネスエンジニアリング学習|GEN-CCD-010]], [[GEN-AGT-020_自己レビューエージェントのGraph設計 Anthropicメソッド|GEN-AGT-020]], [[GEN-OPS-014_スマホからPCのcodexとccをリモート操作|GEN-OPS-014]]

> **「会社全体（会計・法律・イベント・エンジニアリング）で使うマルチエージェントハーネス」** — Y Combinator が社内で使っていたエージェント基盤を MIT で公開。クラウドファースト・Slack/UI ネイティブ・企業ブレイン。

出典: [[GEN-RAW-054_YC QM マルチプレイヤーエージェントハーネス（出典）|YC QM マルチプレイヤーエージェントハーネス（出典）]]（Y Combinator @ycombinator, 2026-08-01。本文はユーザー提供クリップから再構成）

---

## 一行で

**Y Combinator が社内で使用していたマルチエージェントのハーネス「QM」を MIT で OSS 化**（yc-software/qm）。Hermes・OpenClaw のようにカスタマイズ可能だが**会社全体で役立つ**（会計・法律・イベント・エンジニアリング）ことを意図。クラウドファースト・Slack とウェブ UI ネイティブ・企業ブレイン用コネクタ・マルチプレイヤープロジェクト。

## 核心: 会社全体で動くマルチプレイヤーハーネス

エージェントハーネスは多数あるが、QM の特徴は「**会社全体で役立つ**」ことを明示している点。単一用途（コーディング等）でなく、会計・法律・イベント・エンジニアリング横断で、複数人が同じプロジェクトを操作する（マルチプレイヤー）。

## 機能

| 機能 | 内容 |
|---|---|
| **トリガー** | cron・ウェブフック |
| **メモリ・共有ファイル** | エージェント間の状態共有 |
| **企業ブレイン用コネクタ** | 社内知識への接続 |
| **エージェントブラウザサポート** | ブラウザ操作 |
| **共有可能なウェブアプリアーティファクト** | デプロイ済み成果物を共有 |
| **マルチプレイヤープロジェクト** | 複数人でのプロジェクト操作 |

## アーキテクチャの指摘（コメント欄）

- **@XiJin12**: アーキテクチャ図を見ると **「decouple the brain and hands（脳と手を分離）」戦略**を採用。判断（脳）と実行（手）を分離するマルチエージェントの定石
- **@gpolzer**: メトリクスのオントロジー（正しいソースから正しい答えを引く仕組み）が必要 —— さもなくば GMV をランダムな Excel から引く事故が起きる
- **@binsquares**: 「webアプリをデプロイして」と頼むと**自律的に構築・デプロイし共有リンク付き**で返すことを実演

## 類似品

- **Hermes**・**OpenClaw**（QM が「カスタマイズしやすいものを意図」と明示的に参照）
- **OpenClaw for teams**（@chetan_guevara が同週にリリース —— 会社のブレイン・完全 OSS・MIT）
- **Funky**（@XiJin12 開発中 —— durable runtime for agent swarms）

## ライセンス・状況

- GitHub: yc-software/qm — "Multiplayer agent harness for work"
- **MIT ライセンス**（OSS）
- **クラウドファースト**・Slack とウェブ UI ネイティブ

---

## 本ボルト内の位置付け

**エージェント運用・ガバナンスの企業スケール基盤**。03_エージェント運用・ガバナンス カテゴリ。本ボルトのハーネス系ノート群の「企業運用版」:

- [[GEN-OPS-001_エージェントファクトリの作り方 ビルダーズガイド|エージェントファクトリの作り方 ビルダーズガイド]]（工場思想・5ステーション）が「エージェントを工場として設計」するなら、QM は**工場を会社全体（非エンジニア含む）で運用するプラットフォーム**。会計・法律・イベントなどエンジニアリング外での活用を明示
- **「decouple the brain and hands（脳と手を分離）」** は [[GEN-CCD-010_Learn Claude Code ハーネスエンジニアリング学習|Learn Claude Code ハーネスエンジニアリング学習]]（ハーネスの5領域・許可システム）や [[GEN-AGT-020_自己レビューエージェントのGraph設計 Anthropicメソッド|自己レビューエージェントのGraph設計 Anthropicメソッド]]（judge と worker 分離・見えない2人のレビューア）の「判断と実行の分離」と同思想
- **クラウドファースト・Slack UI ネイティブ** は、[[GEN-OPS-014_スマホからPCのcodexとccをリモート操作|スマホからPCのcodexとccをリモート操作]]（スマホから操作・アクセス層）や [[GEN-OPS-012_Vibe Kanban コーディングエージェント用Kanbanワークスペース|Vibe Kanban コーディングエージェント用Kanbanワークスペース]]（人間側 UI）の企業版。非エンジニアが Slack からエージェントを触る
- **企業ブレイン・メモリ・共有ファイル** は、本ボルトの CLAUDE.md・index.md/log.md（組織の記憶）や [[GEN-PKM-004_カーパシーのObsidian活用術 30分で第二の脳|カーパシーのObsidian活用術 30分で第二の脳]]（プロジェクト記憶）の企業版。会社の知識をエージェントが引ける構造
- **メトリクスのオントロジー（@gpolzer の指摘）** は、エージェントが憶測で答えるのを防ぐ企業ガバナンス。[[GEN-AGT-020_自己レビューエージェントのGraph設計 Anthropicメソッド|自己レビューエージェントのGraph設計 Anthropicメソッド]]（judge・ルールブック・ルール引用強制）のデータ版 ——「正しいソースから引く」強制
- **マルチプレイヤー** は [[GEN-AGT-019_Graph of Loops Claude Code完全システム10リポジトリ|Graph of Loops Claude Code完全システム10リポジトリ]]（agent-worktree）・[[09_ephemeral-sandbox 並列エージェント用OSSサンドボックス基盤]**（並列ワークスペース）が「エージェント同士の協調」なら、QM は「**人間同士＋エージェントの協調**」を企業スケールで

## 関連

- エージェント工場（企業運用の対） → [[GEN-OPS-001_エージェントファクトリの作り方 ビルダーズガイド|エージェントファクトリの作り方 ビルダーズガイド]]
- 脳と手の分離・ハーネス → [[GEN-CCD-010_Learn Claude Code ハーネスエンジニアリング学習|Learn Claude Code ハーネスエンジニアリング学習]]・[[GEN-AGT-020_自己レビューエージェントのGraph設計 Anthropicメソッド|自己レビューエージェントのGraph設計 Anthropicメソッド]]
- 人間側 UI・アクセス層 → [[GEN-OPS-012_Vibe Kanban コーディングエージェント用Kanbanワークスペース|Vibe Kanban コーディングエージェント用Kanbanワークスペース]]・[[GEN-OPS-014_スマホからPCのcodexとccをリモート操作|スマホからPCのcodexとccをリモート操作]]
- 組織の記憶・企業ブレイン → [[GEN-PKM-004_カーパシーのObsidian活用術 30分で第二の脳|カーパシーのObsidian活用術 30分で第二の脳]]・[[CLAUDE]]
- 並列・マルチエージェント協調 → [[GEN-OPS-015_ephemeral-sandbox 並列エージェント用OSSサンドボックス基盤|ephemeral-sandbox 並列エージェント用OSSサンドボックス基盤]]・[[GEN-AGT-019_Graph of Loops Claude Code完全システム10リポジトリ|Graph of Loops Claude Code完全システム10リポジトリ]]
