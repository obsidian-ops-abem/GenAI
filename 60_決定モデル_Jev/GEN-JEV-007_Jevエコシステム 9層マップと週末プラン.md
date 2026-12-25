---
doc_id: GEN-JEV-007
title: Jevエコシステム 9層マップと週末プラン
aliases:
- GEN-JEV-007
- 07_Jevエコシステム 9層マップと週末プラン
domain: JEV
doc_type: summary
status: active
rev: '1.0'
moc: '[[00_MOC_決定モデル_Jev]]'
source_id: '[[GEN-RAW-117_Jevエコシステム 9層マップと週末プラン（出典）|GEN-RAW-117]]'
related_ids:
- '[[GEN-JEV-003_Jev Engineering実践ガイド 分割と失敗モード|GEN-JEV-003]]'
- '[[GEN-JEV-002_Jev Engineering 決定と生成を分離するSystem One|GEN-JEV-002]]'
- '[[GEN-AGT-021_マージゲート4シグナル 信頼スコアの罠とレーン分離|GEN-AGT-021]]'
- '[[GEN-AGT-022_自己改善型AIトレード機械 6段階ループと未解決の6番目|GEN-AGT-022]]'
- '[[GEN-AGT-007_Harness Engineering 壊れないAIエージェントの作り方|GEN-AGT-007]]'
source: https://x.com/hrswatigupta/status/2102741642050666755
author: hrswatigupta（@hrswatigupta）
published: 2026-09-23
created: 2026-10-04
tags:
- summary
- ai
- jev
- ecosystem
- open-clones
- routers
- evals
- browser-agent
---

# Jev エコシステム — 9層マップと週末プラン

> [!info] 図番ナビ
> **図番**: `GEN-JEV-007` ｜ **台帳**: [[00_図番管理台帳]] ｜ **MOC**: [[00_MOC_決定モデル_Jev]] ｜ **出典**: [[GEN-RAW-117_Jevエコシステム 9層マップと週末プラン（出典）|GEN-RAW-117]]
> **関連**: [[GEN-JEV-003_Jev Engineering実践ガイド 分割と失敗モード|GEN-JEV-003]], [[GEN-JEV-002_Jev Engineering 決定と生成を分離するSystem One|GEN-JEV-002]], [[GEN-AGT-021_マージゲート4シグナル 信頼スコアの罠とレーン分離|GEN-AGT-021]], [[GEN-AGT-022_自己改善型AIトレード機械 6段階ループと未解決の6番目|GEN-AGT-022]]

> **ローンチ7日で Jev はツールから「誰も計画しなかったプラットフォーム」へ。9層（オープンクローン/ローカルランタイム/互換サービス/ブラウザ+コンピュータ利用/ルーター/消費者アプリ/evals/SDK/本番統合）。決定モデルの競争軸は賢さでなく「形（shape）」— 再現可能なインターフェースがエコシステムを呼ぶ。独立 evals（jevals.com・31,500人手ラベル）: yes/no・choice で top-2/7・価格の端数・p95 653-693ms が正直な数字。「完全自律が製品でない。エージェント内部の安く速い条件反射が製品」。**

出典: [[GEN-RAW-117_Jevエコシステム 9層マップと週末プラン（出典）|Jevエコシステム 9層マップと週末プラン（出典）]]（@hrswatigupta, 2026-09-23。本文はクリップ全文を使用）

---

## 一行で

Jev ローンチ7日後のエコシステム全体地図。9層×代表プロジェクト×正直な数字（ウソと本当の境目）+ 週末でできる最初の実験プラン。

## なぜエコシステムが形成されるか

チャットモデルのローンチは「誰が賢いか」で競う。**決定モデルのローンチは「形（shape）」で競う**。Jev のリクエスト/レスポンス形は小さく再現可能で「Jev-compatible」が機能するラベルに。3つの力: **①ロックイン恐怖**（ウェイト非公開→ローカル代替はリスク台帳の1行）②**決定層はスタックのどこにも収まる**（毎セッション数千の小選択）③**誰かが採点しなければならない**（evals が3日目に到着）。

採用: Vercel AI Gateway 史上最速 — 24時間で有料チーム約13%（GPT-5.6系の2倍超・Fable 5.1 の6倍超）。

## 9層（要点）

