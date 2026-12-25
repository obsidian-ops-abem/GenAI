---
doc_id: GEN-SYS-001
title: "CLAUDE.md — このボルトの運用ルール"
aliases:
  - "GEN-SYS-001"
domain: SYS
doc_type: schema
status: active
rev: "2.0"
moc: "[[00_MOC_管理・運用]]"
created: 2026-07-29
updated: 2026-12-26
tags:
  - schema
---

# このボルトの運用ルール

> [!info] 図番ナビ
> **図番**: `GEN-SYS-001` ｜ **台帳**: [[00_図番管理台帳]] ｜ **MOC**: [[00_MOC_管理・運用]] ｜ **ログ**: [[GEN-SYS-003_log|log]]

Claude / エージェントがこのボルト（`GenAI`）を編集するときに従う運用規約。Andrej Karpathy の "LLM Wiki" パターン（[[GEN-PKM-007_Claude×Obsidianで第二の脳を作る|Claude×Obsidianで第二の脳を作る]]）を基盤に、**不変図番管理** と **Obsidian Web Clipper 随時クリップ運用** を両立させるため 2026-12-26 に再設計した。

## フォルダ構成（最大2階層・10機能＋出典＋Inbox）

| フォルダ | 機能コード | 役割 |
|---|---|---|
| ルート直下 | `SYS` | [[00_図番管理台帳]]（静的マスター）、`00_図番管理台帳.base`（Obsidian Bases動的台帳）、[[CLAUDE]]、[[index]]（軽量入口） |
| `00_管理・運用/` | `SYS` | ログ（[[GEN-SYS-003_log\|log]]）、仕訳索引、Obsidian用語・操作メモ、日次メモ（[[00_MOC_管理・運用]]） |
| `10_エージェント設計/` | `AGT` | Harness / Loop / Graph 設計論、Loop実践、Graph実装、検証器・マージゲート（[[00_MOC_エージェント設計]]） |
| `20_ClaudeCode・開発実践/` | `CCD` | Claude Code本体・アーキテクチャ、AGENTS.md / SKILL.md / MCP、ワークフロー・Spec駆動、モデル運用（[[00_MOC_ClaudeCode・開発実践]]） |
| `30_運用・ガバナンス・インフラ/` | `OPS` | 長時間自律運用、Agent Factory、HITL、組織ハーネス、herdr / agmsg / sandbox / Orca（[[00_MOC_運用・ガバナンス・インフラ]]） |
| `40_開発ツール・テスト・MCP/` | `DEV` | スキル生成、mcpo、スタックPR、Codex連携、Playwright E2E、Tsumugu、OSSリスト（[[00_MOC_開発ツール・テスト・MCP]]） |
| `50_LLM・RAG・メモリ/` | `LLM` | LLM基礎/訓練、RAG/GraphRAG/PixelRAG、知識グラフ、メモリ設計、トレーシング、ベクトルDB（[[00_MOC_LLM・RAG・メモリ]]） |
| `60_決定モデル_Jev/` | `JEV` | Jev / System One Decision Model 専門群（[[00_MOC_決定モデル_Jev]]） |
| `70_PKM・第二の脳/` | `PKM` | Obsidian × Claude Code 第二の脳構築・PKM運用（[[00_MOC_PKM・第二の脳]]） |
| `80_エンジニアリング基盤・思考法/` | `ENG` | セキュリティ、要件・設計プロセス、リスク管理、リモートワーク、定量思考、論文図表作法（[[00_MOC_エンジニアリング基盤・思考法]]） |
| `90_プロジェクト/` | `PRJ` | 実案件・ホームラボプロジェクト記録、関連調査、外部投入用進捗レポート（[[00_MOC_プロジェクト]]） |
| `95_出典_raw-sources/` | `RAW` | 不変の一次出典ノート・文字起こし原文（[[GEN-RAW-017_raw-sources について\|raw-sources について]]） |
| `Clippings/` | `INB` | **Web Clipper 受信箱**（直下＝未処理 Inbox / `_archive/YYYY-MM/`＝処理済アーカイブ） |

## 不変図番ルール（Drawing Number System）

- **基本フォーマット**: `GEN-<機能コード3文字>-<3桁連番>`（例: `GEN-AGT-001`, `GEN-RAW-130`）
  - 各機能 MOC は `-000`（例: `GEN-AGT-000`）を予約。
