---
doc_id: GEN-AGT-020
title: 自己レビューエージェントのGraph設計 Anthropicメソッド
aliases:
- GEN-AGT-020
- 04_自己レビューエージェントのGraph設計 Anthropicメソッド
domain: AGT
doc_type: summary
status: active
rev: '1.0'
moc: '[[00_MOC_エージェント設計]]'
source_id: '[[GEN-RAW-048_自己レビューエージェントのGraph設計 Anthropicメソッド（出典）|GEN-RAW-048]]'
related_ids:
- '[[GEN-OPS-003_AI協業の発注の型 HITL実務|GEN-OPS-003]]'
- '[[GEN-AGT-009_Loop Engineering Claude,GPT 実戦で効くもの|GEN-AGT-009]]'
- '[[GEN-AGT-014_Graph Architectへの20ステップ5フェーズ|GEN-AGT-014]]'
- '[[GEN-PKM-004_カーパシーのObsidian活用術 30分で第二の脳|GEN-PKM-004]]'
- '[[GEN-OPS-002_24時間自走する自律型AIエージェントの設計図|GEN-OPS-002]]'
source: https://x.com/undefinedKi/status/2080992300893675775
author: undefinedKi (@undefinedKi)
published: 2026-07-25
created: 2026-08-01
tags:
- summary
- ai
- graph-engineering
- verifier
- anthropic
- self-review
- process-design
---

# 自己レビューエージェントの Graph 設計 —— Anthropic メソッド

> [!info] 図番ナビ
> **図番**: `GEN-AGT-020` ｜ **台帳**: [[00_図番管理台帳]] ｜ **MOC**: [[00_MOC_エージェント設計]] ｜ **出典**: [[GEN-RAW-048_自己レビューエージェントのGraph設計 Anthropicメソッド（出典）|GEN-RAW-048]]
> **関連**: [[GEN-OPS-003_AI協業の発注の型 HITL実務|GEN-OPS-003]], [[GEN-AGT-009_Loop Engineering Claude,GPT 実戦で効くもの|GEN-AGT-009]], [[GEN-AGT-014_Graph Architectへの20ステップ5フェーズ|GEN-AGT-014]], [[GEN-PKM-004_カーパシーのObsidian活用術 30分で第二の脳|GEN-PKM-004]]

> **「you do not fix the code, you fix the process that produced the code.（コードを直すのではない。コードを生んだプロセスを直す）」** — Anthropic の100万行移行を支える8ステップのグラフ構築法。判定器・ルールブック・ディスク上 state・見えない2人のレビューア・コスト別チェック配置。

出典: [[GEN-RAW-048_自己レビューエージェントのGraph設計 Anthropicメソッド（出典）|自己レビューエージェントのGraph設計 Anthropicメソッド（出典）]]（undefinedKi @undefinedKi, 2026-07-25。本文はユーザー提供クリップから再構成）

---

## 一行で

エージェントが40分目にドリフトするのは**モデルのせいでなくワークの形が間違っている**。制御をモデルの外（グラフ）へ移す8ステップ: **判定器（judge）を先に構築→わざと壊して検証→ルールブック→3アイテムでストレステスト→state をディスクへ→見えない2人のレビューア→チェックをコストで配置→高価な操作を直列化**。Anthropic・Jarred Sumner（Bun）・Mike Krieger（165k行 TS）の実証付き。

## 核心: 制御をモデルの外へ

- ループ: モデルが「次に何をするか」を決める。最後に分かる
- グラフ: **あなたが事前に決め、モデルが描いた境界内で実行**
- グラフの4変化: (1) 失敗場所が見える（名前付きノード） (2) 再開可能（state は文脈窓でなくディスク） (3) 独立ブランチ同時実行 (4) 退屈な部分の決定論化

> 唯一の原理（Anthropic 9語）: **you do not fix the code, you fix the process that produced the code.**
>
> レビューアが3番目のファイルで同じミスを捕らえたら、3ファイルを直すのでなく**ルールに1文追加してバッチを再生成**。個別の失敗はループの仕事。あなたの注意はパターンへ。

## 8ステップ

### Step 1. 判定器（judge）を最初に構築する
終了条件のないエージェントは「完了した気がする」（条件でなく気分）で止まる。**出力を開かずに「どのコマンドが合格を教えるか」に答えられたら judge がある**。`judge.sh` は1ファイル取り exit 0/1 と理由を返す。

### Step 2. 判定器をわざと壊す
**絶対失敗しない判定器は装飾品。** 既知の良好ファイルを壊したコピーで FAIL・良好版で PASS を両方向検証（Anthropic も両方向で validate）。

