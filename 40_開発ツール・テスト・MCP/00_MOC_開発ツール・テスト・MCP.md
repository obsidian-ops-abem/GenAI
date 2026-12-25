---
doc_id: GEN-DEV-000
title: "00_MOC_開発ツール・テスト・MCP"
aliases:
  - "GEN-DEV-000"
domain: DEV
doc_type: moc
status: active
rev: "1.0"
created: 2026-12-26
updated: 2026-12-26
tags:
  - moc
  - domain-dev
---

# 00_MOC_開発ツール・テスト・MCP（`DEV`）

> [!info] 図番ナビ
> **図番**: `GEN-DEV-000` ｜ **台帳**: [[00_図番管理台帳]] ｜ **フォルダ**: `40_開発ツール・テスト・MCP/` ｜ **所管件数**: 8件

**領域概要**: スキル生成・mcpo・スタックPR・Codex連携・Playwright E2E・Tsumugu・OSS集

## 推奨読み順

[[GEN-DEV-001_agent-skill-creator ワークフローをAIスキル化|GEN-DEV-001]]（スキル化）→ [[GEN-DEV-003_mcpo MCP-to-OpenAPIプロキシ|GEN-DEV-003]]（MCP連携）→ [[GEN-DEV-005_openai codex-plugin-cc Claude CodeからCodexへ委譲|GEN-DEV-005]]（他モデル委譲）→ [[GEN-DEV-002_Playwright業務E2Eテストの統合アーキテクチャ|GEN-DEV-002]]（E2E）

## 所属ノート一覧（8件）

| 図番 | タイトル | 種別 | 状態 | 出典 | 要旨 |
|---|---|---|---|---|---|
| `GEN-DEV-001` | [[GEN-DEV-001_agent-skill-creator ワークフローをAIスキル化\|agent-skill-creator ワークフローをAIスキル化]] | summary | active | [[GEN-RAW-047_agent-skill-creator ワークフローをAIスキル化（出典）\|GEN-RAW-047]] | trendtech33566(@trendtech33566)紹介/FrancyJGLisboa作成のOSS(⭐約2千)。自然文の作業… |
| `GEN-DEV-002` | [[GEN-DEV-002_Playwright業務E2Eテストの統合アーキテクチャ\|Playwright業務E2Eテストの統合アーキテクチャ]] | summary | active | [[GEN-RAW-049_Playwright業務E2Eテストの統合アーキテクチャ（出典）\|GEN-RAW-049]] | lin-yuchen(Developers.io)によるPlaywright+TypeScriptのE2Eテスト設計。Screen O… |
| `GEN-DEV-003` | [[GEN-DEV-003_mcpo MCP-to-OpenAPIプロキシ\|mcpo MCP-to-OpenAPIプロキシ]] | summary | active | [[GEN-RAW-051_mcpo MCP-to-OpenAPIプロキシ（出典）\|GEN-RAW-051]] | DanKornas(@DanKornas)紹介/open-webui作成のOSS(MIT)。MCPサーバをOpenAPI互換アプリへ繋… |
| `GEN-DEV-004` | [[GEN-DEV-004_GitHub公式スタックPRとgh-stackスキル\|GitHub公式スタックPRとgh-stackスキル]] | summary | active | [[GEN-RAW-053_GitHub公式スタックPRとgh-stackスキル（出典）\|GEN-RAW-053]] | tonkotsuboy_com(@tonkotsuboy_com)によるGitHub公式スタック型PRとgh-stackスキルの紹介。… |
| `GEN-DEV-005` | [[GEN-DEV-005_openai codex-plugin-cc Claude CodeからCodexへ委譲\|openai codex-plugin-cc Claude CodeからCodexへ委譲]] | summary | active | [[GEN-RAW-064_openai codex-plugin-cc Claude CodeからCodexへ委譲（出典）\|GEN-RAW-064]] | OpenAI公式プラグイン。Claude Code内からCodexを呼び出し/codex:review(読取専用)・/codex:ad… |
| `GEN-DEV-006` | [[GEN-DEV-006_Tsumugu AI時代のZero Config ドキュメントサーバー\|Tsumugu AI時代のZero Config ドキュメントサーバー]] | summary | active | [[GEN-RAW-072_Tsumugu AI時代のZero Config ドキュメントサーバー（出典）\|GEN-RAW-072]] | おく(DevelopersIO)によるドキュメントサーバー(pre-alpha)。`npx tsumugu dev docs` だけで… |
| `GEN-DEV-007` | [[GEN-DEV-007_Brevio ローカル完結の492種類ツール集\|Brevio ローカル完結の492種類ツール集]] | summary | draft | [[GEN-RAW-003_Brevio 492種の無料ツール（出典）\|GEN-RAW-003]] | WebAssembly/Canvas APIでブラウザ内完結・無料492種ツールを謳うBrevioの紹介記事の要約 |
| `GEN-DEV-008` | [[GEN-DEV-008_無料OSSで有料ツールを代替する10のGitHubリポジトリ\|無料OSSで有料ツールを代替する10のGitHubリポジトリ]] | summary | active (未読) | [[GEN-RAW-001_33 Free GitHub Repositories（出典）\|GEN-RAW-001]] | 有料SaaSを代替できる無料OSSリポジトリ10選の要約 |

