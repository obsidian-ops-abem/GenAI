---
doc_id: GEN-OPS-000
title: "00_MOC_運用・ガバナンス・インフラ"
aliases:
  - "GEN-OPS-000"
domain: OPS
doc_type: moc
status: active
rev: "1.0"
created: 2026-12-26
updated: 2026-12-26
tags:
  - moc
  - domain-ops
---

# 00_MOC_運用・ガバナンス・インフラ（`OPS`）

> [!info] 図番ナビ
> **図番**: `GEN-OPS-000` ｜ **台帳**: [[00_図番管理台帳]] ｜ **フォルダ**: `30_運用・ガバナンス・インフラ/` ｜ **所管件数**: 17件

**領域概要**: 長時間自律運用・Agent Factory・HITL・組織ハーネス・herdr/agmsg/sandbox

## 推奨読み順

[[GEN-OPS-002_24時間自走する自律型AIエージェントの設計図|GEN-OPS-002]]（24h自走）→ [[GEN-OPS-001_エージェントファクトリの作り方 ビルダーズガイド|GEN-OPS-001]]（ファクトリ）→ [[GEN-OPS-009_ジェネレータ×エバリュエータハーネスで長時間走るエージェント|GEN-OPS-009]]（評価分離）→ [[GEN-OPS-017_herdrを使いこなす エージェント連携と自作プラグイン|GEN-OPS-017]]（インフラ実装）

## 所属ノート一覧（17件）

