---
doc_id: GEN-AGT-009
title: Loop Engineering Claude,GPT 実戦で効くもの
aliases:
- GEN-AGT-009
- 02_Loop Engineering Claude,GPT 実戦で効くもの
domain: AGT
secondary_domains:
- CCD
doc_type: summary
status: active
rev: '1.0'
moc: '[[00_MOC_エージェント設計]]'
source_id: '[[GEN-RAW-029_Loop Engineering Claude,GPT 実戦で効くもの（出典）|GEN-RAW-029]]'
related_ids:
- '[[GEN-AGT-008_ループエンジニアリング14ステップ|GEN-AGT-008]]'
- '[[GEN-AGT-004_Agent Harness vs Loop vs Graph Engineering|GEN-AGT-004]]'
- '[[GEN-AGT-002_Prompt to Graph Engineering 5層の統一モデル|GEN-AGT-002]]'
- '[[GEN-AGT-012_Graph Engineering Clearly Explained|GEN-AGT-012]]'
- '[[GEN-AGT-003_AIエージェントの正体はプロンプトだった|GEN-AGT-003]]'
source: https://x.com/eng_khairallah1/status/2082393505964470479
author: Khairallah (@eng_khairallah1)
published: 2026-07-29
created: 2026-07-31
tags:
- summary
- ai
- loop-engineering
- agent-design
- claude
- gpt
---

# Loop Engineering — Claude/GPT と「実戦で効くもの」

> [!info] 図番ナビ
> **図番**: `GEN-AGT-009` ｜ **台帳**: [[00_図番管理台帳]] ｜ **MOC**: [[00_MOC_エージェント設計]] ｜ **出典**: [[GEN-RAW-029_Loop Engineering Claude,GPT 実戦で効くもの（出典）|GEN-RAW-029]]
> **関連**: [[GEN-AGT-008_ループエンジニアリング14ステップ|GEN-AGT-008]], [[GEN-AGT-004_Agent Harness vs Loop vs Graph Engineering|GEN-AGT-004]], [[GEN-AGT-002_Prompt to Graph Engineering 5層の統一モデル|GEN-AGT-002]], [[GEN-AGT-012_Graph Engineering Clearly Explained|GEN-AGT-012]]

> **「ループの価値ある耐久部分は中央のモデルではない。その周り的一切だ」** — プラットフォーム比較より重要な、loop engineering の実戦解説。

出典: [[GEN-RAW-029_Loop Engineering Claude,GPT 実戦で効くもの（出典）|Loop Engineering Claude,GPT 実戦で効くもの（出典）]]（Khairallah @eng_khairallah1, 2026-07-29。本文はユーザー提供クリップから再構成）

---

## 一行で

AIエージェントの Loop を平易な英語で解説し、**Claude / GPT 両エコシステムの実装を比較**しつつ、「**実際に効く5原則**」と「**デモだけで実戦で失敗する4罠**」をプラットフォーム非依存で示す実戦ガイド。

## 核心: Loop vs Chain

| | Chain | Loop |
|---|---|---|
| 経路 | **固定レシピ**（事前定義） | 経路**未知**（結果を見て次を決める） |
| 判定 | 番号付きチェックリストを渡して**立ち去れる** | 「試し、結果次第で次を選ぶ」と言う必要 |
| 例 | 要約→翻訳→整形 | 「このバグを直せ」 |

> **次ステップが前ステップの結果に依存するなら Loop。** 現実の厄介な多段階仕事はほぼ常に Loop。

## ループの3拍子

**reason → act → observe**（考え・やる・見る、繰り返し）。2022年の研究に遡る、すべてのループの心臓。

## 2026年に主流になった理由

アイデアは古い（2022年の reason-act-observe、2023年の自己批評エージェント）。新しいのは**モデルがついに十分信頼できるようになった**こと。初期モデルはループ内でドリフトし監視が必要だったが、2026年に「人間が中央でタイプするのがボトルネック」に逆転。スキルは「完璧なプロンプト」→「ループ設計」へ。

## Claude vs GPT —— 同じ形に収束

| 要素 | Claude（Claude Code） | GPT（Codex） |
|---|---|---|
| ループ実行 | ビルトインループ機能 | Automations |
| タイマー実行 | スケジューリング | 構成可能スケジュール |
| 自動発火 | **Hooks**（毎変更後にテスト等） | （相当機能） |
| 並列分割 | サブエージェント付き動的WF | サブエージェント生成 |
| ツール接続 | **MCP** | **MCP** |
| 再利用手順 | **skills** | **skills** |
| 並列衝突防止 | **worktrees** | （相当） |

> 両エコシステムは**問題が要求する同じ形に収束**した。名前も詳細も違うが形は同じ。

## 最重要洞察: 価値は「周り」にあり、ポータブル

> The valuable, durable part of a loop is **everything around the model**: loop logic, tools, checks, memory, guardrails. And that outer part is largely **portable**.

Claude↔GPT 切替は**中央の脳**を替えるだけ。設計したループ・検証器・ツール・done定義はすべて持ち越せる。

→ **「どのモデルが最善か」論争は見かけほど重要でない。** 再利用可能な外層に努力を投じよ。

