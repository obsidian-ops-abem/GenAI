---
doc_id: GEN-OPS-001
title: エージェントファクトリの作り方 ビルダーズガイド
aliases:
- GEN-OPS-001
- 01_エージェントファクトリの作り方 ビルダーズガイド
domain: OPS
secondary_domains:
- AGT
doc_type: summary
status: active
rev: '1.0'
moc: '[[00_MOC_運用・ガバナンス・インフラ]]'
source_id: '[[GEN-RAW-032_エージェントファクトリの作り方 ビルダーズガイド（出典）|GEN-RAW-032]]'
related_ids:
- '[[GEN-AGT-009_Loop Engineering Claude,GPT 実戦で効くもの|GEN-AGT-009]]'
- '[[GEN-AGT-001_LOOP vs GRAPH vs HARNESS ENGINEERING|GEN-AGT-001]]'
- '[[GEN-AGT-004_Agent Harness vs Loop vs Graph Engineering|GEN-AGT-004]]'
- '[[GEN-CCD-013_Context Engineering Claude Codeの文脈設計|GEN-CCD-013]]'
- '[[GEN-CCD-024_1チャットをエージェントチームへ Opus5 12ステップ|GEN-CCD-024]]'
source: https://x.com/Av1dlive/status/2082505465569910850
author: Av1dlive (@Av1dlive)
published: 2026-07-30
created: 2026-07-31
tags:
- summary
- ai
- agent-factory
- qa
- evals
- governance
---

# エージェントファクトリの作り方 —— ビルダーズガイド

> [!info] 図番ナビ
> **図番**: `GEN-OPS-001` ｜ **台帳**: [[00_図番管理台帳]] ｜ **MOC**: [[00_MOC_運用・ガバナンス・インフラ]] ｜ **出典**: [[GEN-RAW-032_エージェントファクトリの作り方 ビルダーズガイド（出典）|GEN-RAW-032]]
> **関連**: [[GEN-AGT-009_Loop Engineering Claude,GPT 実戦で効くもの|GEN-AGT-009]], [[GEN-AGT-001_LOOP vs GRAPH vs HARNESS ENGINEERING|GEN-AGT-001]], [[GEN-AGT-004_Agent Harness vs Loop vs Graph Engineering|GEN-AGT-004]], [[GEN-CCD-013_Context Engineering Claude Codeの文脈設計|GEN-CCD-013]]

> **「工場とは多くのエージェントではない。多くのエージェントが通過しなければならない1つのゲートだ」** — 5ステーション・846行・1つの法則で、読まずに運用できるエージェントを作る工場の完全構築ガイド。

出典: [[GEN-RAW-032_エージェントファクトリの作り方 ビルダーズガイド（出典）|エージェントファクトリの作り方 ビルダーズガイド（出典）]]（Av1dlive @Av1dlive, 2026-07-30、約5,400語。本文はユーザー提供クリップから再構成）

> [!note] 製品紹介色について
> 本記事は Sage API（Levanto Labs の決定モデル）を中心に据えている（末尾に「Sage APIドキュメントから書かれOpus 4.8が編集」と明記）。しかし**工場設計思想・5ステーション・6テスト・7ガード・第2の首**は製品非依存の普遍的価値を持つ。Sage は「閉じた質問に数値で答える決定モデル」の1実装として読むべき。

---

## 一行で

エージェントを「手作り」から「工場生産」へ: ジョブカード(ABOM)→組立→証明→認証→運用の**5ステーション**で、**人間が個人的に監視できる数の上限**を突破する仕組み。核心は**「第2の首（毎回・永遠の出力ゲート）を機械化する」**こと。

## 核心: なぜ手作りは複利を止めるか

**構造的問題: あなたが品質管理である。** スイートもゲートも証明書もなく、出力を読んで「良さそう」と決めるあなた。これがエージェント数の上限を固定する。

> **その上限はモデルが良くなっても動かない。あなた以外の何かが「ノー」と言える時に動く。**

## 第2の首（The Second Neck）—— アーキテクチャの核心

| 首 | 何を | 頻度 | 誰が |
|---|---|---|---|
| **第1の首** | エージェントを認証 | **1回限り** | **人間**（光スイッチ） |
| **第2の首** | 出力をゲート | **毎回・永遠** | **機械**（でなければならない） |

> あなたが毎返信を読む必要のあるエージェントは、**より遅いあなた**。

第2の首を作る3+1方法: ①ルール（無料、しかし escalate=True は評決でなく自信）②第2モデル裁判官（動くが自信非較正）③自前分類器（大量向け）④**上流でゴミを減らす**（モデルルータ）

## 第3の製品 = 認証済みエージェント

