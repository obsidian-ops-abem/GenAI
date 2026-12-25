---
doc_id: GEN-OPS-012
title: Vibe Kanban コーディングエージェント用Kanbanワークスペース
aliases:
- GEN-OPS-012
- 01_Vibe Kanban コーディングエージェント用Kanbanワークスペース
domain: OPS
doc_type: summary
status: active
rev: '1.0'
moc: '[[00_MOC_運用・ガバナンス・インフラ]]'
source_id: '[[GEN-RAW-034_Vibe Kanban コーディングエージェント用Kanbanワークスペース（出典）|GEN-RAW-034]]'
related_ids:
- '[[GEN-CCD-024_1チャットをエージェントチームへ Opus5 12ステップ|GEN-CCD-024]]'
- '[[GEN-AGT-019_Graph of Loops Claude Code完全システム10リポジトリ|GEN-AGT-019]]'
- '[[GEN-OPS-002_24時間自走する自律型AIエージェントの設計図|GEN-OPS-002]]'
- '[[GEN-OPS-015_ephemeral-sandbox 並列エージェント用OSSサンドボックス基盤|GEN-OPS-015]]'
- '[[GEN-OPS-014_スマホからPCのcodexとccをリモート操作|GEN-OPS-014]]'
source: https://x.com/DanKornas/status/2083026345060167825
author: Dan Kornas (@DanKornas)
published: 2026-07-31
created: 2026-08-01
tags:
- summary
- tool
- coding-agent
- kanban
- workflow
---

# Vibe Kanban —— コーディングエージェント用 Kanban ワークスペース

> [!info] 図番ナビ
> **図番**: `GEN-OPS-012` ｜ **台帳**: [[00_図番管理台帳]] ｜ **MOC**: [[00_MOC_運用・ガバナンス・インフラ]] ｜ **出典**: [[GEN-RAW-034_Vibe Kanban コーディングエージェント用Kanbanワークスペース（出典）|GEN-RAW-034]]
> **関連**: [[GEN-CCD-024_1チャットをエージェントチームへ Opus5 12ステップ|GEN-CCD-024]], [[GEN-AGT-019_Graph of Loops Claude Code完全システム10リポジトリ|GEN-AGT-019]], [[GEN-OPS-002_24時間自走する自律型AIエージェントの設計図|GEN-OPS-002]], [[GEN-OPS-015_ephemeral-sandbox 並列エージェント用OSSサンドボックス基盤|GEN-OPS-015]]

> **「差分が引き継ぎポイント。レビューが別タブのままなら、ワークスペースは散らかりを動かしただけ」** — ターミナルタブでエージェントを並走させると計画よりレビューが難しくなる問題を解く。

出典: [[GEN-RAW-034_Vibe Kanban コーディングエージェント用Kanbanワークスペース（出典）|Vibe Kanban コーディングエージェント用Kanbanワークスペース（出典）]]（Dan Kornas @DanKornas, 2026-07-31）

> [!warning] サービス終了予定
> README によると Vibe Kanban は**サービス終了予定**。Bloop 本体は2026年4月に無料ユーザーによる収益化圧迫でシャットダウン済み、コミュニティが維持している。採用検討時は注意。

---

## 一行で

コーディングエージェントの**計画とレビュー**を支援する開発者向け Kanban ワークスペース。各エージェントに専用ブランチ・ターミナル・開発サーバーを割り当て、**差分レビューをワークスペース内に閉じ込める**。

## 解く問題

ターミナルタブ間でエージェントを並走させると:
- どのエージェントが何をやったか分からない
- **実装よりレビューが難しい**
- 差分レビューが別タブに散らばる

## 5つの機能

| 機能 | 内容 |
|---|---|
| **Kanban イシュー** | ボード上で作業を作成・優先順位付け・割り当て |
| **エージェントワークスペース** | エージェントごとにブランチ・ターミナル・開発サーバーを分離 |
| **差分レビュー** | インラインコメント → エージェントへフィードバック |
| **アプリプレビュー** | 組み込みブラウザ・DevTools・インスペクトモード・デバイスエミュレーション |
| **エージェント選択** | Claude Code / Codex / Gemini CLI 含む **10+ エージェント**を切替 |

## 核心: 差分 = 引き継ぎポイント

> @DanKornas: **「The diff is the handoff point. If review still lives in another tab, the workspace has only moved the mess around.」**
> @i_mika_el: 「インライン差分フィードバックこそ、ターミナルタブが決して解決しない部分」

差分レビューをワークスペース外（別タブ・別ツール）に置いたままでは、ワークスペースは散らかりを移動しただけ。**差分をワークスペース内の第一級オブジェクトにする**ことが核心。

## ライセンス・状況

- **Apache License 2.0**（OSS）
- GitHub: BloopAI/vibe-kanban
- **サービス終了予定**（Bloop 本体は2026/4シャットダウン、コミュニティ維持）

---

## 本ボルト内の位置付け

エージェント並列実行の**人間側インターフェース**に焦点。[[GEN-CCD-024_1チャットをエージェントチームへ Opus5 12ステップ|1チャットをエージェントチームへ Opus5 12ステップ]]（worktree隔離）や [[GEN-AGT-019_Graph of Loops Claude Code完全システム10リポジトリ|Graph of Loops Claude Code完全システム10リポジトリ]]（G2 agent-worktree）が「エージェント同士の衝突を防ぐ」技術なら、Vibe Kanban は**人間が複数エージェントの作業を計画・レビューする**ためのUI。[[GEN-OPS-002_24時間自走する自律型AIエージェントの設計図|24時間自走する自律型AIエージェントの設計図]]（24時間運用）の「人間が後から行動を追跡できること」と通底。

## 関連

- エージェント並列のワークスペース分離 → [[GEN-CCD-024_1チャットをエージェントチームへ Opus5 12ステップ|1チャットをエージェントチームへ Opus5 12ステップ]]・[[GEN-AGT-019_Graph of Loops Claude Code完全システム10リポジトリ|Graph of Loops Claude Code完全システム10リポジトリ]]
- エージェント並列のインフラ（隔離土俵） → [[GEN-OPS-015_ephemeral-sandbox 並列エージェント用OSSサンドボックス基盤|ephemeral-sandbox 並列エージェント用OSSサンドボックス基盤]]
- エージェント運用の周辺（アクセス層） → [[GEN-OPS-014_スマホからPCのcodexとccをリモート操作|スマホからPCのcodexとccをリモート操作]]・[[GEN-OPS-013_agmsg CLIエージェント間メッセージング|agmsg CLIエージェント間メッセージング]]
- エージェント運用・追跡性 → [[GEN-OPS-002_24時間自走する自律型AIエージェントの設計図|24時間自走する自律型AIエージェントの設計図]]
