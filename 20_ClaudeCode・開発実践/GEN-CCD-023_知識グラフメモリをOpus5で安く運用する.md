---
doc_id: GEN-CCD-023
title: 知識グラフメモリをOpus5で安く運用する
aliases:
- GEN-CCD-023
- 01_知識グラフメモリをOpus5で安く運用する
domain: CCD
secondary_domains:
- LLM
doc_type: summary
status: active
unread: true
rev: '1.0'
moc: '[[00_MOC_ClaudeCode・開発実践]]'
source_id: '[[GEN-RAW-007_How to Do Graph Engineering With Opus 5（出典）|GEN-RAW-007]]'
related_ids:
- '[[GEN-AGT-011_Graph Engineering エージェントを行列から解放する|GEN-AGT-011]]'
- '[[GEN-AGT-001_LOOP vs GRAPH vs HARNESS ENGINEERING|GEN-AGT-001]]'
- '[[GEN-LLM-001_GraphRAG 知識グラフでRAGを置き換える|GEN-LLM-001]]'
source: https://x.com/0x_rody/status/2081664256571810178
author: rody (@0x_rody)
published: 2026-07-27
created: 2026-07-29
tags:
- 記事まとめ
- AI
- agent-engineering
- knowledge-graph
- cost
---

# 知識グラフメモリをOpus5で安く運用する

> [!info] 図番ナビ
> **図番**: `GEN-CCD-023` ｜ **台帳**: [[00_図番管理台帳]] ｜ **MOC**: [[00_MOC_ClaudeCode・開発実践]] ｜ **出典**: [[GEN-RAW-007_How to Do Graph Engineering With Opus 5（出典）|GEN-RAW-007]]
> **関連**: [[GEN-AGT-011_Graph Engineering エージェントを行列から解放する|GEN-AGT-011]], [[GEN-AGT-001_LOOP vs GRAPH vs HARNESS ENGINEERING|GEN-AGT-001]], [[GEN-LLM-001_GraphRAG 知識グラフでRAGを置き換える|GEN-LLM-001]]

