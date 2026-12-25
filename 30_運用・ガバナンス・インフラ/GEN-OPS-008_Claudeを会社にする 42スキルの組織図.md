---
doc_id: GEN-OPS-008
title: Claudeを会社にする 42スキルの組織図
aliases:
- GEN-OPS-008
- 08_Claudeを会社にする 42スキルの組織図
domain: OPS
secondary_domains:
- CCD
doc_type: summary
status: active
rev: '1.0'
moc: '[[00_MOC_運用・ガバナンス・インフラ]]'
source_id: '[[GEN-RAW-077_Claudeを会社に 42スキル組織図（出典）|GEN-RAW-077]]'
related_ids:
- '[[GEN-OPS-005_Company OS 自律型企業運営のアーキテクチャ|GEN-OPS-005]]'
- '[[GEN-OPS-004_YC QM マルチプレイヤーエージェントハーネス|GEN-OPS-004]]'
- '[[GEN-OPS-007_Boris対談 Anthropic内部Claude運用とエージェント設計|GEN-OPS-007]]'
- '[[GEN-CCD-026_Claudeはorchestrator専念 hook強制の分業|GEN-CCD-026]]'
- '[[GEN-DEV-001_agent-skill-creator ワークフローをAIスキル化|GEN-DEV-001]]'
source: https://x.com/seeconvm/status/2084114434973171763
author: seeco（@seeconvm）
published: 2026-07-26
created: 2026-08-04
tags:
- summary
- ai
- multi-agent
- skills
- organization
- claude
- company-as-agent
---

# Claude を会社にする — 42 スキルの組織図

> [!info] 図番ナビ
> **図番**: `GEN-OPS-008` ｜ **台帳**: [[00_図番管理台帳]] ｜ **MOC**: [[00_MOC_運用・ガバナンス・インフラ]] ｜ **出典**: [[GEN-RAW-077_Claudeを会社に 42スキル組織図（出典）|GEN-RAW-077]]
> **関連**: [[GEN-OPS-005_Company OS 自律型企業運営のアーキテクチャ|GEN-OPS-005]], [[GEN-OPS-004_YC QM マルチプレイヤーエージェントハーネス|GEN-OPS-004]], [[GEN-OPS-007_Boris対談 Anthropic内部Claude運用とエージェント設計|GEN-OPS-007]], [[GEN-CCD-026_Claudeはorchestrator専念 hook強制の分業|GEN-CCD-026]]

> **Claude を「開発者/デザイナー/マーケティング/ソーシャル/財務/中小企業/法務」の7部署・42スキルで構成される仮想企業のオペレーティングシステムとして構成。プロンプトやラッパーでなく、各部署が本物の採用担当者のように機能する。**

出典: [[GEN-RAW-077_Claudeを会社に 42スキル組織図（出典）|Claudeを会社に 42スキル組織図（出典）]]（@seeconvm, 2026-07-26。本文はクリップ全文を使用。v1 リスト・スキル詳細は個別リポジトリ参照）

---

## 一行で

@seeconvm が Claude を42のスキルで本物の組織図のように構造化。「プロンプトでもラッパーでもなく Claude 用の完全なオペレーティングシステム」。各部署が採用担当者のように機能する。[[GEN-OPS-005_Company OS 自律型企業運営のアーキテクチャ|Company OS 自律型企業運営のアーキテクチャ]] や [[GEN-OPS-004_YC QM マルチプレイヤーエージェントハーネス|YC QM マルチプレイヤーエージェントハーネス]] のスキルベース実装例。

## 組織図（7部署・42スキル以上）

| 部署 | 主なスキル | スキル数 |
|---|---|---|
| **開発者** | スーパーパワー・Context7・スキルクリエーター・MCP ビルダー・Web アプリテスト・Claude-Mem | 6+ |
| **デザイナー** | UI UX Pro Max・センス・フロントエンドデザイン・トランジション・Web アーティファクト・ブランドガイドライン | 6+ |
| **マーケティング** | コピーライティング・SEO・リードマグネット・キャンペーン | 45 |
| **ソーシャルメディア** | 投稿・リール・サムネイル・コンテンツワークフロー | 17 |
| **財務** | 財務諸表・調整・監査 | 8 |
| **中小企業** | キャッシュフロー・給与計算・見積書発行・オペレーション | 31 |
| **法務** | 契約・NDA・コンプライアンス | 9 |

