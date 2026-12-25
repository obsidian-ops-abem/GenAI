---
doc_id: GEN-CCD-012
title: Claude Codeの6層アーキテクチャ ダムループ
aliases:
- GEN-CCD-012
- 05_Claude Codeの6層アーキテクチャ ダムループ
domain: CCD
secondary_domains:
- DEV
doc_type: summary
status: active
rev: '1.0'
moc: '[[00_MOC_ClaudeCode・開発実践]]'
source_id: '[[GEN-RAW-058_Claude Code 6層アーキテクチャ（出典）|GEN-RAW-058]]'
related_ids:
- '[[GEN-AGT-004_Agent Harness vs Loop vs Graph Engineering|GEN-AGT-004]]'
- '[[GEN-CCD-013_Context Engineering Claude Codeの文脈設計|GEN-CCD-013]]'
- '[[GEN-CCD-024_1チャットをエージェントチームへ Opus5 12ステップ|GEN-CCD-024]]'
- '[[GEN-AGT-019_Graph of Loops Claude Code完全システム10リポジトリ|GEN-AGT-019]]'
- '[[GEN-OPS-015_ephemeral-sandbox 並列エージェント用OSSサンドボックス基盤|GEN-OPS-015]]'
source: https://x.com/DailyDoseOfDS_/status/2083485406780346464
author: Daily Dose of Data Science (@DailyDoseOfDS_) / Avi Chawla (@_avichawla)
published: 2026-05-02
created: 2026-08-02
tags:
- summary
- ai
- claude-code
- harness
- architecture
---

# Claude Code の6層アーキテクチャと「ダムループ」

> [!info] 図番ナビ
> **図番**: `GEN-CCD-012` ｜ **台帳**: [[00_図番管理台帳]] ｜ **MOC**: [[00_MOC_ClaudeCode・開発実践]] ｜ **出典**: [[GEN-RAW-058_Claude Code 6層アーキテクチャ（出典）|GEN-RAW-058]]
> **関連**: [[GEN-AGT-004_Agent Harness vs Loop vs Graph Engineering|GEN-AGT-004]], [[GEN-CCD-013_Context Engineering Claude Codeの文脈設計|GEN-CCD-013]], [[GEN-CCD-024_1チャットをエージェントチームへ Opus5 12ステップ|GEN-CCD-024]], [[GEN-AGT-019_Graph of Loops Claude Code完全システム10リポジトリ|GEN-AGT-019]]

> **Claude Code は CLI でなく6層システム。モデルはループ内の1ノードに過ぎず、ループ自体は意図的にシングルスレッドの「ダムループ」。全インテリジェンスは周囲のレイヤー（ハーネス）にある。コンテキストは95%到達で要約でなく構造化抽出、マルチエージェントは worktree 隔離。**

出典: [[GEN-RAW-058_Claude Code 6層アーキテクチャ（出典）|Claude Code 6層アーキテクチャ（出典）]]（@DailyDoseOfDS_ 日本語訳 / 参照元 Avi Chawla @_avichawla 2026-05-02。本文はクリップ全文＋コメントを使用）

---

## 一行で

Claude Code の内部構造を6層（入力 / 知識 / 実行 / 統合 / マルチエージェント / 観測可能性）で図解し、中心のマスターエージェントループが「意図的にダムなシングルスレッド」で全インテリジェンスがハーネス側にあることを示す解説。

## 6層（核心）

| # | 層 | 役割 | 要点 |
|---|---|---|---|
| 1 | **入力** | セッション管理・権限ゲーティング・YAML信頼ティア | モデルに到達する前に処理 |
| 2 | **知識** | スキルレジストリ・コンテキストコンプレッサー・タスクグラフ・クロスセッションメモリ | **ウェイトの外でハーネスの知性が生きる場所** |
| 3 | **実行** | ツール毎の型付きハンドラーレジストリ（bash/read/write/grep/glob/revert）・ストリーミング並行・プロンプトキャッシュ（約10%コスト） | ツールディスパッチ |
| 4 | **統合** | MCPランタイム（FS/git/カスタム）・ツールは内向き登録・メモリは agent_memory.md へ外向き永続化 | 外部サーバー接続 |
| 5 | **マルチエージェント** | サブエージェント + エージェントチーム（**最も過小評価**） | 2レベルの並列性 |
| 6 | **観測可能性** | ライフサイクルフック付きイベントバス・バックグラウンドエグゼキューター | 完全な監査トレイル |

## コンテキストコンプレッサー（層2の核心）

- コンテキストウィンドウが**約95%到達**で作動する**5層カスケード**
- ChatGPTのように会話を要約するのではなく、**ファイルパス・コードスニペット・エラーヒストリーへ構造化抽出**を実行しつつ冗長ツール出力を剪定
- 目標: コンテキストを小さくするのでなく**使用可能に保つ**こと

> @DevCalledFede（コメント）: /compact は自由形式指示を受け付けるので、閾値発火前に何を残すか操れる。サブエージェントは自身のウィンドウで動くので、大きな読みがメインに触れない
>
> @aditya_sarade14（コメント）: 「95% → 要約でなく構造化抽出」は多くの解説が飛ばす部分。自分のエージェントツール構築で痛学。**plain summarizing は本当に重要なファイルパスとエラー履歴を失う。pruning beats summarizing**