製品は2度動いた（モデル→ハーネス）。第3は**認証済みエージェント**: アイデンティティ・強制権限エンベロープ・テスト記録・line item可能なコスト。

> **ソフトウェア工場ではエージェントが労働者でコードが出る。エージェント工場では労働者もエージェントで、出てくるのも別のエージェント。**

## 5ステーション

### ① ジョブカード（ABOM）—— いかなるエージェントより先
`agent`/`entrypoint`/`model`/`tools`/`tools_denied`/`gate_question`/`evals`/`cost_envelope_usd`/`identity`
> **誰も読まない権限リストは装飾。** ステーション⑤で制御になる。

### ② 組立（stamp/restamp）—— 誰もが飛ばす部分
`restamp` は修正をバリアントに伝播し、**同時に証明書を取り消す**:
> **取り消しなき伝播は、伝播なしいより悪い**（証明書が嘘をつくから）

### ③ 証明場（Proving Ground）
- スイートは**エージェントより先に**、実チケットから手ラベル
- 一部は**封印**（ビルダーが見ない半分、ローテート）
- スコアラーは**最も賢くないコード**（それが正しい）
- **完全一致はラベルを決めるが、「返金を約束したか」は判定できない** → ルーブリック（0-4の5レベル固定）で採点
- `dry=True` の教訓: **テスト対象エージェントが判定スイートに書き込めるなら、テストでなく相談されている**
- `tool_denials` を記録に含める（持たないツールに手を伸ばしながら合格は不合格）

### ④ 法（no evals, no production）
digestチェックが核心: これなきループは「スイート実行→調整→合格→出荷」= 自テストにフィット。これありなら封印後調整は再認証。
> **決定モデルは採点する。署名はしない。** 証明書は人間が `y` と打つもの。**その箱を自動化すると申し出るベンダーは、買うべきでない唯一のものを売っている。**

### ⑤ ブローカー（カードを意味あるものにする）
- **権限チェック**: `denied` が `allowed` に勝つ。**ポリシーはモデルの外で強制** —— プロンプトは決定に入らない
- **ティアクランプ**: C0(観測)→C1(ドラフト)→C2(承認付き行動)→C3(単独行動)。**自律は証拠であり自信ではない**

## ランゲート（モデルルータ）—— 両首の上流

ルータは**実行の内側**にあり、ゲート価値のない作業への支払いを止められる唯一の場所。

**5つのローカル検出器**: 同アクション3回/エラークラス3回連続/2アクション4回交互/write-failサイクル/N歩成功なし。

> **progress = コマンドが走ったことであり、ファイルが変わったことではない。**（カウンタが毎ファイル書き込みでリセットすると、予算を燃やしながら健康に見える）

**2つの質問**: yesno（介入必要か）→ 0.6超で choice（continue/switch_model/restart_clean/escalate_human）。
> **狭い質問は較正する。広い質問は滲む。**

`restart_clean` は盗む価値あり: ユーザータスク・ツール呼び出し・出力を保持し**モデル自身の推論を落として**再構築（汚染コンテキストが1悪ターンを10にするから）。

## ファクトリ vs プロンプトフォルダの6テスト

1. 製品がエージェント（モデル呼び・ツール・アイデンティティ・価格）
2. 証明書がランタイムを制約、権限は**モデル外**で強制
3. マスター修正がバリアントに伝播し**証明書を殺す**
4. ラインはラインが生産したエージェントで働く
5. 本番失敗が次のスイートになる
6. 不良製品をリコールできる

> 一つでも失敗すればワークショップ。

## 7つのガード（exit-1）

`certify with no sealed run` / `certify under the bar` / `run without certificate` / `edit ABOM after certifying` / `run recalled agent` / `ungranted tool` / `denied tool`。

> 5つはローカルポリシー（無料）。判断が必要な2つだけ決定モデル。
> **Enforce what you can check. Threshold what you can only judge.**（チェックできるものを強制せよ。判断しかできないものは閾値せよ）

## 7日ロードマップ

| 日 | やること |
|---|---|
| 1 | 最も時間を失いチェック可能な仕事を選ぶ。カード書く（権限付き） |
| 2 ★ | **エージェントより先にスイート**。実トラフィック50ケース手ラベル、20封印。ルーブリックも。**逆に感じるが全てがぶら下がる日** |
| 3 | ワーカー書きスイート実行。失敗を見る。著者は0.60→修正→1.00 |
| 4 | ブローカー配線。`tools_denied` を使わせようとする。成功したら工場なし |
| 5 | C1で認証・出荷（ドラフトのみ） |
| 6 | タワー配線 ＋ `SAGEROUTE_URL` 設定 |
| 7 | 第2エージェントをスタンプ。`restamp` で証明書死亡確認。リコール訓練 |