- **永久欠番（不変原則）**: 一度採番した図番は、フォルダ移動・改題・廃止を行っても**再利用しない**。
- **ファイル名**: `<図番>_<日本語/英語短題>.md`（Windows 260文字上限回避のため短題目安 60文字以内、版数は入れない）。
- **改版（`rev`）**: 誤記修正・リンク補強は `1.0` → `1.1`、大幅追記・統合は `2.0`。履歴は Git と [[GEN-SYS-003_log|log]] に記録。
- **追補・原文枝番**: 親ノート付随の進捗・補遺は `-S1`（例: `GEN-PRJ-002-S1`）、`.txt` 文字起こし原文は `-T`（例: `GEN-RAW-059-T`）。
- **統合・廃止**: `status: superseded` と `superseded_by: GEN-XXX-NNN` を付与し台帳に残す。
- **複数機能横断ノート**: 物理ファイルは最も主眼となる1機能（`domain`）にのみ配置し、他機能は `secondary_domains: [...]` に記載して副機能 MOC と Bases で横断表示する。
- **採番方法**: [[00_図番管理台帳]] 冒頭の「機能別サマリー＆採番カウンタ表」の次回採番を使い、登録時にカウンタを更新する。

## Web Clipper 2ルート受入フロー（Ingest）

オーナーは普段の閲覧時に **分類・図番を一切考えず `Clippings/` 直下へ 1 クリッククリップ**する。クリップされたファイルは `00_図番管理台帳.base` の「未整理Inbox」ビューに即出現する。

仕訳時（週1回、または AI へ「Clippingsを仕訳して」と指示）は以下の手順で処理する：

0. **URL重複・主旨チェック**: `source` URL（`?utm_*` 除去・末尾 `/` 正規化）を既存 `95_出典_raw-sources/` および台帳と照合。重複や Vault 主旨外は削除せず `Clippings/` 直下に `status: clip-inbox`・`triage_note` 付きで残しオーナー確認へ回す。
1. **ルート A — クイック登録（大量クリップ時・要約後回し）**:
   - ファイル名を `GEN-RAW-NNN_<短題>（出典）.md` へ正規化（`Post by @xxx on X.md` の衝突と長大ファイル名を解消）。
   - フロントマター `author` の `[[@handle]]` をプレーンテキスト `@handle` へ脱リンク（幽霊リンク防止）。
   - `doc_id`, `aliases: ["GEN-RAW-NNN"]`, 暫定 `domain`, `doc_type: raw-source`, `status: raw-pending`, `rev: "1.0"` を付与し `95_出典_raw-sources/` へ移動。
   - [[00_図番管理台帳]] の RAW 台帳とカウンタを更新（Bases の未要約キューにも自動反映）。
2. **ルート B — フル Ingest（即ナレッジ化）**:
   - ルート A で出典 `GEN-RAW-NNN` を確定（`status: active`）。
   - 該当機能フォルダへ `GEN-<FUNC>-<NNN>_<短題>.md` 要約ノートを作成（標準フロントマター＋冒頭 `> [!info] 図番ナビ` Callout＋出典への `source_id` 付与）。出典側にも `summary_ids` 逆リンクを付与。
   - [[00_図番管理台帳]]（行追記＋カウンタ更新）・該当 `00_MOC_<機能名>`（および副機能 MOC）・[[GEN-SYS-003_log|log]] 末尾（`- YYYY-MM-DD HH:MM Ingest: ...`）の 3 点を更新。
   - 処理済み元クリップが残る場合は `Clippings/_archive/YYYY-MM/YYYYMMDD_<短題>.md` へ移動。

## 標準フロントマター規約

```yaml
doc_id: GEN-AGT-001
title: "ノートのタイトル"
aliases:
  - "GEN-AGT-001"
domain: AGT
secondary_domains: [OPS]   # 横断時のみ
doc_type: summary          # summary / concept / howto / project / supplement / raw-source / moc / ledger / schema / log
status: active             # active / draft / completed / raw-pending / clip-inbox / archived / superseded
rev: "1.0"
moc: "[[00_MOC_エージェント設計]]"
source_id: "[[GEN-RAW-008_LOOP vs GRAPH vs HARNESS ENGINEERING（出典）|GEN-RAW-008]]"
related_ids:
  - "[[GEN-AGT-002_Prompt to Graph Engineering 5層の統一モデル|GEN-AGT-002]]"
created: YYYY-MM-DD
tags: [summary, ...]
```

## Query ＆ Lint

- **Query**: [[00_図番管理台帳]] または各機能 MOC から関連図番を辿り、根拠付きで回答する。有益な回答は該当機能フォルダへ新図番で書き戻し [[GEN-SYS-003_log|log]] 末尾に追記する。
- **Lint（週1回目安）**: リンク切れ 0件・曖昧リンク 0件・幽霊 `[[@handle]]` 0件・`doc_id` 重複 0件・全図番の台帳/MOC 到達性を点検し、[[GEN-SYS-003_log|log]] 末尾に記録する。

> [!warning] CLI 操作時の注意
> 1. 大規模な移動・リネーム前は **Obsidian を閉じるか `obsidian-git` の自動バックアップを停止**すること（3分毎自動コミット＋2リモート自動プッシュ防止）。
> 2. CLI リネームは Obsidian の自動リンク更新が働かないため、変更時は全 `.md` の Wikilink 追従と自動検証を必ず実施すること。
