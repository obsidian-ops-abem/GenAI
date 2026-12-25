---
doc_id: GEN-OPS-013
title: agmsg CLIエージェント間メッセージング
aliases:
- GEN-OPS-013
- 02_agmsg CLIエージェント間メッセージング
domain: OPS
doc_type: summary
status: active
rev: '1.0'
moc: '[[00_MOC_運用・ガバナンス・インフラ]]'
source_id: '[[GEN-RAW-035_agmsg CLIエージェント間メッセージング（出典）|GEN-RAW-035]]'
related_ids:
- '[[GEN-JEV-002_Jev Engineering 決定と生成を分離するSystem One|GEN-JEV-002]]'
- '[[GEN-JEV-004_Jevは誰のためのモデルか 汎用Decision Model|GEN-JEV-004]]'
- '[[GEN-PRJ-003_ccc関連事例調査 ボルト内の同じアプローチ|GEN-PRJ-003]]'
- '[[GEN-CCD-024_1チャットをエージェントチームへ Opus5 12ステップ|GEN-CCD-024]]'
- '[[GEN-AGT-019_Graph of Loops Claude Code完全システム10リポジトリ|GEN-AGT-019]]'
source: https://x.com/fujibee/status/2083113453674459295
author: fujibee (@fujibee)
repo: https://github.com/fujibee/agmsg
published: 2026-07-31
created: 2026-08-01
tags:
- summary
- tool
- cli-agent
- messaging
- oss
---

# agmsg —— CLI AI エージェント間メッセージング

> [!info] 図番ナビ
> **図番**: `GEN-OPS-013` ｜ **台帳**: [[00_図番管理台帳]] ｜ **MOC**: [[00_MOC_運用・ガバナンス・インフラ]] ｜ **出典**: [[GEN-RAW-035_agmsg CLIエージェント間メッセージング（出典）|GEN-RAW-035]]
> **関連**: [[GEN-JEV-002_Jev Engineering 決定と生成を分離するSystem One|GEN-JEV-002]], [[GEN-JEV-004_Jevは誰のためのモデルか 汎用Decision Model|GEN-JEV-004]], [[GEN-PRJ-003_ccc関連事例調査 ボルト内の同じアプローチ|GEN-PRJ-003]], [[GEN-CCD-024_1チャットをエージェントチームへ Opus5 12ステップ|GEN-CCD-024]]

> **「コミュニティが agmsg に強い輪郭を与えてくれている」** — Claude Code / Codex / opencode 等、CLI で動く AI エージェント間でメッセージをやり取りする OSS。v1.1.12 は機能追加でなく**コミュニティ主導の成熟**を示す。v1.4.x で **Jev（System One 決定モデル）をエージェントチームの同僚にする ext-tool** と**1通に100問まとめ投げ**が可能に。

出典: [[GEN-RAW-035_agmsg CLIエージェント間メッセージング（出典）|agmsg CLIエージェント間メッセージング（出典）]]（fujibee @fujibee, 2026-07-31）／ v1.4.0〜1.4.2 は @fujibee 記事（2026-09-22〜24・Clippings/2026-09-26/ 参照）より追記

---

## 一行で

CLI で動く AI エージェント（Claude Code / Codex / opencode 等）間でメッセージをやり取りするための OSS。エージェント間連携のインフラで、コミュニティによる周辺ツール（可視化・監視）が独立に育つエコシステムを形成。

## v1.1.12 の目玉 = コミュニティ（機能でない）

### 1. opencode モニターモード対応（完全コミュニティ発）
@JulikaAiblinger さんが opencode の監視不在課題を解決:
- **opencode-sentinel** プラグイン自作 → agmsg 側対応も fork で実装 → ADR（設計記録）まで作成
- sentinel がない環境では**従来動きに自動切替**の配慮が最初から

### 2. codex ブリッジ修正（コミュニティの実測が真因特定）
- @8CEVSmSRMT32119 が「動かない・1日潰した」→ note に**コードレベル真因記事**:
  - Windows で起動だけで **29秒**
  - タイムアウト起点が起動後に計算されるため**必ず強制終了**する機序を実測
- これで @fujibee 側の修正は **2行**。報告→修正まで1日。

### 3. メッセージ可視化ツールがコミュニティ製だけで5つに
- **agmsg-bubblelog**（@dreiachse）—— Claude Code×Codex を **LINE 風**に表示
- **agmsg-tui**（rrrrnmtsu）—— Rust ratatui 製、SSH/tmux 内から使用可能
- → 同じメッセージ土台上で**見せ方が独立に育つ**

### 今回の外部貢献（8人分以上）
@Masashi_Ono0611（project_path 検証）/ @chemica_tan（Windows 誤判定2件）/ @otsune（PowerShell 安全な使い方の文書化）

## インストール

```
npx agmsg@latest install --update
```

GitHub: fujibee/agmsg / ショーケース: agmsg.cc

## 設計の教訓

- **「実際に使っている人の実測がなければ直せなかった」** —— Windows 重環境問題は現場の実測が真因特定の鍵
- **コミュニティ発の機能**（opencode 対応）が本家還元される健全な OSS 運営
- メッセージ層と可視化層の分離 —— 「土台は1つ、見せ方は独立に育つ」