| 図番 | タイトル | 種別 | 状態 | 出典 | 要旨 |
|---|---|---|---|---|---|
| `GEN-OPS-001` | [[GEN-OPS-001_エージェントファクトリの作り方 ビルダーズガイド\|エージェントファクトリの作り方 ビルダーズガイド]] | summary | active | [[GEN-RAW-032_エージェントファクトリの作り方 ビルダーズガイド（出典）\|GEN-RAW-032]] | Av1dlive(@Av1dlive)によるAgent Factory完全構築ガイド(約5400語)。5ステーション(ABOM/組立/… |
| `GEN-OPS-002` | [[GEN-OPS-002_24時間自走する自律型AIエージェントの設計図\|24時間自走する自律型AIエージェントの設計図]] | summary | active | [[GEN-RAW-033_24時間自走する自律型AIエージェントの設計図（出典）\|GEN-RAW-033]] | AIテック(@aitech_jp)による長時間運用エージェントの日本語実務ガイド。4層(Trigger/Workflow/Agent/… |
| `GEN-OPS-003` | [[GEN-OPS-003_AI協業の発注の型 HITL実務\|AI協業の発注の型 HITL実務]] | summary | active | [[GEN-RAW-042_AI協業の発注の型 HITL実務（出典）\|GEN-RAW-042]] | sh-fukaya(Qiita)によるHITL実務レシピ。AIの成果物を一括で受け取らず依頼・承認・検証の3点だけに人が関与。3つの型… |
| `GEN-OPS-004` | [[GEN-OPS-004_YC QM マルチプレイヤーエージェントハーネス\|YC QM マルチプレイヤーエージェントハーネス]] | summary | active | [[GEN-RAW-054_YC QM マルチプレイヤーエージェントハーネス（出典）\|GEN-RAW-054]] | Y Combinator(@ycombinator)が社内使用していたマルチエージェントハーネス「QM」をMITでOSS化(yc-so… |
| `GEN-OPS-005` | [[GEN-OPS-005_Company OS 自律型企業運営のアーキテクチャ\|Company OS 自律型企業運営のアーキテクチャ]] | summary | active | [[GEN-RAW-056_Company OS 自律型企業運営のアーキテクチャ（出典）\|GEN-RAW-056]] | ai_hakase_(@ai_hakase_)紹介のLLMを企業基幹業務を自律的にこなす「OS」として機能させる設計論。Single … |
| `GEN-OPS-006` | [[GEN-OPS-006_Sam Altman スタンフォード システム設計とスケール\|Sam Altman スタンフォード システム設計とスケール]] | summary | active | [[GEN-RAW-060_Sam Altman スタンフォードシステム設計クラス Q&A（出典）\|GEN-RAW-060]] | Sam Altman(OpenAI CEO)がスタンフォードシステム設計クラスで語ったQ&A(文字起こし)。スケールの創発特性(経験的… |
| `GEN-OPS-007` | [[GEN-OPS-007_Boris対談 Anthropic内部Claude運用とエージェント設計\|Boris対談 Anthropic内部Claude運用とエージェント設計]] | summary | active | [[GEN-RAW-076_Boris对談 Anthropic内部Claude運用とエージェント設計（出典）\|GEN-RAW-076]] | Boris(Anthropic)×Mark(AMD CEO)対談(文字起こし)。Claude Code誕生(モデル自体がソフトウェア・… |
| `GEN-OPS-008` | [[GEN-OPS-008_Claudeを会社にする 42スキルの組織図\|Claudeを会社にする 42スキルの組織図]] | summary | active | [[GEN-RAW-077_Claudeを会社に 42スキル組織図（出典）\|GEN-RAW-077]] | @seeconvmによるClaudeを42スキルで本物の組織図のように構造化(開発者/デザイナー/マーケティング/ソーシャル/財務/中… |
| `GEN-OPS-009` | [[GEN-OPS-009_ジェネレータ×エバリュエータハーネスで長時間走るエージェント\|ジェネレータ×エバリュエータハーネスで長時間走るエージェント]] | summary | active | [[GEN-RAW-080_Anthropicハーネスジェネレータ×エバリュエータで長時間走るエージェント（出典）\|GEN-RAW-080]] | Ash×Andrew(Anthropic Claude Codeチーム)によるエンジニアカンファレンス(文字起こし)。長時間走る3障害… |
| `GEN-OPS-010` | [[GEN-OPS-010_Claude Code共同製作者 Light Cone対談\|Claude Code共同製作者 Light Cone対談]] | summary | active | [[GEN-RAW-088_Claude Code共同製作者 Light Cone対談（出典）\|GEN-RAW-088]] | Light Cone(YCポッドキャスト)がClaude Code共同製作者を迎えた回。誕生秘話(Anthropic Labs・2日プ… |
| `GEN-OPS-011` | [[GEN-OPS-011_Grokbot PMをエージェント同僚化するワークフロー\|Grokbot PMをエージェント同僚化するワークフロー]] | summary | active | [[GEN-RAW-121_Grokbot PMをエージェント同僚化するワークフロー（出典）\|GEN-RAW-121]] | Grokbot製品チーム(Kevin DeParrco)。エージェントを「同僚」として扱う4要素(複数ツール横断/on the job… |
| `GEN-OPS-012` | [[GEN-OPS-012_Vibe Kanban コーディングエージェント用Kanbanワークスペース\|Vibe Kanban コーディングエージェント用Kanbanワークスペース]] | summary | active | [[GEN-RAW-034_Vibe Kanban コーディングエージェント用Kanbanワークスペース（出典）\|GEN-RAW-034]] | DanKornas(@DanKornas)によるコーディングエージェント向けKanbanワークスペース(BloopAI/vibe-ka… |
| `GEN-OPS-013` | [[GEN-OPS-013_agmsg CLIエージェント間メッセージング\|agmsg CLIエージェント間メッセージング]] | summary | active | [[GEN-RAW-035_agmsg CLIエージェント間メッセージング（出典）\|GEN-RAW-035]] | fujibee(@fujibee)によるCLI AIエージェント間メッセージングOSS(Claude Code/Codex/openc… |
| `GEN-OPS-014` | [[GEN-OPS-014_スマホからPCのcodexとccをリモート操作\|スマホからPCのcodexとccをリモート操作]] | summary | active | [[GEN-RAW-039_スマホからPCのcodexとccをリモート操作（出典）\|GEN-RAW-039]] | Bysir(@hi_bysir)によるスマホ→PCリモート操作ハック。Herdr(ターミナルマルチプレクサ+Agent First)+… |
| `GEN-OPS-015` | [[GEN-OPS-015_ephemeral-sandbox 並列エージェント用OSSサンドボックス基盤\|ephemeral-sandbox 並列エージェント用OSSサンドボックス基盤]] | summary | active | [[GEN-RAW-040_ephemeral-sandbox 並列エージェント用OSSサンドボックス基盤（出典）\|GEN-RAW-040]] | Ephemeral-AI-Labによる並列コーディングエージェント用OSS基盤(Rust・MIT)。1つの共有サンドボックス内で各エー… |
| `GEN-OPS-016` | [[GEN-OPS-016_herdr+agmsgでintent-cli開発 スレッド分離オーケストレーション\|herdr+agmsgでintent-cli開発 スレッド分離オーケストレーション]] | summary | active | [[GEN-RAW-063_herdr+agmsgでintent-cli開発 オーケストレーション実例（出典）\|GEN-RAW-063]] | @tomohisaによるherdr+agmsgでのintent-cli自身の開発実例。Claudeデスクトップアプリ内の設計スレッド(… |
| `GEN-OPS-017` | [[GEN-OPS-017_herdrを使いこなす エージェント連携と自作プラグイン\|herdrを使いこなす エージェント連携と自作プラグイン]] | summary | active | [[GEN-RAW-070_herdrを使いこなす 複数AIエージェント連携と自作プラグイン（出典）\|GEN-RAW-070]] | techscoreによるherdr網羅的チュートリアル(v0.7.5)。サーバー常駐型ターミナルworkspace管理。エージェント状… |

## 他機能からの横断参照（`secondary_domains: [OPS]`・14件）

| 図番 | 主機能 | タイトル | 要旨 |
|---|---|---|---|
| `GEN-AGT-021` | `AGT` | [[GEN-AGT-021_マージゲート4シグナル 信頼スコアの罠とレーン分離\|マージゲート4シグナル 信頼スコアの罠とレーン分離]] | @hanakoxbtによるマージゲート設計。4シグナル(決定論的チェック/評価の軌跡/リバート履歴/信頼スコア)のうちエージェントが影… |
| `GEN-AGT-022` | `AGT` | [[GEN-AGT-022_自己改善型AIトレード機械 6段階ループと未解決の6番目\|自己改善型AIトレード機械 6段階ループと未解決の6番目]] | @antpalkinによる自己改善型AIトレードエージェント分析。quant deskの6段階ループ(Research→Code→Ba… |
| `GEN-CCD-001` | `CCD` | [[GEN-CCD-001_intent-system 意図駆動開発のオーケストレーションCLI\|intent-system 意図駆動開発のオーケストレーションCLI]] | GitHub上でAIエージェントの作業を状態管理するCLIツール v0.6.0の要約 |
| `GEN-CCD-007` | `CCD` | [[GEN-CCD-007_intent-cliでHerdr開発 止まらないオーケストレーション\|intent-cliでHerdr開発 止まらないオーケストレーション]] | @tomohisaによるintent-cli運用改善記。4スレッド(設計/オケストレーション/実装/レビュー)協調で「誰がturnを起… |
| `GEN-CCD-022` | `CCD` | [[GEN-CCD-022_Claude Managed Agents進化 トークンから本番エージェントへ\|Claude Managed Agents進化 トークンから本番エージェントへ]] | Anthropic製品エンジニア。**3段階進化**: Message AI(トークン出入力)→Agent SDK(ループ/コンテキス… |
| `GEN-CCD-026` | `CCD` | [[GEN-CCD-026_Claudeはorchestrator専念 hook強制の分業\|Claudeはorchestrator専念 hook強制の分業]] | @cursorversによる個人開発のClaude運用。Claude(高価)はorchestrator専念(要件対話/タスク振り分け/… |
| `GEN-LLM-018` | `LLM` | [[GEN-LLM-018_Mastra Trace Intelligence\|Mastra Trace Intelligence]] | エージェントのトレースをUMAP+HDBSCANで自動クラスタリングし、goal/behavior/sentiment/outcome… |
| `GEN-ENG-001` | `ENG` | [[GEN-ENG-001_MIXI新卒技術研修セキュリティ研修まとめ\|MIXI新卒技術研修セキュリティ研修まとめ]] | CIAトライアド、アタックサーフェス別対策、セキュアな開発作法をまとめた新卒研修資料の要約 |
| `GEN-ENG-003` | `ENG` | [[GEN-ENG-003_段取り八分とリスク・備えの3段階\|段取り八分とリスク・備えの3段階]] | pokamaru3(@pokamaru3)による生産技術のリスクマネジメント作法。段取り八分を土台に不確実性を事前に分かる/推定できる… |
| `GEN-ENG-004` | `ENG` | [[GEN-ENG-004_要件定義 基本設計 詳細設計の流れ\|要件定義 基本設計 詳細設計の流れ]] | nyanchu(Zenn・ラクスAC2023)によるソフトウェア開発プロセスの体系復習。要件定義(What・ビジネス)／基本設計(Ho… |
| `GEN-ENG-005` | `ENG` | [[GEN-ENG-005_リモートワーカーとしての振る舞い\|リモートワーカーとしての振る舞い]] | sat(satoru-takeuchi・はてなブログ)による10年フルリモートの実務知見。リモートは難易度がオフィスより高い(コミュニ… |
| `GEN-PRJ-002` | `PRJ` | [[GEN-PRJ-002_ccc-forgejo-actions自動配備\|ccc-forgejo-actions自動配備]] | ccc — Forgejo Actions自動配備（Redmine #428） |
| `GEN-PRJ-002-S1` | `PRJ` | [[GEN-PRJ-002-S1_ccc-forgejo-actions自動配備 進捗レポート\|ccc-forgejo-actions自動配備 進捗レポート]] | ccc Forgejo Actions自動配備（#428）進捗・問題点（NotebookLM投入用） |
| `GEN-PRJ-003` | `PRJ` | [[GEN-PRJ-003_ccc関連事例調査 ボルト内の同じアプローチ\|ccc関連事例調査 ボルト内の同じアプローチ]] | ccc関連事例調査 — ボルト内の同型マルチエージェント事例横断分析 |

## 未要約出典キュー（`raw-pending`・5件）

| 出典図番 | タイトル | 備考 |
|---|---|---|
| `GEN-RAW-097` | [[GEN-RAW-097_AI協業の発注の型 HITL実務（出典）\|AI協業の発注の型 HITL実務（出典）]] | 未要約・重複候補: GEN-RAW-042（GEN-OPS-003）と同一Qiita URL |
| `GEN-RAW-135` | [[GEN-RAW-135_AIからのGUI画面操作にCua Driverを勧める理由（出典）\|AIからのGUI画面操作にCua Driverを勧める理由（出典）]] | 新規クリップ クイック登録（未要約・暫定:OPS） |
| `GEN-RAW-137` | [[GEN-RAW-137_Orca Bots 常駐パーソナルエージェントの構成紹介（出典）\|Orca Bots 常駐パーソナルエージェントの構成紹介（出典）]] | 新規クリップ クイック登録（未要約・暫定:OPS） |
| `GEN-RAW-138` | [[GEN-RAW-138_AIエージェント開発環境 Orca ADE の機能紹介（出典）\|AIエージェント開発環境 Orca ADE の機能紹介（出典）]] | 新規クリップ クイック登録（未要約・暫定:OPS） |
| `GEN-RAW-139` | [[GEN-RAW-139_Google AI Pro 無料米国クラウドPC Debian 12活用（出典）\|Google AI Pro 無料米国クラウドPC Debian 12活用（出典）]] | 新規クリップ クイック登録（未要約・暫定:OPS） |

---
← [[00_図番管理台帳]] へ戻る
