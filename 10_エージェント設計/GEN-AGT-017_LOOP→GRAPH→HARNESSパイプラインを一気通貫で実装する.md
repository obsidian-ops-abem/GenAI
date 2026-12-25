---
doc_id: GEN-AGT-017
title: LOOP→GRAPH→HARNESSパイプラインを一気通貫で実装する
aliases:
- GEN-AGT-017
- 01_LOOP→GRAPH→HARNESSパイプラインを一気通貫で実装する
domain: AGT
doc_type: summary
status: active
unread: true
rev: '1.0'
moc: '[[00_MOC_エージェント設計]]'
source_id: '[[GEN-RAW-009_LOOP→GRAPH→HARNESSパイプラインを一気通貫で実装する（出典）|GEN-RAW-009]]'
related_ids:
- '[[GEN-AGT-001_LOOP vs GRAPH vs HARNESS ENGINEERING|GEN-AGT-001]]'
- '[[GEN-AGT-008_ループエンジニアリング14ステップ|GEN-AGT-008]]'
- '[[GEN-AGT-002_Prompt to Graph Engineering 5層の統一モデル|GEN-AGT-002]]'
source: https://x.com/ArchiveExplorer/status/2080621294979023358
author: Archive (@ArchiveExplorer)
published: 2026-07-24
created: 2026-07-29
tags:
- 記事まとめ
- AI
- agent-engineering
---

> [!info] 出典
> [[GEN-RAW-009_LOOP→GRAPH→HARNESSパイプラインを一気通貫で実装する（出典）|LOOP→GRAPH→HARNESSパイプラインを一気通貫で実装する（出典）]]

# 概要

> [!info] 図番ナビ
> **図番**: `GEN-AGT-017` ｜ **台帳**: [[00_図番管理台帳]] ｜ **MOC**: [[00_MOC_エージェント設計]] ｜ **出典**: [[GEN-RAW-009_LOOP→GRAPH→HARNESSパイプラインを一気通貫で実装する（出典）|GEN-RAW-009]]
> **関連**: [[GEN-AGT-001_LOOP vs GRAPH vs HARNESS ENGINEERING|GEN-AGT-001]], [[GEN-AGT-008_ループエンジニアリング14ステップ|GEN-AGT-008]], [[GEN-AGT-002_Prompt to Graph Engineering 5層の統一モデル|GEN-AGT-002]]

「LOOP → GRAPH → HARNESS」という同じ3層フレームを、**動くコードで最初から最後まで実装してみせる**チュートリアル記事。理論解説ではなく、実際に `git clone` して `./run.sh` を叩けば結果が出る、という実践寄りの内容。付属リポジトリ: `github.com/Archive228/loop-graph-harness`（未検証・未クローン）。

## 問題提起

エージェントが毎ターン全文（スプレッドシート全体、コードベース全体）を読み直し、同じ発見を何度もして、トークンを二重三重に扱っている。解決策は「もっと大きいウィンドウ」でも「もっと賢いモデル」でもなく、**触れたものが全部同じウィンドウに居座り続けること自体が問題**、という診断。

## 3層モデル（コード付き）

| 層 | 役割 | 実装ファイル |
|---|---|---|
| Loop（Layer 1） | 1つの作業単位：集める→行動→検証、を検証が通るまで回す | `src/loop.py` |
| Graph（Layer 2） | 大きすぎる作業を複数サイクルに分割し、各サイクルの散らかりを隔離する | `src/graph.py` |
| Harness（Layer 3） | 各サイクルにツール・クリーンなコンテキスト・安全境界を与える実行基盤 | `src/harness.py` |

### Loop（20行のコード例)

`act`（前回の失敗を材料に候補を生成）→ `verify`（ルールベースで合否判定、失敗理由を次の`act`にそのまま渡す）→合格するまで最大試行回数までリトライ、という骨格。「最良の検証はルールベース。lintが通るか、コンパイルが通るか、可能な限りルールを差し込め」という引用付き。

デモでは時間文字列パーサー（`1h52m`のような表記）が「0s」だけで壊れる例（Karpathyの言う"jagged edge"＝一見完璧に見えて意外な入力で欠ける現象）を用意し、1回目の失敗を検証器が拾って2回目で通るところまで実演している。

### Graph（fan-out/fan-inのコード例）

「複数のサブエージェントに同時にシート1・シート2・シート3を読ませて要約させ、結果だけ返す」というfan-out/fan-inパターンをコード化。設計原則は「spawnする前に、何が返ってくるかを1文で言えないなら、境界を引けているだけ」。最後に**敵対的検証ノード**（作られた経緯に一切同情せず、成果物だけを見て REJECT/ACCEPT を判定する）を置くことで、グラフ全体が「テストに通った」と言えるようにしている。

### Harness（コンテキスト隔離のコード例）

`spawn()` の要:子コンテキストは親からの fork ではなく**新規に空で作る**。重い材料は子の中にだけ入り、親のコンテキストは**結果の文字列だけ**で育つ。「コンテキスト汚染を避けるのが本質。forkするのではなく、新しいコンテキストセッションを始めるべき」という引用。加えて、ツールは種類を絞って汎用化する方針（例: search/lint/execute専用ツールを個別に持つより、`grep`一本で済ませる）や、暴走した場合に備えたサンドボックス（隔離環境）にも言及。

## 実行結果の例（付属デモの出力）

3枚のシートを処理しても、親（メインエージェント）のコンテキストは**218バイト**で終わった、という数値を提示。「シート全体をコンテキストに読み込むべきではない」という原則を、実긬値つきで裏付ける形。

## 所感・関連

- 内容は [[GEN-AGT-001_LOOP vs GRAPH vs HARNESS ENGINEERING|LOOP vs GRAPH vs HARNESS ENGINEERING]]（@0xwhrrari）と**同じ3層フレーム**を扱っているが、あちらが概念整理・故障診断表中心の記事であるのに対し、こちらは**動くコード実装**が主眼という違いおる。両斶読むなら概念→実装の順で読むのが理解しやすい。
- 記事内で「この分野のスレッドの多くは検証に耐えない。16個の"講座"のうち9個は動画として存在しない」と他の同系統コンテンツを名指しで批判している。これは記事自体の信頼性アピールだが、リポジトリ（`github.com/Archive228/loop-graph-harness`）の実在・動作は今回未確認。実際に `git clone` して `./run.sh` を試すまでは、コード例が記事の主張通りに動くかは検証していない。
- 「218バイト」「9/16」のような具体的数値は著者の主張をそのまま採用しており、裏取りはしていない。

## 次にやること

- [ ] リポジトリを実際にクローンして `./run.sh` を実行し、記事の主張（コンテキストが218バイトで済む等）を手元で確認する
- [ ] [[GEN-AGT-001_LOOP vs GRAPH vs HARNESS ENGINEERING|LOOP vs GRAPH vs HARNESS ENGINEERING]] の故障診断表と、このコード実装を突き合わせて、臫分のエージェント運用に転用できる部分を洗い出す

関連: [[index]] / [[GEN-AGT-001_LOOP vs GRAPH vs HARNESS ENGINEERING|LOOP vs GRAPH vs HARNESS ENGINEERING]] / [[GEN-AGT-008_ループエンジニアリング14ステップ|ループエンジニアリング14ステップ]] / [[GEN-AGT-002_Prompt to Graph Engineering 5層の統一モデル|Prompt to Graph Engineering 5層の統一モデル]]