### Step 3. ルールブックを書き、周りをパッチしない
`rulebook.md`。全ワーカーが触る前に読む。曖昧さを声に出して Claude と話しながら構築。「well, in that case...」=ルール。**2性質**: (a) 成長する（キャッチが新規1文に） (b) 何もバイパスしない（手編集 = 真実源が2つに）。

### Step 4. 3アイテムでストレステスト→成果削除
ルールあり/なしで3アイテムを2通り実行し diff。**全差分 = ルールが間違っている/欠けている/デフォルトより悪い場所**。ファイルでなくルールブックを直す。**成果は全削除**（目的はルールでなく3ファイル）。Jarred はここで **1,448ファイル全に伝播したはずの2つの重大問題**を捕獲。

### Step 5. state をディスクに、文脈窓でなく
`queue.sh` が**ファイルシステムから毎回キューを再構築**（出力ファイル存在で「完了」判定）。**構造的に再開可能** —— 60%で殺せば60%から再開（ディスクが記憶）。

### Step 6. お互いを見られない2人のレビューア
同じ文脈のレビューアはワーカーに同意する（推論を見て前提付け）。**各アイテムに2つの新規セッション**。各レビューアは出力とルールブックのみ（推論も履歴もなし）。

> **全発見にルール引用を強制**するのがループを閉じる詳細。引用が曖昧な不満をキューアイテムに。**3ファイルに3回引用されたルール = 3つの問題でなく1つの悪いルール**。書き直してバッチ再実行。不一致はルールブックの曖昧さ＝コイントスでなく編集。

### Step 7. 退屈なチェックを決定論化、コストで配置
スクリプトで検証できるものをモデルで検証しない。**チェック周波数をコストに合わせる**:
- **高速（秒）はループ内**: Mike は TypeScript コンパイラを全ユニットで
- **低速（分）はループ外バッチ**: Jarred は cargo をループから追放、ワークスペース全体で1回→エラーリストに fixer を並列 dispatch

> `uniq -c | sort -rn` が個別エラーでなく**カテゴリ**を見せる。Jarred の何千の cyclic import エラー = **1つの分類ルール追加**で解決。

### Step 8. 高価な操作を直列化
1操作がコスト/時間を支配するなら全エージェントにトリガーさせず、**ディレクトリに要求を書かせ、単一デーモンが所有してバッチで1回実行**。Anthropic のビルドデーモン（再構築できる唯一のプロセス）。**10エージェント各自が再構築 = 1つにバッチ化できる作業に10倍支払う。**

## 役割でモデルを選ぶ
最大モデルを至る所で走らせない。Mike は **Sonnet で12サブエージェント fan-out**。大きなモデルは**レビューア**と**ルール執筆**だけに（悪いルールは全下流に伝播）。

## 実証例（コスト感）

| ケース | 規模 | 手法 | コスト |
|---|---|---|---|
| **Anthropic** | 10パッケージ移行 | グラフ（キュー/ゲート/レビューア/デーモン） | — |
| **Jarred Sumner（Bun）** | Zig→Rust 100万行・2週間 | 8 subagent review・cargo ループ外 | **59億入力+6.9億出力トークン（約$165,000）** |
| **Mike Krieger** | Python→165k行 TS・週末 | 数百エージェント・8フェーズゲート・3ラウンド adversarial review・Sonnet 12 fan-out | — |

> 無料の技法でない。**$300万・4年のプロジェクトを2週間にする**技法。

## いつやるべきでないか

グラフは**開始前にワークの形を知っている必要がある**（トレードオフの全体）。スキップすべき4ケース:
1. **タスクが1回しか走らない**（セットアップは反復に償却）
2. **ステップがまだ分からない**（研究・不慣れなデバッグ・未知のコードベース探索。ループが道を見つける）
3. **機械的 judge があり得ない**（正確さが毎アイテムであなたのセンスを要するなら演劇になる）
4. **中間の道**: まずループで形を学び、全修正をメモ → それが最初のルールブック → 2回目にグラフ構築

## 結論

> 100万行の移行が印象的なのは、モデルが100万行を書いたからでない。**40万行目で何かが悪くなったとき、悪くなった名前付きの場所があり、直すことが1文を編集してバッチを再実行することを意味したから。**

---

## 本ボルト内の位置付け

Graph Engineering 系の**実証・プロセス設計完全ガイド**。本ボルトの Graph 系ノート群で、検証（verifier）とプロセス改善の思想を最も具体的に示す:

