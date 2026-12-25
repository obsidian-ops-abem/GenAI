---
doc_id: GEN-JEV-003
title: Jev Engineering実践ガイド 分割と失敗モード
aliases:
- GEN-JEV-003
- 03_Jev Engineering実践ガイド 分割と失敗モード
domain: JEV
secondary_domains:
- AGT
doc_type: summary
status: active
rev: '1.0'
moc: '[[00_MOC_決定モデル_Jev]]'
source_id: '[[GEN-RAW-110_Jev Engineering実践ガイド 分割と失敗モード（出典）|GEN-RAW-110]]'
related_ids:
- '[[GEN-JEV-002_Jev Engineering 決定と生成を分離するSystem One|GEN-JEV-002]]'
- '[[GEN-AGT-021_マージゲート4シグナル 信頼スコアの罠とレーン分離|GEN-AGT-021]]'
- '[[GEN-LLM-006_Everything Fable 5 Mythosクラスとプロンプトガイド|GEN-LLM-006]]'
- '[[GEN-CCD-004_Stop Vibe Coding Spec駆動開発の5ブロック|GEN-CCD-004]]'
- '[[GEN-AGT-022_自己改善型AIトレード機械 6段階ループと未解決の6番目|GEN-AGT-022]]'
source: https://x.com/eng_khairallah1/status/2102767762829447540
author: Khairallah（@eng_khairallah1）
published: 2026-09-18
created: 2026-09-24
tags:
- summary
- ai
- jev
- system-one
- agent-design
- harness
- calibration
---

# Jev Engineering 実践ガイド — 分割と失敗モード

> [!info] 図番ナビ
> **図番**: `GEN-JEV-003` ｜ **台帳**: [[00_図番管理台帳]] ｜ **MOC**: [[00_MOC_決定モデル_Jev]] ｜ **出典**: [[GEN-RAW-110_Jev Engineering実践ガイド 分割と失敗モード（出典）|GEN-RAW-110]]
> **関連**: [[GEN-JEV-002_Jev Engineering 決定と生成を分離するSystem One|GEN-JEV-002]], [[GEN-AGT-021_マージゲート4シグナル 信頼スコアの罠とレーン分離|GEN-AGT-021]], [[GEN-LLM-006_Everything Fable 5 Mythosクラスとプロンプトガイド|GEN-LLM-006]], [[GEN-CCD-004_Stop Vibe Coding Spec駆動開発の5ブロック|GEN-CCD-004]]

> **「Jev は賢い if 文」。テキストを作る→LLM・選ぶ/スコア/yes-no→Jev・正確なルール→コードの3バケット。confidence は RLCD で較正されており、アクション毎に間違いのコストで閾値をスケール（元に戻せないものは高バー+人間確認）。失敗モード6種（文字通りに読む・計算不能・日付はテキスト・context rot・世界知識なし・state は敵対扱いでない）と正直なスコアカード（67.8%・自己運営・「ハルシネーション不能」の狭さ）が検証の要。**

出典: [[GEN-RAW-110_Jev Engineering実践ガイド 分割と失敗モード（出典）|Jev Engineering実践ガイド 分割と失敗モード（出典）]]（@eng_khairallah1, 2026-09-18。本文はクリップ全文を使用。@0xMovez の [[GEN-JEV-002_Jev Engineering 決定と生成を分離するSystem One|Jev Engineering 決定と生成を分離するSystem One]] と同主題の別著者版・失敗モードとスコアカードが本格的に差分）

---

## 一行で

@eng_khairallah1（Loop Engineering 実戦・Graph Architect ロードマップの著者）による Jev ビルドガイド。3バケット分割・3プリミティブの実務詳細・confidence ゲーティング・カスケード構築に加え、**他のバイラルスレッドが飛ばした失敗モード6種と正直なスコアカード**を提供。

## 05_Jev Engineering（@0xMovez版）からの主な差分

| 項目 | 本記事の追加知見 |
|---|---|
| **RLCD** | 較正の根拠。人間の選好でなく結果に対して確率を最適化 → confidence は集合的に意味を持つ |
| **confidence 設計** | グローバル閾値でなく**アクション毎にコストでスケール**。読取専用=低バー・不可逆=高バー+人間確認 |
| **失敗モード6種** | 文字通り読む・計算不能・日付=テキスト・context rot・世界知識なし・**state は敵対扱いでない（プロンプトインジェクション面）** |
| **スコアカード** | 67.8%（自己評価・コンセンサスラベル問題・「ハルシネーション不能」は構成による主張） |
| **プロンプトインジェクション** | 「ユーザー制御コンテンツが state に入るなら、それが脅威モデル」 |
| **カスケードの経済** | 最大の節約は「安いモデル」でなく**モデルを完全にスキップする純コード分岐** |

## 核心 — 分割とカスケード

- **3バケット**: テキスト生成→LLM ／ 選択・スコア・yes-no→Jev ／ 正確なルール→コード
- **カスケード**: 1分岐は純コード（モデル不触）・1分岐は専門 LLM・1分岐は人間。**「Jev はどのリクエストがフロンティアモデルに値するかを決める」**
- **全部一度に聞く**: 質問は並行実行。10問目は時間ほぼゼロ。**LLM で培った「安い呼び出し→フォローアップ」の直感が反転**。13問バッチ=1問ずつより12倍安く10倍速い

## 実務ディテール

