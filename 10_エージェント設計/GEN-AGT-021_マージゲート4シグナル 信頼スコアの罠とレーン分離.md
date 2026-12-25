---
doc_id: GEN-AGT-021
title: マージゲート4シグナル 信頼スコアの罠とレーン分離
aliases:
- GEN-AGT-021
- 05_マージゲート4シグナル 信頼スコアの罠とレーン分離
domain: AGT
secondary_domains:
- OPS
doc_type: summary
status: active
rev: '1.0'
moc: '[[00_MOC_エージェント設計]]'
source_id: '[[GEN-RAW-068_マージゲート4シグナル 信頼スコアの罠（出典）|GEN-RAW-068]]'
related_ids:
- '[[GEN-AGT-004_Agent Harness vs Loop vs Graph Engineering|GEN-AGT-004]]'
- '[[GEN-AGT-020_自己レビューエージェントのGraph設計 Anthropicメソッド|GEN-AGT-020]]'
- '[[GEN-AGT-009_Loop Engineering Claude,GPT 実戦で効くもの|GEN-AGT-009]]'
- '[[GEN-AGT-019_Graph of Loops Claude Code完全システム10リポジトリ|GEN-AGT-019]]'
- '[[GEN-AGT-014_Graph Architectへの20ステップ5フェーズ|GEN-AGT-014]]'
source: https://x.com/hanakoxbt/status/2083678083857391818
author: hanakoxbt（@hanakoxbt）
published: 2026-08-01
created: 2026-08-02
tags:
- summary
- ai
- agent-design
- verifier
- merge-gate
- governance
---

# マージゲート4シグナル — 信頼スコアの罠とレーン分離

> [!info] 図番ナビ
> **図番**: `GEN-AGT-021` ｜ **台帳**: [[00_図番管理台帳]] ｜ **MOC**: [[00_MOC_エージェント設計]] ｜ **出典**: [[GEN-RAW-068_マージゲート4シグナル 信頼スコアの罠（出典）|GEN-RAW-068]]
> **関連**: [[GEN-AGT-004_Agent Harness vs Loop vs Graph Engineering|GEN-AGT-004]], [[GEN-AGT-020_自己レビューエージェントのGraph設計 Anthropicメソッド|GEN-AGT-020]], [[GEN-AGT-009_Loop Engineering Claude,GPT 実戦で効くもの|GEN-AGT-009]], [[GEN-AGT-019_Graph of Loops Claude Code完全システム10リポジトリ|GEN-AGT-019]]

> **マージゲートは4シグナル（決定論的チェック・評価の軌跡・リバート履歴・信頼スコア）を読む。エージェントが影響できるのは信頼スコア1つだけなのに、多くはそこに最大の重みを置く — これがミスの形。賭け（可逆性）で仕事をソートし、レーンを分ける。不可逆なものは99%でも開かず、人間のレーンに。**

出典: [[GEN-RAW-068_マージゲート4シグナル 信頼スコアの罠（出典）|マージゲート4シグナル 信頼スコアの罠（出典）]]（@hanakoxbt, 2026-08-01。本文はクリップ全文を使用）

---

## 一行で

@hanakoxbt によるマージゲート設計の罠と是正。エージェントが操作できる「信頼スコア」に過大な重みを置くミスを指摘し、賭け（可逆性）に基づく3レーン分離とシャドウモード導入を説く。

## 4つのシグナル（核心）

| シグナル | エージェントが影響？ | 性質 |
|---|---|---|
| **決定論的チェック** | ✗（手の届かない） | テスト pass/fail・スキーマ検証・サンドボックス実行/クラッシュ。モデルなしで実行 |
| **評価の軌跡** | ✗ | このエージェント版の最近スコアリング記録。パス上のもので答えでない |
| **リバート履歴** | ✗ | このエージェントがこのサーフェスに触れた最後40回の出来事 |
| **信頼スコア** | **◯（唯一影響可能）** | **最も弱い変数**（投票できる唯一のものだから） |

> **ミスの形**: エージェントが影響できる唯一の変数（信頼）に最大の重みを置き、閾値で通す。数字が入っているから厳密に「感じる」が、最も弱い変数。

## 2番目のミス — 確信でなく「間違った場合の賭け」

- 人々は「どれだけ確信しているか」でゲートをかける
- **大切な変数は「間違っていた場合に何が起こるか」**
- 悪いコピー変更 → リバートで済む
- 悪い移行 → 週末と顧客を巻き込む
- **同じ信頼スコア・完全に異なる賭け**

## 3レーン分離（賭けでソート）

| レーン | 条件 | ゲート |
|---|---|---|
| **可逆的・封じ込め済み** | 最初に開く | 決定論的チェックのみ |
| **可逆的だが広い** | チェック＋**クリーンな軌跡** | 評価の軌跡が健全 |
| **不可逆** | **開かない（99%でも・決して）** | 設計上、**人間のレーン**。どんなスコアも異議を唱えられない |