| 層 | 代表 | 核心 |
|---|---|---|
| 1 オープンクローン | Laya(421M)・**Kev(Qwen2.5-0.5B・MacBookで訓練)**・Jevlike(**40KB**) | 2日で6実装=**アイデアは再現可能・差は実装品質**。Kev はドメイン外で Jev に19点差 |
| 2 ローカルランタイム | laya-mlx(13.42ms@M3 Max) | 1Kトークン+20ms未満ならローカル候補。32K/較正なら hosted |
| 3 互換サービス | LocalJev | **クライアント保持・上流だけ交換**（`TYPESAFE_BASE_URL` 上書き）。ただし prompted JSON で直接 logit でない |
| 4 ブラウザ+コンピュータ利用 | jev-ultrafast(Browser Use) | 操作ヘッド+対象ヘッドを**1リクエスト**。DOM テーブル方式・スクショなし。**DONE は成功の証明でない** |
| 5 モデルルーター | jev-router | 毎ターン3問（tier/effort/risky）。**非対称閾値: 昇格0.3・降格0.6**。ルーティングは生成でなく決定 |
| 6 消費者アプリ | Needle・HA-Jev | 会話 UI の下の高速層。**「どの20決定を100msで回せるか」が設計問い** |
| 7 Evals | **jevals.com**（独立） | 31,500人手ラベル・7モデル。**参照モデルでなく人間ラベルに採点** |
| 8 SDK | Python/TS・Go・Swift・R・MCP・SQL | 好きな言語から |
| 9 本番統合 | Vercel・LangChain・duckdb-jev | 既存システム内 |

## 正直な数字（マーケティングと実測の境目）

- **yes/no・choice で Jev は top-2/7 を価格の端数で達成**（GLM-5.3 60.6・Qwen3.8 62.4 等と比較）
- **順序ルーブリック（Score）では誰も当て推量を超えていない**（Jev の9.2が最高だが本番.ready でない）
- **p95 653-693ms が計画すべき数字**（「70ms」は西海岸計測のマーケ数字）
- Laya「50倍速い」= 方法論非公開の単一ポスト。リポジトリ自身の数字だけ再現可能
- OSWorld 2.0: 最良のコンピュータ利用エージェントも長期タスク20.6%。**「Jev はそれを直さない。ループの最遅部（アクション毎のモデル呼び出し）をサブ秒の有界決定で置き換える。完全自律が製品でない。安く速い条件反射が製品」**

## 週末プラン

1. **候補の3特性**: よく呼ばれる・有界な選択肢・間違っても安い
2. **質問を先に書く** — **悪い質問は実務低パフォーマンスの第1位の原因で、完全に自分で制御できる**。良い Noul は証拠を名指し（「既に支払った金の返金を要求しているか」）・悪いのは曖昧（「緊急か?」）
3. 呼ぶ（timeout=2秒）
4. **閾値+エスカレーション**: ≥0.85 自動／≥0.60 フラグ付き／未満人間。**較正済み確率が製品・生の回答ではない。閾値は自分のログから。1日目から全決定の確率をログ**
5. Mac なら kev のローカルレーンを並行

---

## 本ボルト内の位置付け