合計122以上のスキル（本文冒頭「42」は厳選リスト、部署別計上ではより多い）。

## 核心：オペレーティングシステムとしての Claude

「プロンプトではない。ラッパーでもない。Claude 用の完全なオペレーティングシステム。各部署が本物の採用担当者がするように機能する」

→ Claude スキル（SKILL.md）群を組織の部署として構造化し、Claude に企業全体を運営させる発想。単一の巨大プロンプトでなく、**各スキルが特定の役割を持つ構造化システム**（Atlas コメント）。

## コメントの主要な視点

| 視点 | コメント |
|---|---|
| **方向性肯定** | Atlas「AI ワークフローが向かう先。使うと構築するの違いは組織化」/ Blum「サブスク1つ・従業員ゼロ・節約額バカみたい」 |
| **決定論的逆スタック** | Average Person「うちは逆：決定論的が対立に勝る。shell cron ハートビート・レビュー未 push のハードブロック・『0 findings』はカバレッジなき何も証明しない。**LLM verifier は2人目の楽観主義者。gate は違う**」 |
| **実用性の懸念** | airplanestar「複数部署が同時起動したときのレイテンシ・コンテキスト保持は workout 級」/ sophia「構築の乱雑な現実を避ける手段では？」 |
| **「センス」スキル** | sindikitil「『Taste』をスキルにするのが謎。どうプロンプトする？」 |

## 関連

- [[GEN-OPS-005_Company OS 自律型企業運営のアーキテクチャ|Company OS 自律型企業運営のアーキテクチャ]] — LLM を企業基幹業務をこなす「OS」とする設計論。本ポストはその「スキルベース実装例」。Single Shared State・Gate は本ポストには欠けている制約層
- [[GEN-OPS-004_YC QM マルチプレイヤーエージェントハーネス|YC QM マルチプレイヤーエージェントハーネス]] — 会社全体（会計/法律/イベント/エンジニアリング）で役立つマルチプレイヤーエージェントハーネス。本ポストのスキル構成に近い
- [[GEN-OPS-007_Boris対談 Anthropic内部Claude運用とエージェント設計|Boris対談 Anthropic内部Claude運用とエージェント設計]] — 「Claude を全ビジネスプロセスの中心に」の Anthropic 内部実践。本ポストはその個人/小企業版のスキル構成例
- [[GEN-CCD-026_Claudeはorchestrator専念 hook強制の分業|Claudeはorchestrator専念 hook強制の分業]] — Claude を orchestrator として分業させる実践
- [[GEN-DEV-001_agent-skill-creator ワークフローをAIスキル化|agent-skill-creator ワークフローをAIスキル化]] / [[GEN-CCD-024_1チャットをエージェントチームへ Opus5 12ステップ|1チャットをエージェントチームへ Opus5 12ステップ]] — スキル化・チーム化の手法

## 所感

「AI を使う」と「AI で構築する」の違いは組織化、という Atlas のコメントが本質。42スキルを組織図として構造化することで、Claude が「何をできるか」を探索的でなく網羅的に引き出せる。ただし Average Person の「LLM verifier は2人目の楽観主義者。gate は違う」は重要な対論 — [[GEN-AGT-020_自己レビューエージェントのGraph設計 Anthropicメソッド|自己レビューエージェントのGraph設計 Anthropicメソッド]] の「LLM でない gate」と同じ指摘。スキル構成は壮観だが、検証・gate 層をどう置くかが本ポストには抜けており、そこが実運用での成否を分ける。sophia の「孤独じゃなくなる？」は人間臭いが、スキル会社が人間関係の代替になるかは別問題。
