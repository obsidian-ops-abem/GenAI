---
doc_id: GEN-PKM-002
title: Claude Code×Obsidianで第二の脳を作る 2000時間の設計ルール
aliases:
- GEN-PKM-002
- 02_Claude Code×Obsidianで第二の脳を作る 2000時間の設計ルール
domain: PKM
secondary_domains:
- CCD
doc_type: summary
status: active
rev: '1.0'
moc: '[[00_MOC_PKM・第二の脳]]'
source_id: '[[GEN-RAW-028_Claude Code×Obsidianで第二の脳を作る 2000時間の設計ルール（出典）|GEN-RAW-028]]'
related_ids:
- '[[GEN-PKM-007_Claude×Obsidianで第二の脳を作る|GEN-PKM-007]]'
- '[[GEN-CCD-013_Context Engineering Claude Codeの文脈設計|GEN-CCD-013]]'
- '[[GEN-PKM-001_Claude Code 超初心者ボルション道場|GEN-PKM-001]]'
- '[[GEN-CCD-002_Claude Code 計画と実行を分けるワークフロー|GEN-CCD-002]]'
- '[[GEN-CCD-003_Claude Code 8時間を1時間にする10の方法|GEN-CCD-003]]'
source: https://x.com/ClaudeCode_aca/status/2079516464948887925
article_url: https://x.com/i/article/2078741136177516544
author: Claude Codeアカデミア (@ClaudeCode_aca)
published: 2026-07-21
created: 2026-07-31
tags:
- summary
- claude-code
- obsidian
- pkm
- second-brain
- claude-md
---

# Claude Code×Obsidianで第二の脳を作る — 2,000時間の設計ルール

> [!info] 図番ナビ
> **図番**: `GEN-PKM-002` ｜ **台帳**: [[00_図番管理台帳]] ｜ **MOC**: [[00_MOC_PKM・第二の脳]] ｜ **出典**: [[GEN-RAW-028_Claude Code×Obsidianで第二の脳を作る 2000時間の設計ルール（出典）|GEN-RAW-028]]
> **関連**: [[GEN-PKM-007_Claude×Obsidianで第二の脳を作る|GEN-PKM-007]], [[GEN-CCD-013_Context Engineering Claude Codeの文脈設計|GEN-CCD-013]], [[GEN-PKM-001_Claude Code 超初心者ボルション道場|GEN-PKM-001]], [[GEN-CCD-002_Claude Code 計画と実行を分けるワークフロー|GEN-CCD-002]]

> **制約は「縛り」じゃなく「設計図」。明確なほどAIの仕事が正確になる。** — Claude Code アカデミア（2,000時間運用）による、Claude Code×Obsidian 実践ガイドの決定版。

出典: [[GEN-RAW-028_Claude Code×Obsidianで第二の脳を作る 2000時間の設計ルール（出典）|Claude Code×Obsidianで第二の脳を作る 2000時間の設計ルール（出典）]]（@ClaudeCode_aca, 2026-07-21。本文はユーザー提供クリップから再構成）

---

## 一行で

Claude Code × Obsidian で「第二の脳」を5分で構築する手順から、**CLAUDE.md 設計・6つの運用パターン・2,000時間で辿り着いた7つの設計ルール・安全策**まで網羅した実務寄りのガイド。

## 本記事の位置付け

本ボルト既存の [[GEN-PKM-007_Claude×Obsidianで第二の脳を作る|Claude×Obsidianで第二の脳を作る]]（Karpathy LLM Wiki パターンの概念解説）と同じテーマだが、本記事は** Claude Codeアカデミア（2,000時間運用・超大企業から研修依頼を受けるチーム）による実践版**。セットアップ手順・CLAUDE.md の中身・運用ルール・安全対策まで踏み込み、より実務寄り。

## 核心マインドセット

| 病因 | 処方箋 |
|---|---|
| メモを「溜めるだけ」→ 知識のゴミ箱 | AIが読める形で持つ |
| 新チャットごとにゼロから説明 | CLAUDE.md に1回書けば終わり |
| 「あれどこだっけ」 | Vault全体をAIが意味ベースで横断検索 |

## 5分セットアップ（3ステップ）

1. Obsidian インストール（obsidian.md、無料・商用OK）
2. Vault フォルダで `claude` 起動（`cd ~/Documents/MyVault && claude`）
3. **キックオフプロンプト**:

```text
ObsidianをAIとの情報管理に使いたい。
僕の目標・タスク・好みについて質問して、
すり合わせが終わったらVaultのフォルダ構造と
CLAUDE.mdを提案・作成して。
```

→ Claude Code が**逆質問**し、答えるだけで フォルダ構造／CLAUDE.md／タグ規則／テンプレート／安全ルール／既存ノート整理を自動生成。コード不要。

## CLAUDE.md = 脳の設計図（核心）

起動時に毎回読まれる指示書。第二の脳の質はここで決まる。

### 書くべき5要素

1. フォルダ構造の説明
2. タグ規則（kebab-case 統一等）
3. ノートテンプレート
4. リンク規則
5. **安全ルール**（元ノート消さない・削除は提案のみ）

### フォルダ構成 2パターン