- **05_Jev カテゴリの「現在地」ノート**: 01_入門〜06_自作 が Jev 単体の理解なのに対し、本記事は**ローンチ7日後の生態系全体**。6_（Together Tev・自作）は Layer 1 の一例、5_（コンテキスト圧縮）は Layer 4/9 の応用、3_（失敗モード）の「価格は補助金の可能性」が独立 evals で検証され「top-2/7・価格の端数」と判明、と各ノートの相互位置が定まる
- **「悪い質問が第1位の原因」** は [[GEN-JEV-003_Jev Engineering実践ガイド 分割と失敗モード|Jev Engineering実践ガイド 分割と失敗モード]]（Jev は文字通りに読む・criteria は instruction の延長）・[[GEN-JEV-002_Jev Engineering 決定と生成を分離するSystem One|Jev Engineering 決定と生成を分離するSystem One]]（質問は選択肢の境界がはっきり分かる説明に）を補強する独立記事からの追証
- **「較正済み確率が製品・閾値は自分のログから」** は [[GEN-JEV-003_Jev Engineering実践ガイド 分割と失敗モード|Jev Engineering実践ガイド 分割と失敗モード]]（RLCD・コストでスケール）・[[GEN-AGT-021_マージゲート4シグナル 信頼スコアの罠とレーン分離|マージゲート4シグナル 信頼スコアの罠とレーン分離]]（エージェントが操作できる信頼に重みを置くな・シャドウモードで導入）と同じ運用原則のエコシステム側からの追証
- **ルーターの3問設計（tier/effort/risky・非対称閾値）** は [[GEN-JEV-002_Jev Engineering 決定と生成を分離するSystem One|Jev Engineering 決定と生成を分離するSystem One]]（ハーネス2層のモデルルーター）の具体実装群。**「risky を Noul で判定して降格に高いバー」** は [[GEN-AGT-021_マージゲート4シグナル 信頼スコアの罠とレーン分離|マージゲート4シグナル 信頼スコアの罠とレーン分離]]（不可逆は人間）・[[GEN-AGT-022_自己改善型AIトレード機械 6段階ループと未解決の6番目|自己改善型AIトレード機械 6段階ループと未解決の6番目]]（kill switch）と同根
- **jev-ultrafast の操作+対象を1リクエスト** は [[GEN-JEV-002_Jev Engineering 決定と生成を分離するSystem One|Jev Engineering 決定と生成を分離するSystem One]]（全質問並行・ブラウザデモ）の詳細。**「DONE は成功の証明でない」** は [[GEN-JEV-003_Jev Engineering実践ガイド 分割と失敗モード|Jev Engineering実践ガイド 分割と失敗モード]]（自信ある回答は実行を証明しない）・[[GEN-AGT-007_Harness Engineering 壊れないAIエージェントの作り方|Harness Engineering 壊れないAIエージェントの作り方]]（センサーが品質を証拠に）と同根
- **Kev/Laya/ローカルレーン** は [[GEN-JEV-006_自作Jevを17ドルでファインチューニング Together Tev|自作Jevを17ドルでファインチューニング Together Tev]] と同じ「ロックイン回避・ローカル代替」層。**「1日目から Jev API 形で書けばローカル vs hosted は環境変数」** は portability の実務則（[[GEN-CCD-019_Lmas講演 Context EngineeringとMemory Systemsの祭具|Lmas講演 Context EngineeringとMemory Systemsの祭具]]）
- **「evals は参照モデルでなく人間ラベルに採点」** は [[GEN-JEV-003_Jev Engineering実践ガイド 分割と失敗モード|Jev Engineering実践ガイド 分割と失敗モード]]（TypeSafe の自己ベンチは2モデルとの一致度に過ぎない）への独立回答
- **agmsg 連携**（[[GEN-OPS-013_agmsg CLIエージェント間メッセージング|agmsg CLIエージェント間メッセージング]] v1.4.x の1通100問）は Layer 8/9（SDK+グルー）の日本発実例として本記事の地図に位置づく

---

## 関連

- Jev 入門（読み順の起点） → [[GEN-JEV-001_Jev入門 System One Modelの日本語解説 npaka|Jev入門 System One Modelの日本語解説 npaka]]
- ガイド／実践／位置付け → [[GEN-JEV-002_Jev Engineering 決定と生成を分離するSystem One|Jev Engineering 決定と生成を分離するSystem One]]・[[GEN-JEV-003_Jev Engineering実践ガイド 分割と失敗モード|Jev Engineering実践ガイド 分割と失敗モード]]・[[GEN-JEV-004_Jevは誰のためのモデルか 汎用Decision Model|Jevは誰のためのモデルか 汎用Decision Model]]
- 自作（Layer 1 の先取り） → [[GEN-JEV-006_自作Jevを17ドルでファインチューニング Together Tev|自作Jevを17ドルでファインチューニング Together Tev]]
- コンテキスト圧縮（Layer 4/9 応用） → [[GEN-JEV-005_Claude Code×Jev コンテキスト91%節約|Claude Code×Jev コンテキスト91%節約]]
- 較正と閾値 → [[GEN-AGT-021_マージゲート4シグナル 信頼スコアの罠とレーン分離|マージゲート4シグナル 信頼スコアの罠とレーン分離]]
- kill switch・権限 → [[GEN-AGT-022_自己改善型AIトレード機械 6段階ループと未解決の6番目|自己改善型AIトレード機械 6段階ループと未解決の6番目]]
- portability（環境変数で上流交換） → [[GEN-CCD-019_Lmas講演 Context EngineeringとMemory Systemsの祭具|Lmas講演 Context EngineeringとMemory Systemsの祭具]]
- agmsg×Jev（グルー層の実例） → [[GEN-OPS-013_agmsg CLIエージェント間メッセージング|agmsg CLIエージェント間メッセージング]]