## v1.4.x（2026-09）— Jev をチームの同僚に・1通に100問

### v1.4.0: jev ext-tool（Jev をエージェントチームのメンバーに）
- **jev-agent 宛てのメッセージがそのまま Jev API 呼び出しになる** ext-tool
- 安全フックのログ889件を30件ずつ Jev に判定（妥当/過剰/保留）する運用を実証
- 「0.2〜0.3秒で答えるツールに、返事を受け取るために1ターン払うのは高い」が当時の課題

### v1.4.2: 1通に何十問も入る（測定結果つき）
**測定**（公開データセット SST-2[2択]・Banking77[77択]・計測全体で $0.0096=1セント）:
| 条件 | 結果 |
|---|---|
| 2択 100問を1通 | **0.50秒**・正解率99〜100% |
| 77択 45問を1通 | 3秒・正解率87%（39/45）・確信度0.7未満7行を「人が見るべき候補」と名指し |
| 77択 100問 | 断られる（「分けて送って」の1行・**料金なし**・0.3秒） |
| 上限の正体 | 問数でなく**1回の入力合計 ≈6.5万トークン**（選択肢説明を毎問繰り返すため77択は45問で頭打ち） |

**直した3つの問題**:
1. **2問以上なら1問1行で返す**（従来は答えが1行に全部連結し、呼び側が再分解させられた）
2. **壊れた答えが1問あっても全体を失敗にしない**（従来は100問中1問の崩れで100問分が全損。その1問だけ error にし残り99問は返す）
3. **送りすぎたら理由と対処を言う**（従来は「unexpected HTTP 400」のみ）

- **使い方の目安**（jev の USAGE.md に記載）: 選択肢2〜5択なら100問1通でよい／数十択なら40問前後から始め断られたら半分に／断られても無料なので「大きめに投げて半分に」で損しない／**error の行だけ拾って再送すれば残りは捨てなくていい**
- **1.4.2で最も変わった点**: 1ターンのコストは同じでも**その1ターンで受け取れる答えが100個に**。「この50件、jev に聞いといて」というその場のまとめ投げがもとが取れる。889件は従来30通→**9通**
- **教訓**: 「記録に残した形が、そのまま実装の仕様になる」——計測時の記録（OpenRouter の400本文は内側の形だけ残っていた）を仕様通りに読み、実APIで初めて不正になるバグを見つけた。安全面: 返事の1行に改行・制御文字・タブを混ぜない（ターミナル/ログ直流のため）

> **Jev との接続**: [[GEN-JEV-002_Jev Engineering 決定と生成を分離するSystem One|Jev Engineering 決定と生成を分離するSystem One]]・[[GEN-JEV-004_Jevは誰のためのモデルか 汎用Decision Model|Jevは誰のためのモデルか 汎用Decision Model]]。「判断は Jev・生成は LLM」を agmsg チームに組み込む実例。ccc（[[GEN-PRJ-003_ccc関連事例調査 ボルト内の同じアプローチ|ccc関連事例調査 ボルト内の同じアプローチ]]）の査に相当する「軽量判断役」を Jev が担う構成

---

## 本ボルト内の位置付け

マルチエージェント協調の**通信インフラ**。[[GEN-CCD-024_1チャットをエージェントチームへ Opus5 12ステップ|1チャットをエージェントチームへ Opus5 12ステップ]]（サブエージェントチーム）や [[GEN-AGT-019_Graph of Loops Claude Code完全システム10リポジトリ|Graph of Loops Claude Code完全システム10リポジトリ]]（Graph+Loop）で語られるエージェント間連携を、**実際のメッセージパッシング**で支える土台。コミュニティ主導の成熟パターンは、OSS 運営の参考事例として価値。

## 関連

- マルチエージェント協調 → [[GEN-CCD-024_1チャットをエージェントチームへ Opus5 12ステップ|1チャットをエージェントチームへ Opus5 12ステップ]]・[[GEN-AGT-019_Graph of Loops Claude Code完全システム10リポジトリ|Graph of Loops Claude Code完全システム10リポジトリ]]
- エージェント運用基盤 → [[GEN-OPS-002_24時間自走する自律型AIエージェントの設計図|24時間自走する自律型AIエージェントの設計図]]・[[GEN-OPS-001_エージェントファクトリの作り方 ビルダーズガイド|エージェントファクトリの作り方 ビルダーズガイド]]
- Jev（System One 決定モデル） → [[GEN-JEV-002_Jev Engineering 決定と生成を分離するSystem One|Jev Engineering 決定と生成を分離するSystem One]]・[[GEN-JEV-004_Jevは誰のためのモデルか 汎用Decision Model|Jevは誰のためのモデルか 汎用Decision Model]]
- herdr+agmsg での開発実例 → [[GEN-OPS-016_herdr+agmsgでintent-cli開発 スレッド分離オーケストレーション|herdr+agmsgでintent-cli開発 スレッド分離オーケストレーション]]
