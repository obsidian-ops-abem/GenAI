---
doc_id: GEN-CCD-000
title: "00_MOC_ClaudeCode・開発実践"
aliases:
  - "GEN-CCD-000"
domain: CCD
doc_type: moc
status: active
rev: "1.0"
created: 2026-12-26
updated: 2026-12-26
tags:
  - moc
  - domain-ccd
---

# 00_MOC_ClaudeCode・開発実践（`CCD`）

> [!info] 図番ナビ
> **図番**: `GEN-CCD-000` ｜ **台帳**: [[00_図番管理台帳]] ｜ **フォルダ**: `20_ClaudeCode・開発実践/` ｜ **所管件数**: 27件

**領域概要**: Claude Code構造・AGENTS.md/SKILL.md/MCP・ワークフロー・Spec駆動・モデル運用

## 推奨読み順

[[GEN-CCD-011_Claudeは多層実行エンジン Chatでない|GEN-CCD-011]]（5層全体）→ [[GEN-CCD-012_Claude Codeの6層アーキテクチャ ダムループ|GEN-CCD-012]]（内部構造）→ [[GEN-CCD-021_Claude Code神設定入門 AGENTS.mdと検査の仕組み|GEN-CCD-021]]（実設定）→ [[GEN-CCD-004_Stop Vibe Coding Spec駆動開発の5ブロック|GEN-CCD-004]]（Spec駆動）→ [[GEN-CCD-016_SKILL.md入門 新人研修マニュアル|GEN-CCD-016]]（スキル）→ [[GEN-CCD-026_Claudeはorchestrator専念 hook強制の分業|GEN-CCD-026]]（分業）

## 所属ノート一覧（27件）