## マルチエージェント層（層5）— 2レベルの並列性

### サブエージェント
- セッション内の軽量ワーカー。独自コンテキストウィンドウ
- 焦点を絞ったタスク（コードベース検索・ファイルツリー探索）→ 結果を親に返す
- **互いに通信不可・サブエージェント生成不可**。厳格な親子階層

### エージェントチーム
- 1セッションがチームリーダー → 独立チームメンバー生成
- 各メンバー = 独自コンテキストウィンドウを持つ**完全な Claude Code インスタンス**
- リーダーがタスクをサブタスクに分解・割当・進捗監視
- 調整2メカニズム: **共有タスクリスト（ディスク上 JSON）** + **ピアツーピアメッセージングのメールボックス**
- 各メンバーは **git worktree 分離**（独自ブランチの別ワーキングディレクトリ・同一リポジトリ履歴）
  - コードベース重複部分への書き込みでもファイル競合なし
  - 変更のない worktree は自動クリーンアップ。変更あるものはマージ前・人間レビュー用に永続化

## マスターエージェントループ（中心・ダムループ）

- 6層の中心。コンテキスト組み立て → モデル呼出 → ツールリクエスト受領 → 実行 → 結果フィードバック → 繰り返し。各イテレーション = 1ターン
- **意図的にシングルスレッド**。全インテリジェンスは周囲のレイヤーにあり、ループロジックにない
- Anthropic はこれを**「ダムループ」**と呼ぶ: モデルが推論し、ハーネスが仲介する

## コメントの実務知見

- **@Elev_30**: 層6（観測可能性）こそ誰もブックマークしないが、実仕事に近づくかを決める層。「ループはイベントバスと同等に監査可能」。真の問い: バスは権限ゲートで拒否されたコールも記録するか、実行されたものだけか?
- **@lfrodriguesit**: だから「より良いモデルを使う」はポイントを外す。**エージェントアーキテクチャが競争優位になりつつある**
- **@MartineliAi**: 「ダムループ」の枠組みが最良。意図的シングルスレッド、知性は全て周囲のレイヤーに

---

## 本ボルト内の位置付け

- **「モデルはループ内の1ノード」「ダムループ」** は [[GEN-AGT-004_Agent Harness vs Loop vs Graph Engineering|Agent Harness vs Loop vs Graph Engineering]] の Harness（環境・インフラ）・Loop（制御フロー）の分離を、Claude Code の実装として具体化。Harness 6要素（Context Injection / Action Surfaces / Persistence / Execution Control / Safety / Observability）がほぼ1:1で6層に対応
- **コンテキスト圧縮 = pruning beats summarizing** は [[GEN-CCD-013_Context Engineering Claude Codeの文脈設計|Context Engineering Claude Codeの文脈設計]]（削除優先・段階的開示・サブエージェント委譲）の実装詳細。本ボルトの Ingest/Query でも要約でなく構造化抽出（frontmatter・Wikilink・index）を保つ方針と整合
- **worktree 分離** は [[GEN-CCD-024_1チャットをエージェントチームへ Opus5 12ステップ|1チャットをエージェントチームへ Opus5 12ステップ]]（構造的深さキャップ・ワーカー隔離）・[[GEN-AGT-019_Graph of Loops Claude Code完全システム10リポジトリ|Graph of Loops Claude Code完全システム10リポジトリ]]（worktree隔離）・[[GEN-OPS-015_ephemeral-sandbox 並列エージェント用OSSサンドボックス基盤|ephemeral-sandbox 並列エージェント用OSSサンドボックス基盤]]（並列隔離基盤）と同系の並列隔離
- **イベントバス・観測可能性** は本ボルトの `log.md`（全操作を1行追記）と同じ監査トレイル思想。AIのアクションと決定の完全記録
- **「エージェントアーキテクチャが競争優位」** は本ボルトの存在意義そのもの（Claude Code + Obsidian のハーネスを運用）
- 「ダムループ・シングルスレッド」は Graph の checker node（[[GEN-AGT-005_Graph Engineering 入門 What It Is|Graph Engineering 入門 What It Is]]）や verifier（[[GEN-AGT-020_自己レビューエージェントのGraph設計 Anthropicメソッド|自己レビューエージェントのGraph設計 Anthropicメソッド]]）が「ループの外」にあることの根拠

---

## 関連

- Harness/Loop/Graph 3層（6層はHarnessの具体化） → [[GEN-AGT-004_Agent Harness vs Loop vs Graph Engineering|Agent Harness vs Loop vs Graph Engineering]]
- Context Engineering（pruning beats summarizing） → [[GEN-CCD-013_Context Engineering Claude Codeの文脈設計|Context Engineering Claude Codeの文脈設計]]
- サブエージェント・worktree 隔離 → [[GEN-CCD-024_1チャットをエージェントチームへ Opus5 12ステップ|1チャットをエージェントチームへ Opus5 12ステップ]]
- 並列隔離基盤 → [[GEN-OPS-015_ephemeral-sandbox 並列エージェント用OSSサンドボックス基盤|ephemeral-sandbox 並列エージェント用OSSサンドボックス基盤]]
- checker node / verifier はループの外 → [[GEN-AGT-005_Graph Engineering 入門 What It Is|Graph Engineering 入門 What It Is]]