- **Choice は最大255オプション**。全リストを渡す。**必ず other を追加**
- **Noul の数字そのものが信念**（confidence フィールドなし）
- **モデル版をピン**。jev-latest は無言で移動し閾値調整が全部崩れる
- **制限**: state+全質問 64K / state+最長1質問 32K トークン
- **診断**: probabilities がフラット = state から選択肢が区別できない（criteria が悪い）
- **ログ**: 全決定でモデル版・確率・confidence を記録（$0.0004/件の層でログが薄いと事故が再構成不能）

## 失敗モード6種（検証の要）

1. **文字通りに読む** — 否定・暗黙条件は額面通り。「本当はこう意味だった」と説明したら、それが instructions の欠けた半分
2. **計算機でない** — カウント誤差は対象サイズで増大。コードで反復・1項目1 Noul
3. **日付はテキスト** — 先後・間隔・ウィンドウはコードへ。抽出は列挙 Choice
4. **Context rot** — 不要材料で state が埋まると精度低下。**コードでフィルタしてから送る**
5. **世界知識なし** — state の組み立て側が Jev の世界を決める。**弱いソース=悪い材料の well-calibrated な判断**
6. **state は敵対扱いでない** — 分類を自己主張するテキストが回答を動かせる。ユーザー制御コンテンツ=脅威モデル

## 正直なスコアカード

- **67.8%**（ミッドティアフロンティア同率・トップより下）だが**コスト1/200・レイテンシ1/50**
- その列は精度でない（2フロンティアモデルのコンセンサス一致度・TypeSafe 自身が明記）
- 自己運営・独立再現なし。**自分のトラフィックで評価してから信用するな**
- 「ハルシネーション不能」= スキーマ外の値を返せないだけ。**誤った妥当な値は返せる**
- 価格は補助金の可能性あり

---

## 本ボルト内の位置付け

- **@0xMovez 版 [[GEN-JEV-002_Jev Engineering 決定と生成を分離するSystem One|Jev Engineering 決定と生成を分離するSystem One]] の補完**: 05_は10ステップのセットアップ中心、本記事は**失敗モード・スコアカード・インジェクション面**で実務評価を深める。両者で Jev Engineering の表裏
- **「confidence は集合的に意味を持つ・コストでスケール」** は [[GEN-AGT-021_マージゲート4シグナル 信頼スコアの罠とレーン分離|マージゲート4シグナル 信頼スコアの罠とレーン分離]] と対話する知見。マージゲート論は「エージェントが操作できる信頼スコアに最大重みを置くな」だったが、RLCD 較正前提なら「confidence はルーティング根拠として使える。ただし**不可逆には根拠にならない**」と条件付きで整合
- **「state は敵対扱いでない」** は [[GEN-LLM-006_Everything Fable 5 Mythosクラスとプロンプトガイド|Everything Fable 5 Mythosクラスとプロンプトガイド]]（classifier によるプロンプトインジェクション耐性）の Jev 側の穴。**安い決定層に既存の安全分類を移す時の脅威モデル**
- **「最大の節約はモデルをスキップする純コード」** は [[GEN-CCD-004_Stop Vibe Coding Spec駆動開発の5ブロック|Stop Vibe Coding Spec駆動開発の5ブロック]]（Constraints で事前に no を言う）・[[GEN-AGT-022_自己改善型AIトレード機械 6段階ループと未解決の6番目|自己改善型AIトレード機械 6段階ループと未解決の6番目]]（正確なルールはコード）と同根
- **「全部一度に聞く・LLM の直感が反転」** は並行評価の設計転換。[[GEN-JEV-002_Jev Engineering 決定と生成を分離するSystem One|Jev Engineering 決定と生成を分離するSystem One]] の「質問追加で応答時間ほぼ不変」を実務言語で強化
- **TypeSafe 創業者 Diogo Almeida（RLHF・InstructGPT 共同発明者）** — InstructGPT を作った側が「小さな判断に生成 AI は要るのか」へ逆方向から解く、という系譜は [[GEN-AGT-003_AIエージェントの正体はプロンプトだった|AIエージェントの正体はプロンプトだった]] の文脈と接続
- **context rot** は [[GEN-CCD-013_Context Engineering Claude Codeの文脈設計|Context Engineering Claude Codeの文脈設計]]（削除優先）・[[GEN-CCD-017_Memory Engineering 最も見過ごされる層|Memory Engineering 最も見過ごされる層]]（S/N 比崩壊）と同課題の Jev 側表現

---

## 関連

- @0xMovez 版ガイド（表裏） → [[GEN-JEV-002_Jev Engineering 決定と生成を分離するSystem One|Jev Engineering 決定と生成を分離するSystem One]]
- 信頼スコアの罠（confidence 論の対話相手） → [[GEN-AGT-021_マージゲート4シグナル 信頼スコアの罠とレーン分離|マージゲート4シグナル 信頼スコアの罠とレーン分離]]
- インジェクション耐性（classifier 3層） → [[GEN-LLM-006_Everything Fable 5 Mythosクラスとプロンプトガイド|Everything Fable 5 Mythosクラスとプロンプトガイド]]
- 正確なルールはコード → [[GEN-AGT-022_自己改善型AIトレード機械 6段階ループと未解決の6番目|自己改善型AIトレード機械 6段階ループと未解決の6番目]]
- 削除優先・context rot → [[GEN-CCD-013_Context Engineering Claude Codeの文脈設計|Context Engineering Claude Codeの文脈設計]]
- kill switch はコードで → [[GEN-CCD-026_Claudeはorchestrator専念 hook強制の分業|Claudeはorchestrator専念 hook強制の分業]]
- S/N 比崩壊 → [[GEN-CCD-017_Memory Engineering 最も見過ごされる層|Memory Engineering 最も見過ごされる層]]