## 導入方法 — シャドウモード

1. まず**シャドウモード**で実行 — ゲートが全変更をスコアリングするがマージしない
2. **ゲートと人間のレビュアーがどれだけ頻繁に意見が異なるか**を観察

---

## 本ボルト内の位置付け

- **「信頼（confidence）でなく証拠（evidence）で判断」** は [[GEN-AGT-004_Agent Harness vs Loop vs Graph Engineering|Agent Harness vs Loop vs Graph Engineering]]（Loop の最重要原則「Do not loop on confidence. Loop on evidence.」）のマージゲート版。信頼スコアはエージェントが操作できる最も弱い変数
- **「決定論的チェックを手の届かないところに」** は [[GEN-AGT-020_自己レビューエージェントのGraph設計 Anthropicメソッド|自己レビューエージェントのGraph設計 Anthropicメソッド]]（Step6 見えない2人のレビューア・実装を握らない）・[[GEN-AGT-009_Loop Engineering Claude,GPT 実戦で効くもの|Loop Engineering Claude,GPT 実戦で効くもの]]（接地した検証器・自己採点禁止）・[[GEN-AGT-019_Graph of Loops Claude Code完全システム10リポジトリ|Graph of Loops Claude Code完全システム10リポジトリ]]（G4 Phase6 コードゲート・モデルでなく `validate_ledger.py`）と同根
- **「賭け（可逆性）でレーン分け・不可逆は人間」** は [[GEN-AGT-014_Graph Architectへの20ステップ5フェーズ|Graph Architectへの20ステップ5フェーズ]]（Step14 HITL gate「不可逆なものは全てこれを通す。本番ではオプションでない」）・[[GEN-OPS-002_24時間自走する自律型AIエージェントの設計図|24時間自走する自律型AIエージェントの設計図]]（権限4段階・「削除公開課金は承認制」）・[[GEN-OPS-001_エージェントファクトリの作り方 ビルダーズガイド|エージェントファクトリの作り方 ビルダーズガイド]]（ティアクランプ C0-C3・Tier3=採の決裁）と同一思想
- **ccc との接続**: ccc の Tier1-3 権限分離・採の決裁（[[GEN-PRJ-002_ccc-forgejo-actions自動配備|ccc-forgejo-actions自動配備]]）はまさにこの「賭けでレーン分け・不可逆は人間」の実装。Forgejo Actions のCIゲート＝決定論的チェック。[[GEN-PRJ-003_ccc関連事例調査 ボルト内の同じアプローチ|ccc関連事例調査 ボルト内の同じアプローチ]] の「権限の構造的強化」と直結
- **「評価の軌跡・リバート履歴」** は ccc の監査記録・Redmine チケット履歴と同じ「モデルが操作できない外部証拠」
- **「シャドウモードで観察」** は [[GEN-OPS-002_24時間自走する自律型AIエージェントの設計図|24時間自走する自律型AIエージェントの設計図]]（段階的移行・「完全自動より安全な半自動の積み上げ」）・ccc の「最初の5回は査が事後独立検証」と同じ慎重な導入

---

## 関連

- 証拠でなく自信でループする（Loop の原則） → [[GEN-AGT-004_Agent Harness vs Loop vs Graph Engineering|Agent Harness vs Loop vs Graph Engineering]]
- HITL gate・不可逆は人間 → [[GEN-AGT-014_Graph Architectへの20ステップ5フェーズ|Graph Architectへの20ステップ5フェーズ]]
- 権限4段階・承認制 → [[GEN-OPS-002_24時間自走する自律型AIエージェントの設計図|24時間自走する自律型AIエージェントの設計図]]
- ティアクランプ・Tier3決裁 → [[GEN-OPS-001_エージェントファクトリの作り方 ビルダーズガイド|エージェントファクトリの作り方 ビルダーズガイド]]
- 接地した検証器・自己採点禁止 → [[GEN-AGT-009_Loop Engineering Claude,GPT 実戦で効くもの|Loop Engineering Claude,GPT 実戦で効くもの]]
- 検証器の独立・実装禁止 → [[GEN-AGT-020_自己レビューエージェントのGraph設計 Anthropicメソッド|自己レビューエージェントのGraph設計 Anthropicメソッド]]
- ccc の Tier 分離・CIゲート → [[GEN-PRJ-003_ccc関連事例調査 ボルト内の同じアプローチ|ccc関連事例調査 ボルト内の同じアプローチ]]
- コードゲート（モデルでなく検証器） → [[GEN-AGT-019_Graph of Loops Claude Code完全システム10リポジトリ|Graph of Loops Claude Code完全システム10リポジトリ]]
