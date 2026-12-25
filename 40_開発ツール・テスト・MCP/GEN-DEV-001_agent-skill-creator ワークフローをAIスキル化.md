---
doc_id: GEN-DEV-001
title: agent-skill-creator ワークフローをAIスキル化
aliases:
- GEN-DEV-001
- 01_agent-skill-creator ワークフローをAIスキル化
domain: DEV
secondary_domains:
- CCD
doc_type: summary
status: active
rev: '1.0'
moc: '[[00_MOC_開発ツール・テスト・MCP]]'
source_id: '[[GEN-RAW-047_agent-skill-creator ワークフローをAIスキル化（出典）|GEN-RAW-047]]'
related_ids:
- '[[GEN-CCD-008_Agent Skillsを作る完全プロンプト|GEN-CCD-008]]'
- '[[GEN-PKM-004_カーパシーのObsidian活用術 30分で第二の脳|GEN-PKM-004]]'
- '[[GEN-OPS-001_エージェントファクトリの作り方 ビルダーズガイド|GEN-OPS-001]]'
- '[[GEN-AGT-014_Graph Architectへの20ステップ5フェーズ|GEN-AGT-014]]'
- '[[GEN-ENG-001_MIXI新卒技術研修セキュリティ研修まとめ|GEN-ENG-001]]'
source: https://x.com/trendtech33566/status/2083319809023041621
author: trendtech33566 (@trendtech33566) / FrancyJGLisboa
repo: https://github.com/FrancyJGLisboa/agent-skill-creator
published: 2026-08-01
created: 2026-08-01
tags:
- summary
- tool
- agent-skill
- workflow
- oss
- skill
- security
- evals
---

# agent-skill-creator —— ワークフローを AI スキル化する OSS

> [!info] 図番ナビ
> **図番**: `GEN-DEV-001` ｜ **台帳**: [[00_図番管理台帳]] ｜ **MOC**: [[00_MOC_開発ツール・テスト・MCP]] ｜ **出典**: [[GEN-RAW-047_agent-skill-creator ワークフローをAIスキル化（出典）|GEN-RAW-047]]
> **関連**: [[GEN-CCD-008_Agent Skillsを作る完全プロンプト|GEN-CCD-008]], [[GEN-PKM-004_カーパシーのObsidian活用術 30分で第二の脳|GEN-PKM-004]], [[GEN-OPS-001_エージェントファクトリの作り方 ビルダーズガイド|GEN-OPS-001]], [[GEN-AGT-014_Graph Architectへの20ステップ5フェーズ|GEN-AGT-014]]

> **「『その作業、毎回同じことしてる』を AI スキル化できる」** — 自然文の作業フローを SKILL.md に変換し、1ファイルで17プラットフォーム対応・検証/セキュリティスキャン/evals 付きで生成する OSS。

出典: [[GEN-RAW-047_agent-skill-creator ワークフローをAIスキル化（出典）|agent-skill-creator ワークフローをAIスキル化（出典）]]（trendtech33566 @trendtech33566 / FrancyJGLisboa, 2026-08-01。本文はユーザー提供クリップのポストから再構成。※ポストは紹介のみで README 転記なし、詳細は言及から推定）

---

## 一行で

**自然文で書いた作業フローをそのまま AI エージェント用スキル（SKILL.md）に変換**する OSS（FrancyJGLisboa/agent-skill-creator、スター約2,000）。1つの SKILL.md で **17プラットフォーム対応**・**検証・セキュリティスキャン込み**・**evals 付き**（作って終わりでない）。定型作業の再利用化に特化。

## 解く問題

「その作業、毎回同じことしてる」—— 定型作業を AI に覚えさせたいが:

- スキル（SKILL.md）を**手書きするのは難しい**・何を書けばいいか分からない
- プラットフォームごとに**書き直しが面倒**（Claude Code・Codex・Cursor…）
- 作って**満足して終わり**（品質検証もセキュリティチェックもなし）

## 4つの特徴

| 特徴 | 内容 |
|---|---|
| **自然文→スキル化** | 自然文で書いた作業フローをそのまま SKILL.md に変換。プログラムでなく自然言語の手順書で OK |
| **17プラットフォーム対応** | 1つの SKILL.md で17の AI プラットフォーム/アシスタントに対応。書き直し不要で移植可能 |
| **検証・セキュリティスキャン込み** | スキル化と同時に検証とセキュリティスキャンを実行。安全なスキルを生成 |
| **evals 付き** | 評価セット付きで「作って終わり」にしない。継続的な品質改善が可能 |

> [!note] ポストが紹介のみのため詳細は推定
> ポストは OSS の紹介のみで README 本文の転記がない。上記4特徴はポストの箇条書き・description から再構成。正確な使い方・対応プラットフォーム一覧・evals の仕組み等は [GitHub リポジトリ](https://github.com/FrancyJGLisboa/agent-skill-creator) で要確認。

## ライセンス・状況

- GitHub: FrancyJGLisboa/agent-skill-creator
- スター（2026-08-01 ポスト時点）: 約2,000
- ※ライセンス表記はポストに未記載（リポジトリ要確認）

---

## 本ボルト内の位置付け

**Skill 作成のツール系**。本ボルトの Skill 運用ノート群を補完する実装ツール:

- [[GEN-CCD-008_Agent Skillsを作る完全プロンプト|Agent Skillsを作る完全プロンプト]]（@ai_ai_ailover 版・**対話型プロンプトで AI 自身に SKILL.md を書かせる**手法）の**OSS ツール化**が本作。01_ は「プロンプトの書き方」、本作は「ツールで自動化」
- 「1 SKILL.md で17プラットフォーム対応」は、[[GEN-PKM-004_カーパシーのObsidian活用術 30分で第二の脳|カーパシーのObsidian活用術 30分で第二の脳]]（Karpathy 設計図「フォルダを読み書きできる AI ならどれでも成立」・Claude と Codex が最初に挙がる）の**スキルの移植性**を具体化。プラットフォームロックインを避ける思想
- **evals 付き（作って終わりでない）** は [[GEN-OPS-001_エージェントファクトリの作り方 ビルダーズガイド|エージェントファクトリの作り方 ビルダーズガイド]]（no evals, no production）・[[GEN-AGT-014_Graph Architectへの20ステップ5フェーズ|Graph Architectへの20ステップ5フェーズ]]（Step 20 evaluation suite）と同じ「評価セットで継続改善」の作法。Skill も evals が必要という立場
- **セキュリティスキャン込み** は Skill のセキュリティ（インジェクション混入・権限スコープクリープ）に対する対策。[[GEN-ENG-001_MIXI新卒技術研修セキュリティ研修まとめ|MIXI新卒技術研修セキュリティ研修まとめ]]（最小権限・クレデンシャル管理）の実装側

## 関連

- Skill 作成のプロンプト手法（対になる軸） → [[GEN-CCD-008_Agent Skillsを作る完全プロンプト|Agent Skillsを作る完全プロンプト]]
- プラットフォーム非依存の思想 → [[GEN-PKM-004_カーパシーのObsidian活用術 30分で第二の脳|カーパシーのObsidian活用術 30分で第二の脳]]
- evals・継続改善 → [[GEN-OPS-001_エージェントファクトリの作り方 ビルダーズガイド|エージェントファクトリの作り方 ビルダーズガイド]]・[[GEN-AGT-014_Graph Architectへの20ステップ5フェーズ|Graph Architectへの20ステップ5フェーズ]]
- セキュリティ・最小権限 → [[GEN-ENG-001_MIXI新卒技術研修セキュリティ研修まとめ|MIXI新卒技術研修セキュリティ研修まとめ]]
