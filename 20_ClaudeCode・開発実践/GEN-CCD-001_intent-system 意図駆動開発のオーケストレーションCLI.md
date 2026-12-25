---
doc_id: GEN-CCD-001
title: intent-system 意図駆動開発のオーケストレーションCLI
aliases:
- GEN-CCD-001
- 01_intent-system 意図駆動開発のオーケストレーションCLI
domain: CCD
secondary_domains:
- OPS
doc_type: summary
status: active
unread: true
rev: '1.0'
moc: '[[00_MOC_ClaudeCode・開発実践]]'
source_id: '[[GEN-RAW-013_intent-system v0.6.0（出典）|GEN-RAW-013]]'
related_ids:
- '[[GEN-AGT-020_自己レビューエージェントのGraph設計 Anthropicメソッド|GEN-AGT-020]]'
- '[[GEN-PRJ-003_ccc関連事例調査 ボルト内の同じアプローチ|GEN-PRJ-003]]'
- '[[GEN-PRJ-002_ccc-forgejo-actions自動配備|GEN-PRJ-002]]'
- '[[GEN-AGT-008_ループエンジニアリング14ステップ|GEN-AGT-008]]'
- '[[GEN-AGT-001_LOOP vs GRAPH vs HARNESS ENGINEERING|GEN-AGT-001]]'
source: https://github.com/J-Tech-Japan/intent-system/releases/tag/v0.6.0
created: 2026-07-29
tags:
- 記事まとめ
- AI
- agent-engineering
- oss
- loop
---

# intent-system: 意図駆動開発のオーケストレーションCLI (v0.6.0 / v0.6.2更新)

> [!info] 図番ナビ
> **図番**: `GEN-CCD-001` ｜ **台帳**: [[00_図番管理台帳]] ｜ **MOC**: [[00_MOC_ClaudeCode・開発実践]] ｜ **出典**: [[GEN-RAW-013_intent-system v0.6.0（出典）|GEN-RAW-013]]
> **関連**: [[GEN-AGT-020_自己レビューエージェントのGraph設計 Anthropicメソッド|GEN-AGT-020]], [[GEN-PRJ-003_ccc関連事例調査 ボルト内の同じアプローチ|GEN-PRJ-003]], [[GEN-PRJ-002_ccc-forgejo-actions自動配備|GEN-PRJ-002]], [[GEN-AGT-008_ループエンジニアリング14ステップ|GEN-AGT-008]]