> **ストップルール: スイートが成長していないならエージェント追加を止めよ。検証できない艦隊はトークン請求書付きの演劇。**

## プレイブック（数の要約）

5 stations / 6 files 846 lines stdlib / 6 tests / 7 guards / **3 uses of one decision model**（scale採点・yesnoゲート・choiceエスカレーション）/ **2 necks** / **2 moments 1 dial**（後と実行中、品質とコストは同じ決定）/ **1 law**（no evals, no production）/ **4 tiers**（全て稼得）/ **50 cases day 2**（20封印）/ **0.60→1.00** / **1 agent at a time**

## 著者の正直な開示（重要）

- ワーカーはライブでない（モデルキーなし、決定的バックエンド、`offline`記録）
- **fail-open をログし、2つの異なる失敗が同じ文字列を印刷するのを許すな**（同じバグを2回出荷）
- digest は sha256 で署名でない（cosignに交換が必要）
- identity は文字列（本物はエージェントごとにディレクトリアカウント）
- ドリフトは10実行窓（統計的工程管理でない）
- ビルダーエージェント1つ（5つでない）

## 4コマンドで全体

```bash
python3 factory.py prove   triager --sealed
python3 factory.py certify triager --tier C1 --by you
python3 factory.py run     triager "i want a refund"
python3 factory.py tower
```

## 金言

- **「工場とは多くのエージェントではない。多くのエージェントが通過しなければならない1つのゲートだ」**
- **「あなたが品質管理である」ことの上限は、モデルが良くなっても動かない**
- **「no evals, no production」**（評価なしに本番なし）
- **「自律は証拠であり自信ではない」**
- **「生成は自律。認証はそうでない」**
- **「Enforce what you can check. Threshold what you can only judge.」**
- **「チェックできるものを強制し、判断しかできないものは閾値せよ」**

---

## 本ボルト内の位置付け

本記事は「エージェントの品質保証・ガバナンス」の最も完結した実装例。既存ノート群の原則を**統合・実装**した位置:

| 本記事の要素 | 対応する既存ノートの原則 |
|---|---|
| 第2の首の機械化（決定モデルで数値ゲート） | [[GEN-AGT-009_Loop Engineering Claude,GPT 実戦で効くもの\|Loop Engineering Claude,GPT 実戦で効くもの]]「接地した検証器（自己採点禁止）」の実装 |
| 「no evals, no production」digestチェック | [[GEN-AGT-001_LOOP vs GRAPH vs HARNESS ENGINEERING\|LOOP vs GRAPH vs HARNESS ENGINEERING]]「自信でなく根拠でループ」の実装 |
| 権限のモデル外強制（ブローカー） | [[GEN-AGT-004_Agent Harness vs Loop vs Graph Engineering\|Agent Harness vs Loop vs Graph Engineering]]「Harness層 = where/what touch/how recover」 |
| ランゲート・restart_clean | [[GEN-CCD-013_Context Engineering Claude Codeの文脈設計\|Context Engineering Claude Codeの文脈設計]]「Context窓を清潔に保つ」 |
| ティア別自律（C0-C3） | [[GEN-CCD-024_1チャットをエージェントチームへ Opus5 12ステップ\|1チャットをエージェントチームへ Opus5 12ステップ]]「モデル/effortルーティング」の拡張 |

特に「スキップしたチェックと合格したチェックが同じに見えてはならない」「fail-openをログせよ」は、本ボルトのIngest/Query/Lint運用（例: Lint操作の記録）にも通底する実務知見。Sage API への依存を除けば、エージェントガバナンスの教科書として参照価値が高い。

## 関連

- 接地した検証器（ループ設計核心） → [[GEN-AGT-009_Loop Engineering Claude,GPT 実戦で効くもの|Loop Engineering Claude,GPT 実戦で効くもの]]
- 根拠ベース停止・Harness層 → [[GEN-AGT-001_LOOP vs GRAPH vs HARNESS ENGINEERING|LOOP vs GRAPH vs HARNESS ENGINEERING]]・[[GEN-AGT-004_Agent Harness vs Loop vs Graph Engineering|Agent Harness vs Loop vs Graph Engineering]]
- マルチエージェント管理 → [[GEN-CCD-024_1チャットをエージェントチームへ Opus5 12ステップ|1チャットをエージェントチームへ Opus5 12ステップ]]
- Context汚染 → [[GEN-CCD-013_Context Engineering Claude Codeの文脈設計|Context Engineering Claude Codeの文脈設計]]
- Loop↔Graph判断（工場は原則グラフでなくループ＋ゲート） → [[GEN-AGT-018_Graph Engineering 最大の間違い Loop↔Graph判断|Graph Engineering 最大の間違い Loop↔Graph判断]]