| 図番 | タイトル | 種別 | 状態 | 出典 | 要旨 |
|---|---|---|---|---|---|
| `GEN-CCD-001` | [[GEN-CCD-001_intent-system 意図駆動開発のオーケストレーションCLI\|intent-system 意図駆動開発のオーケストレーションCLI]] | summary | active (未読) | [[GEN-RAW-013_intent-system v0.6.0（出典）\|GEN-RAW-013]] | GitHub上でAIエージェントの作業を状態管理するCLIツール v0.6.0の要約 |
| `GEN-CCD-002` | [[GEN-CCD-002_Claude Code 計画と実行を分けるワークフロー\|Claude Code 計画と実行を分けるワークフロー]] | summary | active (未読) | [[GEN-RAW-018_Claude Code 計画と実行を分けるワークフロー（出典）\|GEN-RAW-018]] | Claude Codeで「計画」と「実行」を分離して手戻りを減らす実践ワークフローの要約 |
| `GEN-CCD-003` | [[GEN-CCD-003_Claude Code 8時間を1時間にする10の方法\|Claude Code 8時間を1時間にする10の方法]] | summary | active (未読) | [[GEN-RAW-019_Claude Code 8時間を1時間にする10の方法（出典）\|GEN-RAW-019]] | CLAUDE.md/サブエージェント/planモード/MCP等で8時間作業を1時間に圧縮した10のTips集の要約 |
| `GEN-CCD-004` | [[GEN-CCD-004_Stop Vibe Coding Spec駆動開発の5ブロック\|Stop Vibe Coding Spec駆動開発の5ブロック]] | summary | active | [[GEN-RAW-128_Stop Vibe Coding spec-driven development（出典）\|GEN-RAW-128]] | Jey(@0xJeyx)によるspec-driven development実践ガイド。AI出力を予測可能にするのはプロンプトでなくs… |
| `GEN-CCD-005` | [[GEN-CCD-005_claude-code-prompt-improver 送信瞬間に前提を補完\|claude-code-prompt-improver 送信瞬間に前提を補完]] | summary | active | [[GEN-RAW-069_claude-code-prompt-improver 曖昧指示を送信瞬間に補完（出典）\|GEN-RAW-069]] | @opensourcelab9紹介/severity1作成のOSS(★1831・MIT・Python)。Claude Codeへの曖昧… |
| `GEN-CCD-006` | [[GEN-CCD-006_Boris実践Tips Claude Code使い始めからSDK並列まで\|Boris実践Tips Claude Code使い始めからSDK並列まで]] | summary | active | [[GEN-RAW-123_Boris実践Tips Claude Code使い始めからSDK並列まで（出典）\|GEN-RAW-123]] | Boris Cherny(Claude Code作成者)による実践tips。**始まりは常にコードベースQ&A**(Anthropic… |
| `GEN-CCD-007` | [[GEN-CCD-007_intent-cliでHerdr開発 止まらないオーケストレーション\|intent-cliでHerdr開発 止まらないオーケストレーション]] | summary | active | [[GEN-RAW-071_intent-cliでHerdr開発 止まらないオーケストレーション（出典）\|GEN-RAW-071]], [[GEN-RAW-078_intent-cli v0.9.1 グローバル名前空間の罠と修正（出典）\|GEN-RAW-078]] | @tomohisaによるintent-cli運用改善記。4スレッド(設計/オケストレーション/実装/レビュー)協調で「誰がturnを起… |
| `GEN-CCD-008` | [[GEN-CCD-008_Agent Skillsを作る完全プロンプト\|Agent Skillsを作る完全プロンプト]] | summary | active (未読) | [[GEN-RAW-002_Agent Skillsを作る完全プロンプト（出典）\|GEN-RAW-002]] | AI自身に逆質問させてSKILL.mdを書かせる対話型プロンプトと、Skill運用の作法をまとめた35万PV超のガイドの要約 |
| `GEN-CCD-009` | [[GEN-CCD-009_Claude Code開発者ボリス推奨 MCPサーバー8選\|Claude Code開発者ボリス推奨 MCPサーバー8選]] | summary | active (未読) | [[GEN-RAW-004_Claude Code開発者ボリス推奨 MCPサーバー8選（出典）\|GEN-RAW-004]] | Boris Chernyの3原則を軸に、Context7/Playwright/Figma等の公式MCPサーバー8選を紹介する記事の要約 |
| `GEN-CCD-010` | [[GEN-CCD-010_Learn Claude Code ハーネスエンジニアリング学習\|Learn Claude Code ハーネスエンジニアリング学習]] | summary | active | [[GEN-RAW-050_Learn Claude Code ハーネスエンジニアリング学習（出典）\|GEN-RAW-050]] | DanKornas(@DanKornas)紹介/shareAI-lab作成のOSS(MIT)。"Bash is all you nee… |
| `GEN-CCD-011` | [[GEN-CCD-011_Claudeは多層実行エンジン Chatでない\|Claudeは多層実行エンジン Chatでない]] | summary | active | [[GEN-RAW-052_Claudeは多層実行エンジン Chatでない（出典）\|GEN-RAW-052]] | HeyAnjula(@HeyAnjula)によるClaude 5層(Chat/Code/MCP/Skills/CLAUDE.md)の整… |
| `GEN-CCD-012` | [[GEN-CCD-012_Claude Codeの6層アーキテクチャ ダムループ\|Claude Codeの6層アーキテクチャ ダムループ]] | summary | active | [[GEN-RAW-058_Claude Code 6層アーキテクチャ（出典）\|GEN-RAW-058]] | DailyDoseOfDS(@DailyDoseOfDS_)/Avi Chawla(@_avichawla)によるClaude Cod… |
| `GEN-CCD-013` | [[GEN-CCD-013_Context Engineering Claude Codeの文脈設計\|Context Engineering Claude Codeの文脈設計]] | summary | active (未読) | [[GEN-RAW-022_Context Engineering Claude Codeの文脈設計（出典）\|GEN-RAW-022]] | 発話前の約7,850トークンを設計対象とし、削除優先・段階的開示・サブエージェント委譲で窓を保つ規律（/context・4失敗モード・… |
| `GEN-CCD-014` | [[GEN-CCD-014_Boris Cherny 講演 Claude Codeハーネスとproduct overhang\|Boris Cherny 講演 Claude Codeハーネスとproduct overhang]] | summary | active | [[GEN-RAW-061_Boris Cherny 講演 Claude Codeハーネス設計とproduct overhang（出典）\|GEN-RAW-061]] | Boris Cherny(@chaobon・Claude Codeリード)講演。モデル毎にシステムプロンプト80%削除・ハーネス一から… |
| `GEN-CCD-015` | [[GEN-CCD-015_AIフレンドリーなCLIを開発するテクニック\|AIフレンドリーなCLIを開発するテクニック]] | summary | active | [[GEN-RAW-055_AIフレンドリーなCLIを開発するテクニック（出典）\|GEN-RAW-055]] | shunsuke_suzuki(Zenn)によるOSS CLIをAIが扱いやすくする設計論。AIは知られたOSSでないと知識を持たず・… |
| `GEN-CCD-016` | [[GEN-CCD-016_SKILL.md入門 新人研修マニュアル\|SKILL.md入門 新人研修マニュアル]] | summary | active | [[GEN-RAW-086_SKILL.md入門 新人研修マニュアル（出典）\|GEN-RAW-086]] | @futatabi_rojodeによるSKILL.md初心者向け解説(日本語)。SKILL.mdは「新人に渡す引き継ぎマニュアル」・プ… |
| `GEN-CCD-017` | [[GEN-CCD-017_Memory Engineering 最も見過ごされる層\|Memory Engineering 最も見過ごされる層]] | summary | active | [[GEN-RAW-090_Memory Engineering 最も見過ごされる層（出典）\|GEN-RAW-090]] | @beamnxwによるMemory Engineeringの重要性提起。Context engineering(今モデルが見るもの)v… |
| `GEN-CCD-018` | [[GEN-CCD-018_Thoric講演 Fableフィールドガイド unhobblingとunknowns\|Thoric講演 Fableフィールドガイド unhobblingとunknowns]] | summary | active | [[GEN-RAW-091_Thoric講演 Fableフィールドガイド unhobblingとunknowns（出典）\|GEN-RAW-091]] | Thoric(Dropac on Claude Code @ Anthropic)講演。Fableロールアウト同期。「モデルは設計でな… |
| `GEN-CCD-019` | [[GEN-CCD-019_Lmas講演 Context EngineeringとMemory Systemsの祭具\|Lmas講演 Context EngineeringとMemory Systemsの祭具]] | summary | active | [[GEN-RAW-092_Lmas講演 Context EngineeringとMemory Systemsの祭具（出典）\|GEN-RAW-092]] | Lmas(Anthropic Applied AI・startup/founder向け)講演。「知性はcontextで乗算される」・c… |
| `GEN-CCD-020` | [[GEN-CCD-020_Thoric講義2 ビデオ編集case studyとunknown unknowns\|Thoric講義2 ビデオ編集case studyとunknown unknowns]] | summary | active | [[GEN-RAW-093_Thoric講義2 ビデオ編集case studyとunknown unknowns（出典）\|GEN-RAW-093]] | Thoric(Claude Codeチーム)小規模イベント講演・Thoric講演 Fableフィールドガイド unhobblingとu… |
| `GEN-CCD-021` | [[GEN-CCD-021_Claude Code神設定入門 AGENTS.mdと検査の仕組み\|Claude Code神設定入門 AGENTS.mdと検査の仕組み]] | summary | active | [[GEN-RAW-118_Claude Code神設定入門 AGENTS.mdと検査の仕組み（出典）\|GEN-RAW-118]] | @MakeAI_CEOによる日本語セットアップガイド(2026-10-03)。海外3原則(**約100行の入口+詳細資料**[Open… |
| `GEN-CCD-022` | [[GEN-CCD-022_Claude Managed Agents進化 トークンから本番エージェントへ\|Claude Managed Agents進化 トークンから本番エージェントへ]] | summary | active | [[GEN-RAW-122_Claude Managed Agents進化 トークンから本番エージェントへ（出典）\|GEN-RAW-122]] | Anthropic製品エンジニア。**3段階進化**: Message AI(トークン出入力)→Agent SDK(ループ/コンテキス… |
| `GEN-CCD-023` | [[GEN-CCD-023_知識グラフメモリをOpus5で安く運用する\|知識グラフメモリをOpus5で安く運用する]] | summary | active (未読) | [[GEN-RAW-007_How to Do Graph Engineering With Opus 5（出典）\|GEN-RAW-007]] | 時系列知識グラフの取り込みコストをOpus5のキャッシュ/バッチで下げる手法の要約 |
| `GEN-CCD-024` | [[GEN-CCD-024_1チャットをエージェントチームへ Opus5 12ステップ\|1チャットをエージェントチームへ Opus5 12ステップ]] | summary | active | [[GEN-RAW-030_1チャットをエージェントチームへ Opus5 12ステップ（出典）\|GEN-RAW-030]] | Rody(@0x_rody)によるClaude Codeサブエージェントのチーム化12ステップ。最初のワーカーから3階層ツリーまで、モ… |
| `GEN-CCD-025` | [[GEN-CCD-025_CLINEに全部賭けろ コーディングエージェント時代のプログラマ\|CLINEに全部賭けろ コーディングエージェント時代のプログラマ]] | summary | active | [[GEN-RAW-124_CLINEに全部賭けろ（出典）\|GEN-RAW-124]] | mizchi(@mizchi)によるCline宣言的エッセイ(2025-02)。暴走列車のような強い実行権限+圧倒的試行錯誤速度が魔法… |
| `GEN-CCD-026` | [[GEN-CCD-026_Claudeはorchestrator専念 hook強制の分業\|Claudeはorchestrator専念 hook強制の分業]] | summary | active | [[GEN-RAW-062_Claudeはorchestrator専念 hook強制の分業（出典）\|GEN-RAW-062]] | @cursorversによる個人開発のClaude運用。Claude(高価)はorchestrator専念(要件対話/タスク振り分け/… |
| `GEN-CCD-027` | [[GEN-CCD-027_Claude Codeのmodelの仕様 セッション別固定とs決定\|Claude Codeのmodelの仕様 セッション別固定とs決定]] | summary | active | [[GEN-RAW-109_Claude Codeのmodelの仕様 セッション別固定とs決定（出典）\|GEN-RAW-109]] | @oikon48共有。通常の`/model`選択は「以後新規起動するセッションの既定モデル」を変える(既存セッションへの即時影響ではな… |

## 他機能からの横断参照（`secondary_domains: [CCD]`・19件）

| 図番 | 主機能 | タイトル | 要旨 |
|---|---|---|---|
| `GEN-AGT-009` | `AGT` | [[GEN-AGT-009_Loop Engineering Claude,GPT 実戦で効くもの\|Loop Engineering Claude,GPT 実戦で効くもの]] | Khairallah(@eng_khairallah1)によるloop engineering実戦解説。Loop vs Chainの判… |
| `GEN-AGT-013` | `AGT` | [[GEN-AGT-013_Graph Engineering with Claude 14-Step roadmap\|Graph Engineering with Claude 14-Step roadmap]] | 0xCodez(@0xCodez)によるGraph版14ステップ完全コース。ループエンジニアリング14ステップ(Loop版)の対。直線… |
| `GEN-AGT-019` | `AGT` | [[GEN-AGT-019_Graph of Loops Claude Code完全システム10リポジトリ\|Graph of Loops Claude Code完全システム10リポジトリ]] | Granite0x(@Granite0x)によるGraph+Loop二層統合の実践ガイド。Graph(G1-G4)とLoop(L1-L… |
| `GEN-OPS-007` | `OPS` | [[GEN-OPS-007_Boris対談 Anthropic内部Claude運用とエージェント設計\|Boris対談 Anthropic内部Claude運用とエージェント設計]] | Boris(Anthropic)×Mark(AMD CEO)対談(文字起こし)。Claude Code誕生(モデル自体がソフトウェア・… |
| `GEN-OPS-008` | `OPS` | [[GEN-OPS-008_Claudeを会社にする 42スキルの組織図\|Claudeを会社にする 42スキルの組織図]] | @seeconvmによるClaudeを42スキルで本物の組織図のように構造化(開発者/デザイナー/マーケティング/ソーシャル/財務/中… |
| `GEN-OPS-010` | `OPS` | [[GEN-OPS-010_Claude Code共同製作者 Light Cone対談\|Claude Code共同製作者 Light Cone対談]] | Light Cone(YCポッドキャスト)がClaude Code共同製作者を迎えた回。誕生秘話(Anthropic Labs・2日プ… |
| `GEN-OPS-014` | `OPS` | [[GEN-OPS-014_スマホからPCのcodexとccをリモート操作\|スマホからPCのcodexとccをリモート操作]] | Bysir(@hi_bysir)によるスマホ→PCリモート操作ハック。Herdr(ターミナルマルチプレクサ+Agent First)+… |
| `GEN-OPS-016` | `OPS` | [[GEN-OPS-016_herdr+agmsgでintent-cli開発 スレッド分離オーケストレーション\|herdr+agmsgでintent-cli開発 スレッド分離オーケストレーション]] | @tomohisaによるherdr+agmsgでのintent-cli自身の開発実例。Claudeデスクトップアプリ内の設計スレッド(… |
| `GEN-DEV-001` | `DEV` | [[GEN-DEV-001_agent-skill-creator ワークフローをAIスキル化\|agent-skill-creator ワークフローをAIスキル化]] | trendtech33566(@trendtech33566)紹介/FrancyJGLisboa作成のOSS(⭐約2千)。自然文の作業… |
| `GEN-DEV-005` | `DEV` | [[GEN-DEV-005_openai codex-plugin-cc Claude CodeからCodexへ委譲\|openai codex-plugin-cc Claude CodeからCodexへ委譲]] | OpenAI公式プラグイン。Claude Code内からCodexを呼び出し/codex:review(読取専用)・/codex:ad… |
| `GEN-LLM-021` | `LLM` | [[GEN-LLM-021_オントロジーでClaude性能向上 知識グラフの実測\|オントロジーでClaude性能向上 知識グラフの実測]] | @claudecode_labによる知識グラフ(オントロジー)実測編。同じ作業をグラフあり/なしで比較:コスト26%減・応答29%短縮… |
| `GEN-JEV-005` | `JEV` | [[GEN-JEV-005_Claude Code×Jev コンテキスト91%節約\|Claude Code×Jev コンテキスト91%節約]] | @yama_threadsによるJevコンパクション利用の日本語ハウツー。「要約」(生成・1分・欠落リスク)と「選別」(判断・1秒・関… |
| `GEN-PKM-001` | `PKM` | [[GEN-PKM-001_Claude Code 超初心者ボルション道場\|Claude Code 超初心者ボルション道場]] | インストール〜CLAUDE.md・最初のタスクまで、Claude Code×Obsidianを今日から動かす初心者向けチュートリアルの… |
| `GEN-PKM-002` | `PKM` | [[GEN-PKM-002_Claude Code×Obsidianで第二の脳を作る 2000時間の設計ルール\|Claude Code×Obsidianで第二の脳を作る 2000時間の設計ルール]] | Claude Codeアカデミア(2000時間運用)による実践版。5分セットアップ・CLAUDE.md設計5要素・6運用パターン・7設… |
| `GEN-PKM-003` | `PKM` | [[GEN-PKM-003_Obsidianのおすすめ機能と選ぶ理由\|Obsidianのおすすめ機能と選ぶ理由]] | shotovim(@shotovim)によるObsidianおすすめ機能ランキング(Git連携/内部リンク/Web Clipper/B… |
| `GEN-PKM-004` | `PKM` | [[GEN-PKM-004_カーパシーのObsidian活用術 30分で第二の脳\|カーパシーのObsidian活用術 30分で第二の脳]] | lucky_note_lab(@lucky_note_lab)による非エンジニア向け30分構築チュートリアル。KarpathyのLLM… |
| `GEN-PKM-005` | `PKM` | [[GEN-PKM-005_ULTIMATE SECOND BRAIN 第二の脳の新しい失敗モード\|ULTIMATE SECOND BRAIN 第二の脳の新しい失敗モード]] | Miraqle(@0xMiraqle)による第二の脳統合ガイド。前の脳は「あなたがエンジンだったから」死んだ。2026年は人間が捕捉・… |
| `GEN-PKM-006` | `PKM` | [[GEN-PKM-006_20ドルSecond Brain Claudeでアシスタント置換\|20ドルSecond Brain Claudeでアシスタント置換]] | @imryvenによる月2000ドルアシスタントを20ドルClaude+第二の脳で置換。raw/wiki/outputの3フォルダ+C… |
| `GEN-PRJ-003` | `PRJ` | [[GEN-PRJ-003_ccc関連事例調査 ボルト内の同じアプローチ\|ccc関連事例調査 ボルト内の同じアプローチ]] | ccc関連事例調査 — ボルト内の同型マルチエージェント事例横断分析 |

## 未要約出典キュー（`raw-pending`・7件）

| 出典図番 | タイトル | 備考 |
|---|---|---|
| `GEN-RAW-102` | [[GEN-RAW-102_superpowers Agentic Skills Framework（出典）\|superpowers Agentic Skills Framework（出典）]] | 未要約: obra/superpowers Agentic Skills Framework |
| `GEN-RAW-103` | [[GEN-RAW-103_opc-skills ソロプレナー向けAgent Skills（出典）\|opc-skills ソロプレナー向けAgent Skills（出典）]] | 未要約: opc-skills ソロプレナー向けAgent Skills集 |
| `GEN-RAW-099` | [[GEN-RAW-099_intent-cli v0.6.2 クロスプロジェクト分離と検証済み生存（出典）\|intent-cli v0.6.2 クロスプロジェクト分離と検証済み生存（出典）]] | 未要約: intent-cli v0.6.2 クロスプロジェクト分離と検証済み生存 |
| `GEN-RAW-133` | [[GEN-RAW-133_IssueからPRまで任せるClaude Codeスキル棚卸し（出典）\|IssueからPRまで任せるClaude Codeスキル棚卸し（出典）]] | 新規クリップ クイック登録（未要約・暫定:CCD） |
| `GEN-RAW-136` | [[GEN-RAW-136_Opus 5.5 長期エージェントループの実質コスト1.26倍分析（出典）\|Opus 5.5 長期エージェントループの実質コスト1.26倍分析（出典）]] | 新規クリップ クイック登録（未要約・暫定:CCD） |
| `GEN-RAW-141` | [[GEN-RAW-141_pstackの重要6コマンド解説 形式検証と実行時検証（出典）\|pstackの重要6コマンド解説 形式検証と実行時検証（出典）]] | 新規クリップ クイック登録（未要約・暫定:CCD） |
| `GEN-RAW-142` | [[GEN-RAW-142_The Complete Guide to pstack Pt.1 検証駆動スキル集（出典）\|The Complete Guide to pstack Pt.1 検証駆動スキル集（出典）]] | 新規クリップ クイック登録（未要約・暫定:CCD） |

---
← [[00_図番管理台帳]] へ戻る
