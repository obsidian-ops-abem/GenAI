---
doc_id: GEN-CCD-027
title: Claude Codeのmodelの仕様 セッション別固定とs決定
aliases:
- GEN-CCD-027
- 06_Claude Codeのmodelの仕様 セッション別固定とs決定
domain: CCD
doc_type: summary
status: active
rev: '1.0'
moc: '[[00_MOC_ClaudeCode・開発実践]]'
source_id: '[[GEN-RAW-109_Claude Codeのmodelの仕様 セッション別固定とs決定（出典）|GEN-RAW-109]]'
related_ids:
- '[[GEN-CCD-024_1チャットをエージェントチームへ Opus5 12ステップ|GEN-CCD-024]]'
- '[[GEN-JEV-002_Jev Engineering 決定と生成を分離するSystem One|GEN-JEV-002]]'
source: https://x.com/oikon48/status/2082468320960471251
author: Oikon（@oikon48）
published: 2026-07-29
created: 2026-07-30
tags:
- summary
- claude-code
- model
- session
- cost
ingest-note: 本ボルト主旨（AIエージェント設計・PKM）内のClaude Code運用Tipsとして受け入れた。02_wiki/summaries/06_claude/直下に未分類(tags:clippingsのまま)で混入していたのを是正し(#502系統・2026-09-23)、既存カテゴリ01_AI/02_Claude Code実践/04_マルチエージェントとモデル運用（モデル/effort/コスト運用）へ分類した。要約はポスト本文＋主要リプライの要点（sキー決定・--modelオプション・fable[1m]の挙動）を抽出し、出典全文はraw-sourcesへ移設した。
---

# Claude Codeの `/model` の仕様 — セッション別固定と `s` 決定

> [!info] 図番ナビ
> **図番**: `GEN-CCD-027` ｜ **台帳**: [[00_図番管理台帳]] ｜ **MOC**: [[00_MOC_ClaudeCode・開発実践]] ｜ **出典**: [[GEN-RAW-109_Claude Codeのmodelの仕様 セッション別固定とs決定（出典）|GEN-RAW-109]]
> **関連**: [[GEN-CCD-024_1チャットをエージェントチームへ Opus5 12ステップ|GEN-CCD-024]], [[GEN-JEV-002_Jev Engineering 決定と生成を分離するSystem One|GEN-JEV-002]]

> **`/model` の通常選択は「今後新しく起動するセッションの既定モデル」を変える。個々のセッションだけモデルを固定したい場合は、モデル選択時に `s` で決定するか、起動時に `--model` オプションを使う。**

出典: [[GEN-RAW-109_Claude Codeのmodelの仕様 セッション別固定とs決定（出典）|Claude Codeのmodelの仕様 セッション別固定とs決定（出典）]]（@oikon48, 2026-07-29。本文はXポスト＋リプライスレッドの全文を使用）

---

## 一行で

@oikon48 による Claude Code `/model` の挙動共有。並列で複数セッションを開いている場合、通常の `/model` 選択は「既存セッションへの即時影響」ではなく「以後新規に起動するセッションの既定モデル」を変える（リプライで訂正・確定）。**個別セッションだけモデルを固定したいときは `s` キーでの決定、または起動時の `--model` オプションを使う**。

## 挙動の詳細

- 通常の `/model` からのモデル変更は、**今後新しく起動するセッションの既定モデル**を変える（元ポストの「並列セッションに影響する」という表現は、リプライでの訂正を経てこの意味に確定した）
- **そのセッションだけモデルを固定したい場合**:
  - `/model` でモデル選択時に **`s` で決定**する
  - 起動時に **`--model` オプション**を指定する（例: `claude --model fable`）
  - いずれも他の Claude Code セッションには影響しない
- `claude --model fable` は 200K コンテキストの fable が起動する。**1M コンテキストを明示するには `claude --model fable[1m]`** が必要、という指摘に対し、投稿者が手元検証: `claude --model fable` でも実際には1Mコンテキストで起動し、`claude --model fable[1m]` はむしろ Claude Code が起動しなかった（**リプライ間で食い違いがあり、本投稿時点のバージョンでの挙動として鵜呑みにせず自身の環境で確認が要る**）

## リプライから見えるユースケース

- worktreeで並列セッションを開いている際、通常の `/model` 変更が「探索用に割り当てたhaikuセッション」まで意図せず巻き込みコスト増になった事例（`s` 決定で回避）
- 複数プロジェクト・複数タブを並行運用している場合ほど、セッション限定指定（`s` または `--model`）の価値が高い

## 本ボルト内の位置付け

- [[GEN-CCD-024_1チャットをエージェントチームへ Opus5 12ステップ|1チャットをエージェントチームへ Opus5 12ステップ]]・[[GEN-JEV-002_Jev Engineering 決定と生成を分離するSystem One|Jev Engineering 決定と生成を分離するSystem One]] が扱う「役割別モデル/effortルーティング」の**最も基礎的な前提**（そもそもセッション単位でモデルをどう固定するか）にあたる
- モデル設定の公式ドキュメント参照先: [code.claude.com モデル設定 - Claude Code Docs](https://t.co/kppXQhPeJu)（リンク先は本要約作成時点で内容未検証）

## 判断根拠（なぜ受け入れたか）

frontmatterの `ingest-note` を参照。vault主旨（AIエージェント設計・PKM）内のClaude Code運用Tipsであり、既存カテゴリ「04_マルチエージェントとモデル運用」の対象（モデル運用の基礎挙動）に合致するため受け入れた。

## 関連

- モデル/effortルーティングの応用 → [[GEN-CCD-024_1チャットをエージェントチームへ Opus5 12ステップ|1チャットをエージェントチームへ Opus5 12ステップ]]
- モデルルーティングの自動化版 → [[GEN-JEV-002_Jev Engineering 決定と生成を分離するSystem One|Jev Engineering 決定と生成を分離するSystem One]]