## 他機能からの横断参照（`secondary_domains: [DEV]`・17件）

| 図番 | 主機能 | タイトル | 要旨 |
|---|---|---|---|
| `GEN-CCD-008` | `CCD` | [[GEN-CCD-008_Agent Skillsを作る完全プロンプト\|Agent Skillsを作る完全プロンプト]] | AI自身に逆質問させてSKILL.mdを書かせる対話型プロンプトと、Skill運用の作法をまとめた35万PV超のガイドの要約 |
| `GEN-CCD-009` | `CCD` | [[GEN-CCD-009_Claude Code開発者ボリス推奨 MCPサーバー8選\|Claude Code開発者ボリス推奨 MCPサーバー8選]] | Boris Chernyの3原則を軸に、Context7/Playwright/Figma等の公式MCPサーバー8選を紹介する記事の要約 |
| `GEN-CCD-010` | `CCD` | [[GEN-CCD-010_Learn Claude Code ハーネスエンジニアリング学習\|Learn Claude Code ハーネスエンジニアリング学習]] | DanKornas(@DanKornas)紹介/shareAI-lab作成のOSS(MIT)。"Bash is all you nee… |
| `GEN-CCD-011` | `CCD` | [[GEN-CCD-011_Claudeは多層実行エンジン Chatでない\|Claudeは多層実行エンジン Chatでない]] | HeyAnjula(@HeyAnjula)によるClaude 5層(Chat/Code/MCP/Skills/CLAUDE.md)の整… |
| `GEN-CCD-012` | `CCD` | [[GEN-CCD-012_Claude Codeの6層アーキテクチャ ダムループ\|Claude Codeの6層アーキテクチャ ダムループ]] | DailyDoseOfDS(@DailyDoseOfDS_)/Avi Chawla(@_avichawla)によるClaude Cod… |
| `GEN-CCD-013` | `CCD` | [[GEN-CCD-013_Context Engineering Claude Codeの文脈設計\|Context Engineering Claude Codeの文脈設計]] | 発話前の約7,850トークンを設計対象とし、削除優先・段階的開示・サブエージェント委譲で窓を保つ規律（/context・4失敗モード・… |
| `GEN-CCD-014` | `CCD` | [[GEN-CCD-014_Boris Cherny 講演 Claude Codeハーネスとproduct overhang\|Boris Cherny 講演 Claude Codeハーネスとproduct overhang]] | Boris Cherny(@chaobon・Claude Codeリード)講演。モデル毎にシステムプロンプト80%削除・ハーネス一から… |
| `GEN-CCD-015` | `CCD` | [[GEN-CCD-015_AIフレンドリーなCLIを開発するテクニック\|AIフレンドリーなCLIを開発するテクニック]] | shunsuke_suzuki(Zenn)によるOSS CLIをAIが扱いやすくする設計論。AIは知られたOSSでないと知識を持たず・… |
| `GEN-CCD-016` | `CCD` | [[GEN-CCD-016_SKILL.md入門 新人研修マニュアル\|SKILL.md入門 新人研修マニュアル]] | @futatabi_rojodeによるSKILL.md初心者向け解説(日本語)。SKILL.mdは「新人に渡す引き継ぎマニュアル」・プ… |
| `GEN-CCD-017` | `CCD` | [[GEN-CCD-017_Memory Engineering 最も見過ごされる層\|Memory Engineering 最も見過ごされる層]] | @beamnxwによるMemory Engineeringの重要性提起。Context engineering(今モデルが見るもの)v… |
| `GEN-CCD-018` | `CCD` | [[GEN-CCD-018_Thoric講演 Fableフィールドガイド unhobblingとunknowns\|Thoric講演 Fableフィールドガイド unhobblingとunknowns]] | Thoric(Dropac on Claude Code @ Anthropic)講演。Fableロールアウト同期。「モデルは設計でな… |
| `GEN-CCD-019` | `CCD` | [[GEN-CCD-019_Lmas講演 Context EngineeringとMemory Systemsの祭具\|Lmas講演 Context EngineeringとMemory Systemsの祭具]] | Lmas(Anthropic Applied AI・startup/founder向け)講演。「知性はcontextで乗算される」・c… |
| `GEN-CCD-020` | `CCD` | [[GEN-CCD-020_Thoric講義2 ビデオ編集case studyとunknown unknowns\|Thoric講義2 ビデオ編集case studyとunknown unknowns]] | Thoric(Claude Codeチーム)小規模イベント講演・Thoric講演 Fableフィールドガイド unhobblingとu… |
| `GEN-CCD-021` | `CCD` | [[GEN-CCD-021_Claude Code神設定入門 AGENTS.mdと検査の仕組み\|Claude Code神設定入門 AGENTS.mdと検査の仕組み]] | @MakeAI_CEOによる日本語セットアップガイド(2026-10-03)。海外3原則(**約100行の入口+詳細資料**[Open… |
| `GEN-CCD-022` | `CCD` | [[GEN-CCD-022_Claude Managed Agents進化 トークンから本番エージェントへ\|Claude Managed Agents進化 トークンから本番エージェントへ]] | Anthropic製品エンジニア。**3段階進化**: Message AI(トークン出入力)→Agent SDK(ループ/コンテキス… |
| `GEN-PRJ-002` | `PRJ` | [[GEN-PRJ-002_ccc-forgejo-actions自動配備\|ccc-forgejo-actions自動配備]] | ccc — Forgejo Actions自動配備（Redmine #428） |
| `GEN-PRJ-002-S1` | `PRJ` | [[GEN-PRJ-002-S1_ccc-forgejo-actions自動配備 進捗レポート\|ccc-forgejo-actions自動配備 進捗レポート]] | ccc Forgejo Actions自動配備（#428）進捗・問題点（NotebookLM投入用） |

## 未要約出典キュー（`raw-pending`・2件）

| 出典図番 | タイトル | 備考 |
|---|---|---|
| `GEN-RAW-105` | [[GEN-RAW-105_connect24h Playwright E2E責務分離（出典）\|connect24h Playwright E2E責務分離（出典）]] | 未要約・補遺候補: Playwright E2E責務分離（GEN-DEV-002関連） |
| `GEN-RAW-131` | [[GEN-RAW-131_Aurora PostgreSQL DBブランチングでPR別検証環境（出典）\|Aurora PostgreSQL DBブランチングでPR別検証環境（出典）]] | 新規クリップ クイック登録（未要約・暫定:DEV） |

---
← [[00_図番管理台帳]] へ戻る