- **唯一の原理**（コードでなくプロセスを直す）は [[GEN-OPS-003_AI協業の発注の型 HITL実務|AI協業の発注の型 HITL実務]]（結論でなく発注の型を直す）・本ボルトの Lint 操作（個別ページでなく矛盾・孤立のパターンを洗う）と同根
- **判定器（judge）先構築**（Step 1-2）は [[GEN-AGT-009_Loop Engineering Claude,GPT 実戦で効くもの|Loop Engineering Claude,GPT 実戦で効くもの]]（接地検証器が全て）・[[GEN-AGT-014_Graph Architectへの20ステップ5フェーズ|Graph Architectへの20ステップ5フェーズ]]（Phase 1 Step 3 verifier が全て・弱い verifier は自信に満ちたゴミ）の実装版
- **ルールブック成長**（Step 3-4）は本ボルトの CLAUDE.md 運用（運用ルールが継続更新される生きた文書）と同じ。[[GEN-PKM-004_カーパシーのObsidian活用術 30分で第二の脳|カーパシーのObsidian活用術 30分で第二の脳]]（事務作業を AI に渡す）の具体化
- **state をディスク**（Step 5）は [[GEN-OPS-002_24時間自走する自律型AIエージェントの設計図|24時間自走する自律型AIエージェントの設計図]]（状態機械・安全な停止・再開）・本ボルトの log.md/index.md（記憶に頼らない）と完全一致
- **見えない2人のレビューア**（Step 6）は [[GEN-AGT-013_Graph Engineering with Claude 14-Step roadmap|Graph Engineering with Claude 14-Step roadmap]]（@0xCodez step09 verifier 3パターン: adversarial/diverse/judge）のうち **perspective-diverse + judge panel** の具体実装
- **コスト別チェック配置**（Step 7）は [[GEN-AGT-013_Graph Engineering with Claude 14-Step roadmap|Graph Engineering with Claude 14-Step roadmap]]（step13 topology is cost・parallel vs pipeline）と補完
- **「いつやらないか」** は [[GEN-AGT-018_Graph Engineering 最大の間違い Loop↔Graph判断|Graph Engineering 最大の間違い Loop↔Graph判断]]（ループはデフォルト）・[[GEN-AGT-014_Graph Architectへの20ステップ5フェーズ|Graph Architectへの20ステップ5フェーズ]]（Step 19 グラフにしない判断）と完全同系。3記事とも「抑制がシニアスキル」と一致
- **実証例の Bun 移植** は [[GEN-AGT-013_Graph Engineering with Claude 14-Step roadmap|Graph Engineering with Claude 14-Step roadmap]]（step09 で Bun の adversarial review に言及）・[[GEN-OPS-001_エージェントファクトリの作り方 ビルダーズガイド|エージェントファクトリの作り方 ビルダーズガイド]]（Sage API・工場思想）と実例共有

## 関連

- verifier・接地検証（Step 1-2 の本体） → [[GEN-AGT-009_Loop Engineering Claude,GPT 実戦で効くもの|Loop Engineering Claude,GPT 実戦で効くもの]]・[[GEN-AGT-014_Graph Architectへの20ステップ5フェーズ|Graph Architectへの20ステップ5フェーズ]]
- verifier 3パターン・多様レンズ（Step 6 の概念） → [[GEN-AGT-013_Graph Engineering with Claude 14-Step roadmap|Graph Engineering with Claude 14-Step roadmap]]
- state ディスク・再開（Step 5） → [[GEN-OPS-002_24時間自走する自律型AIエージェントの設計図|24時間自走する自律型AIエージェントの設計図]]
- いつ Graph にしないか → [[GEN-AGT-018_Graph Engineering 最大の間違い Loop↔Graph判断|Graph Engineering 最大の間違い Loop↔Graph判断]]・[[GEN-AGT-014_Graph Architectへの20ステップ5フェーズ|Graph Architectへの20ステップ5フェーズ]]
- プロセス改善・Lint（唯一の原理） → [[GEN-OPS-003_AI協業の発注の型 HITL実務|AI協業の発注の型 HITL実務]]・[[CLAUDE]]
- 実装完全マニュアル（対になる軸） → [[GEN-AGT-013_Graph Engineering with Claude 14-Step roadmap|Graph Engineering with Claude 14-Step roadmap]]
- 工場・実証 → [[GEN-OPS-001_エージェントファクトリの作り方 ビルダーズガイド|エージェントファクトリの作り方 ビルダーズガイド]]