**① 知識ベース型**（初心者向け）: `CLAUDE.md` / `books/` / `articles/` / `wiki/`
**② プロジェクト型**: `CLAUDE.md` + `docs/{daily,research}`

> **制約を厳密にするほどAIの出力が上がる**（AIエージェント100体以上で確信）

## 6つの運用パターン

| # | パターン | プロンプト例 |
|---|---|---|
| ① | **知識検索** | 「プロジェクトXでリスクに言及したメモだけ抜き出して要約して」— **意味ベース検索** |
| ② | **自動整理** | 「Clippings内のノートを内容ごとに振り分けて」 |
| ③ | **自動タグ付け** | 「今週更新したノートに規則沿いのタグを」 |
| ④ | **リンク自動生成** | 「関連しそうな既存ノートを `[[リンク]]` して」 |
| ⑤ | **週次レビュー** | 「停滞プロジェクトにフラグを立てて」 |
| ⑥ | **過去の自分と対話** | 「1年前、転職について何を考えていた？」 |

まず①②③から。

## 2,000時間の設計ルール7つ（本文で最も価値がある部分）

### 散らかりを構造で防ぐ（①〜④）
特に③が効果的 → CLAUDE.md に1行: **「保存前に既存ノートと重複がないか確認して」**。AIが自動重複チェック。

### AIが迷わず動ける命名と棚卸し（⑤〜⑦）

- **⑤ プレフィックスで種別統一**: `feedback_` / `project_` / `reference_` / `user_` → **AIの検索が段違いに速くなる**
- **⑥ ノート冒頭にメタ情報**（名前・説明・種別）→ AIが「開く前に関連性判断」、全ノート読まなくて済む
- **⑦ 月次棚卸し**: 「完了済み・古い情報を整理。削除候補は一覧で提案だけ」→ **「捨てる」まで仕組み化できたら情報管理の上位1%**

## 安全に使う3つの注意点

AIはファイルの移動・削除・書き換えができる。**消失リスクはゼロではない。**

1. **バックアップ絶対** — Vault を Git 管理（「変更前に保存して」と指示）／クラウド（iCloud/Dropbox）／初回は丸ごとコピー
2. **CLAUDE.md の安全ルール3行**:
   ```markdown
   - 元のノートは絶対に削除しない
   - 整理は「移動」のみ。削除は「提案」だけ
   - 大規模変更前にGitで現在状態を保存
   ```
3. **「小さく試してから一括」が鉄則** — まず2〜3ファイルでテスト→意図通り確認→範囲拡大。20万円案件を1時間完遂するチームでも省略しない

## 上級オプション（シンプル版で十分）

- **MCP連携** — タグ・バックリンクを直接操作（プラグイン2つ＋コマンド）。**体感でシンプル版が8割カバー**
- **Claudianプラグイン** — Obsidian 内に Claude Code 統合、ターミナル不要（Claude有料プラン＋BRAT）

> **結論：シンプル版で十分。まずはターミナルで `claude` と打つところから。**

---

## 本ボルト（このVault）との照合

本ボルトはまさにこの記事の実践例そのもの。対応関係:

| 記事の要素 | 本ボルトでの対応 |
|---|---|
| CLAUDE.md（脳の設計図） | `CLAUDE.md`（3層構造・Ingest/Query/Lint・命名規約） |
| フォルダ構造 | `01_raw-sources/` / `02_wiki/` / `99_to_delete/` |
| 月次棚卸し（ルール⑦） | `02_wiki/lint-report.md`（Lint操作） |
| 安全ルール | CLAUDE.md「削除はしない。`99_to_delete/` へ移動」 |
| 週次レビュー（運用⑤） | `log.md`（時系列ログ）＋ `index.md`（カタログ） |
| 重複チェック（ルール③） | Ingest手順「関連既存ページがあれば反映・矛盾があれば明記」 |
| ノート冒頭メタ（ルール⑥） | frontmatter（`title`/`tags`/`source`/`created`） |

→ 本ボルトは記事のベストプラクティスを**ほぼ網羅的に実装済み**。記事はその設計思想を補強する参考文献として有用。

---

## 関連

- 同テーマの概念版（Karpathy LLM Wiki） → [[GEN-PKM-007_Claude×Obsidianで第二の脳を作る|Claude×Obsidianで第二の脳を作る]]
- CLAUDE.md運用規律 → [[GEN-CCD-013_Context Engineering Claude Codeの文脈設計|Context Engineering Claude Codeの文脈設計]]
- 初心者チュートリアル（本ボルト導入版） → [[GEN-PKM-001_Claude Code 超初心者ボルション道場|Claude Code 超初心者ボルション道場]]
- 計画と実行の分離 → [[GEN-CCD-002_Claude Code 計画と実行を分けるワークフロー|Claude Code 計画と実行を分けるワークフロー]]
- Claude Code時短10選 → [[GEN-CCD-003_Claude Code 8時間を1時間にする10の方法|Claude Code 8時間を1時間にする10の方法]]
- Obsidian機能の再着目（連携は理由でなく帰結） → [[GEN-PKM-003_Obsidianのおすすめ機能と選ぶ理由|Obsidianのおすすめ機能と選ぶ理由]]