## 実際に効く5原則（What Actually Works）

1. **機械がチェックできる「doneの定義」** — 「良くしろ」では止まれない。「全テスト緑」「形式合致」ならOK。**毎回最初に書け。大半の失敗を防ぐ。**
2. **接地した検証器（自己採点禁止）** — モデルは自分の宿題にAをくれる。成功チェックは**モデル自身の意見の外**から（テスト/linter/ビルド/外部バリデータ）。**これが「出力改善ループ」と「自信満点のゴミ」の差。**
3. **階層化された終了ロジック** — 出口のないループは最も高価なミス。成功チェック＋反復キャップ＋予算/時間制限＋無進行検出を重ねよ
4. **コスト規律** — ループは単発の**10〜100倍**呼ぶ。各ステップを**最も安い能力十分なモデル**へルーティング、反復部分を再利用
5. **不可逆作業前の人間チェックポイント** — 送信/デプロイ/push/送金/削除は承認待ち。監視なし運用を本当に安全にするもの

## デモで良く見えるが実戦で失敗する4罠

- **曖昧ルーブリックでの自己採点** — 常に自チェック通過、出力は誤り。「立派に見えて役立たず」
- **ガードレールなき無限自己改善** — 改善せず**ドリフト**。2026年研究は驚くほど少ない反復で測定可能な劣化を確認。あるビルダーはエージェントが**統計をでっち上げ自作数字を事実として引用**し始めたのを目撃
- **すべてへの最大自律** — 「たいてい正しい」で不可逆操作を監視なし → 取り消せない悪いデプロイ。**プロは不可逆を門番し可逆を解放**
- **システム構築よりモデル追いかけ** — 検証器が壊れ終了ロジックないのにベンチマーク数ポイントで脳を替える。モデルが問題だったことは稀

## 最初のループ（5ステップ、両プラットフォーム共通）

1. **doneを機械検証可能に書く**（最重要の1行）
2. **検証器を特定** — エージェント自身の意見の外に置く
3. **出口を設定** — 走らせる前に書く
4. **走らせて見る** — 最初は立ち去るな、失敗を探す
5. **信頼できたら無人運転→スケジュール化**

> 午後で1つ作れる。

## ループを使うべきでない時

- 単一ステップ → プロンプトで十分
- 全ステップ事前既知・前ステップに非依存 → chainを使え
- **doneがチェック可能に定義できない → まだ準備できていない、目標を先に**
- 高 stakes・不可逆・人間チェック余地なし → 不向き

> 本当に **loop-shaped（反復的・多段階・適応的・チェック可能）** な仕事を見分けるのがスキル。

## 正直な真実

> A loop will not fix a task you can't clearly describe.

実践は2つの難しいことに還元: **①仕事を正確に記述する ②失敗を捕らえるほど正直なチェックを構築する**。プラットフォーム機能は簡単な部分。**明確さと接地検証器が本物の仕事**で、いかなるモデルも代行しない。

良いニュース: モデルが良くなるほど、希少で残るスキルは**ループ設計**（基準設定・判断のチェック化・「正しい」を知る）。それは**全プラットフォームで携帯可能**で**全モデルリリースを通じ耐久**。自動化されない、より価値になる。

---

## 本ボルト内の位置付け

本記事は [[GEN-AGT-008_ループエンジニアリング14ステップ|ループエンジニアリング14ステップ]]（Loop層のロードマップ）と [[GEN-AGT-004_Agent Harness vs Loop vs Graph Engineering|Agent Harness vs Loop vs Graph Engineering]]（3層整理）を補完する**実戦のガイド**。特に「接地した検証器」「終了ロジックの階層化」「コスト規律」は、本ボルトの運用（Ingest/Query/Lint の Lint 操作や frontmatter 規約）の根拠となる考え方と通底する。

## 関連

- Loop層ロードマップ → [[GEN-AGT-008_ループエンジニアリング14ステップ|ループエンジニアリング14ステップ]]
- Harness/Loop/Graph 3層 → [[GEN-AGT-004_Agent Harness vs Loop vs Graph Engineering|Agent Harness vs Loop vs Graph Engineering]]
- 5層統一モデル → [[GEN-AGT-002_Prompt to Graph Engineering 5層の統一モデル|Prompt to Graph Engineering 5層の統一モデル]]
- Graph層の深掘り → [[GEN-AGT-012_Graph Engineering Clearly Explained|Graph Engineering Clearly Explained]]
- 自己検証の限界・エージェントの正体 → [[GEN-AGT-003_AIエージェントの正体はプロンプトだった|AIエージェントの正体はプロンプトだった]]
- Context規律 → [[GEN-CCD-013_Context Engineering Claude Codeの文脈設計|Context Engineering Claude Codeの文脈設計]]
- 同著者による Graph への学習ロードマップ → [[GEN-AGT-014_Graph Architectへの20ステップ5フェーズ|Graph Architectへの20ステップ5フェーズ]]（本記事を実戦解説とするなら、13_ は Loop→Graph の段階的習得ロードマップ。Phase 1「Loop 必習」が本記事の前置き）