> [!info] 出典
> rody（@0x_rody）、2026年7月27日17:53公開（X記事）
> [元記事](https://x.com/0x_rody/status/2081664256571810178)
> 詳細メタデータ: [[GEN-RAW-007_How to Do Graph Engineering With Opus 5（出典）|How to Do Graph Engineering With Opus 5（出典）]]

原題「How to Do Graph Engineering With Opus 5」。ここでの"Graph"は [[GEN-AGT-011_Graph Engineering エージェントを行列から解放する|Graph Engineering エージェントを行列から解放する]] のようなワークフロー制御の話ではなく、**エージェントの記憶として使う時系列付き知識グラフ（temporal knowledge graph）を、Opus 5の価格特性を使って安く構築・運用する話**。

## 問題: 知識グラフメモリは"取り込み"が高くつく

知識グラフはエンティティ・関係・タイムスタンプを持ち、圧縮（compaction）を経ても生き残るエージェントの記憶になる。ただし、会話や文書を1件取り込む（ingest）たびに抽出（extraction）用のLLM呼び出しが走り、素朴な実装ではこれをフロンティア価格のまま実行してしまうため、コストが膨らみやすい。

## Opus 5が変えた価格構造

| 変更点 | 内容 |
|---|---|
| キャッシュ読み取り | $0.50/M（通常$5/Mから90%引き）。抽出処理は毎回同じスキーマ・指示を送り直すため、この繰り返し部分が10分の1の価格になる |
| 最小キャッシュ可能プレフィックス | 512トークンに低下（Opus 4.8の半分）。短い抽出プロンプトも新たにキャッシュ対象になる |
| Batch API | 通常の50%引き。キャッシュと併用可能。過去1年分の履歴を取り込むような処理は、まさにバッチ向き（急ぎでなく、量が多く、キャッシュが効きやすい） |

## 核心: 抽出は安く、走査は丁寧に

グラフを使う上でモデルが関わる仕事は2種類あり、求める設定が正反対になる。

- **抽出（高頻度・低判断）**: 生テキストからエンティティと型付き関係を取り出す。毎エピソード・何千回と走る。低いeffortと、安定したキャッシュ可能プレフィックスが向く
- **走査推論（低頻度・高判断）**: 複数ホップの質問にグラフをたどって答える。まれにしか走らないが重要。高い・最大のeffortが向く

抽出を最大effortで走らせるとフロンティアのトークンを機械的な作業に浪費し、走査を低effortで走らせると複数ホップの回答が雑になる。コストと品質の両方がこの1つの判断にかかっている。

## 実装の勘所

- 抽出用のシステムプロンプト（スキーマ・ルール）はキャッシュ制御（`cache_control: ephemeral`）付きの安定したプレフィックスとして毎回同一に保ち、変化する部分（本文・タイムスタンプ）は末尾に置く
- 抽出は `effort: low`、走査は `effort: high`（深い複数ホップなら max）
- ingestion用とtraversal用でセッションを分ける。**effortをセッション途中で切り替えない**——effortはプロンプトキャッシュのキーの一部になっており、途中で変えると次のターンはキャッシュなしのフル価格で全コンテキストを読み直すことになる
- Graphiti（時系列知識グラフのOSS実装）がMCPサーバーを提供しているため、Claude Codeからグルーコードなしでグラフを読み書きできる。Neo4jはDocker1コンテナで開発用に動かせる

## コスト試算（5,000エピソードのバックフィル例）

| 方式 | 概算 |
|---|---|
| 素朴（フル価格・キャッシュなし・高effort） | 入力だけで約$35 |
| Opus 5最適化（キャッシュ・低effort・バッチ） | 入力約$10.30、出力も低effortでわずか |

同じグラフを3分の1未満のコストで構築でき、バッチのバックフィルは寝ている間に終わる。うまく作れば、時系列グラフを構築する方がベクトルストアに同じコーパスを埋め込むより安くなる、という主張。

## よくある間違い

- 抽出を高effortで走らせる（最もコストがかさむ習慣。抽出は機械的作業なので低effortで十分）
- スキーマに `cache_control` を付けない（毎回フル価格になる）
- バックフィルを同期的に実行する（バッチの50%割引を無意味に放棄する）
- セッション途中でeffortを切り替える（キャッシュキーの一部なので、次のターンが全部フル価格になる）
- `reference_time`（基準時刻）を省略する（タイムスタンプがなければ時系列グラフではなく、劣化していく静的なオントロジーになるだけ）

## 所感・関連

- タイトルに"Graph Engineering"とあるが、[[GEN-AGT-011_Graph Engineering エージェントを行列から解放する|Graph Engineering エージェントを行列から解放する]] が扱うノード/エッジ/トポロジー（実行フローの設計）とは別の話で、こちらは「知識グラフ型メモリの運用コスト最適化」が主題。混同しないよう注意
- 「作り手（抽出）と検査役（走査）で設定を分ける」という考え方自体は、[[GEN-AGT-001_LOOP vs GRAPH vs HARNESS ENGINEERING|LOOP vs GRAPH vs HARNESS ENGINEERING]] のLoop層（根拠に基づく検証、maker/checkerの分離）と通じる発想
- 具体的な価格（$0.50/M、512トークン等）はOpus 5というモデル固有の数字で、鵜呑みにせず自分の使っているモデル・プランで実測すべき数値

## 次にやること

- [ ] 自分のObsidianボルトのIngest処理（記事取り込み）にも「抽出は低effort・キャッシュ、まとめ生成は高effort」という分離が応用できないか検討する
- [ ] Graphiti/Neo4jを実際に試すかどうか判断する

関連: [[index]] / [[GEN-AGT-011_Graph Engineering エージェントを行列から解放する|Graph Engineering エージェントを行列から解放する]] / [[GEN-AGT-001_LOOP vs GRAPH vs HARNESS ENGINEERING|LOOP vs GRAPH vs HARNESS ENGINEERING]] / [[GEN-LLM-001_GraphRAG 知識グラフでRAGを置き換える|GraphRAG 知識グラフでRAGを置き換える]]