> [!info] 出典
> [J-Tech-Japan/intent-system](https://github.com/J-Tech-Japan/intent-system) v0.6.0リリース（GitHub、Apache-2.0）。v0.6.2（2026-08）のガイド修正（G555/G556/G557）を追記
> 詳細メタデータ: [[GEN-RAW-013_intent-system v0.6.0（出典）|intent-system v0.6.0（出典）]]・v0.6.2 リリースノート（Clippings → 処理済みフォルダへ移動済み・本ノートに統合）

GitHub上で「意図駆動開発（intent-driven development）」を回すための決定論的な支援ツール（CLI名: `intent-cli`）。C#/.NET 10、日英両方のドキュメントを持つ。

## 設計思想: AIを運転席に残したまま暴走させない

このツール自体は Claude や Copilot などのAIエージェントを**一切起動しない**（"intent-cli never launches Claude, Codex, or any other AI provider"）。代わりに、AIエージェント側が「今どのフェーズにいて、次に何を決めるべきか」をこのツールに問い合わせ、明示的で検査可能なコマンドを通じて状態を管理する。AIエージェントは常に運転席にあり、intent-cliは地図・信号機の役割に徹する、という位置づけ。

## v0.6.0の変更点

| 項目 | 内容 |
|---|---|
| オーケストレーションモデル | 試験的だった「4スレッド・メッセージ型オーケストレーション」が正式な推奨デフォルトに昇格。タイマーループ型も引き続き完全サポート |
| チーム運用ガイダンス | ターミナルワークスペースの立ち上げ手順、デザインスレッドによる監督権限の境界、セッションの生存周期と再起動時の再武装ルールを明文化 |
| 停滞検知の完成（3種新規） | `backlog-ready-idle`（作業が空のまま既定45分放置）／`blocked-label-drift`（ブロック状態とGitHubラベルの不整合）／`repair-stalled`（修復PRが180分動かず昇格対象に） |
| 新コマンド | `automation runs-audit`（実行ログの整合性検証）／`queue priority-drift`（優先度分類の監視）／`automation issue-block`（ブロック状態のGitHub標準化） |
| データ永続性 | `queue-state.json`への同時書き込みで項目が丸ごと消える問題を修正。古い状態の読み込みを検出して再適用し、意図しない削除は書き込み自体を中止する |
| 廃止された手作業 | タイトル規約の手動確認、ドメイン情報の重複記載、キューステートの手編集、停滞修復の手動通知——これらが不要に |

**破壊的変更が3点**: `stalled-work`のレポート形式、修復ラベルの判定方法、クロスドメイン検証の挙動。

```bash
dotnet tool install -g JTechJapan.IntentSystem.Cli --version 0.6.0
```

## v0.6.2（2026-08）— 実運用インシデント3件からのガイド修正

v0.6.2 は CLI 表面を変えないパッチリリース（G555/G556/G557）。いずれも「同日に起きた3件のフィールドインシデント」を踏まえたガイド修正で、**プロセスを直すのでなくコードを生んだプロセスを直す**（[[GEN-AGT-020_自己レビューエージェントのGraph設計 Anthropicメソッド|自己レビューエージェントのGraph設計 Anthropicメソッド]] と同思想）系譜。

### G555: 共有マシン上のクロスプロジェクト分離
- **インシデント**: 複数プロジェクトチームが同一マシンで稼働中、あるプロジェクトの設計スレッドが**別プロジェクトの資源を破損**。運用者が手動介入せざるを得なかった
- **修正**: `guide orchestrator-thread` にクロスプロジェクト分離セクション追加。監督スレッドが操作できる**対象**を自チームのものに限定（操作の**種類**は制限せず・監督権限境界は不変）
- **重要な原則**:
  - **帰属確認を変異の前に**（Mutation before attribution）— 鍵注入・プロセス kill・ワークスペース再構築の前に、4キー（ワークスペースラベル・pane cwd・プロセス cwd・agmsg `(team, role)` 命名）で所有権を確立。**検証不能な帰属は読取のみ**（見る・報告する・エスカレートする・推測で変異させない）
  - **チーム毎に1ワークスペース**（チーム名ラベル・再利用・流用禁止）・チーム専用ロールフォルダ
  - **非破壊リカバリ** — 別プロジェクトの破損成果物は保存・退避（壊れた成果物も所有者の証拠）。自分のものは新規再構築。**リカバリは cleanup でなく recreate がデフォルト**

> **ccc との接続**: G555 は ccc の5ロール（采/計/作/査/析）が Forgejo Actions 等で並列稼働する場合の**チーム間分離**に直接関連。「検証不能な帰属は読取のみ」「リカバリは cleanup でなく recreate」は ccc の権限境界設計の指針。[[GEN-PRJ-003_ccc関連事例調査 ボルト内の同じアプローチ|ccc関連事例調査 ボルト内の同じアプローチ]] 参照

### G556: 検証済み生存確認 — 起動報告 ≠ 準備完了
- **インシデント**: 2つの codex エージェントが起動完了報告を送り**数秒後に死亡**（共有リモート app-server が websocket transport reset で消失・両 TUI がシェルプロンプトへ落下）。監督設計スレッドは「起動報告待ち」のまま全エージェントが既に死亡
- **修正**: ロールは起動報告到着後 **かつ settle delay 後**に3つが全て pass した時にプロビジョニング完了とする: ① pane が agent TUI をホストしている（pane を読む・**メッセージは過去についての主張・pane が ground truth**）② agmsg ping-pong 往復が**今**成功 ③ codex の bridge が安定 app-server 接続で武装済み
- **settle delay は負荷のかかる部品**: 失敗は報告の数秒後に起きるので即時再チェックは報告が述べた瞬間を再観察するだけ
- **早期死亡は正常モード**: TUI がシェルプロンプトへ退出（transport reset 後・再開ヒントを残すのが典型）。その pane は普通の端末に見えるため dialog-only scan が見逃す。失敗時は**再報告を待たず再チェック・リカバリ**（死んだエージェントは何も送らないので待つのは永遠に待つこと）

> **ccc との接続**: G556 の「報告は過去についての主張・pane/実機が ground truth」「検証不能なら読取のみ」「早期死亡は正常モード」は、ccc の査の検証（実機ホスト接続を伴う事後独立検証）・伝言ゲーム問題（報告が伝言で厳密さを失う）に直接対応。[[GEN-PRJ-002_ccc-forgejo-actions自動配備|ccc-forgejo-actions自動配備]] の9件目メタ誤りと同根。

### G557: テスト/リリースフローのホットフィックス
（G555/G556 の修正自体が生んだ失敗を閉じるもの。詳細は v0.6.2 リリースノート参照）

## 所感・関連

- [[GEN-AGT-008_ループエンジニアリング14ステップ|ループエンジニアリング14ステップ]] の理論がそのまま実装として出てきた印象。特に「状態ファイル」（`queue-state.json`の永続化・整合性保護）、「Ralph Wiggumループ（静かに失敗するループ）」への対策（停滞検知3種）、「人間の承認ゲート」（AIを運転席に残しintent-cli自身はAIを起動しない設計）が具体的に対応している
- `blocked-label-drift`（内部状態とGitHubラベルの不整合検知）は、状態を単一のソースオブトゥルースに保つ工夫として実務的
- 4スレッド・メッセージ型オーケストレーションが「タイマーループ型」に代わる新デフォルトになった、という変遷自体が、ループ設計のトレードオフ（イベント駆動 vs 定期実行）の実例として参考になる

## 次にやること

- [ ] 実際に `intent-cli` を試し、停滞検知の設定（`backlog-ready-idle`の45分など）が自分のワークフローに合うか確認する
- [ ] このボルトの `log.md`（状態ファイル）と `queue-state.json` の設計思想を比較する
- [ ] v0.6.2 の G555/G556（クロスプロジェクト分離・検証済み生存確認）を ccc 運用へ反映

関連: [[index]] / [[GEN-AGT-008_ループエンジニアリング14ステップ|ループエンジニアリング14ステップ]] / [[GEN-AGT-001_LOOP vs GRAPH vs HARNESS ENGINEERING|LOOP vs GRAPH vs HARNESS ENGINEERING]] / [[GEN-PRJ-003_ccc関連事例調査 ボルト内の同じアプローチ|ccc関連事例調査 ボルト内の同じアプローチ]] / [[GEN-OPS-016_herdr+agmsgでintent-cli開発 スレッド分離オーケストレーション|herdr+agmsgでintent-cli開発 スレッド分離オーケストレーション]]（intent-cli 自身での dogfooding 実例）
