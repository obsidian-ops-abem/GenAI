---
doc_id: GEN-LLM-003
title: Langflow ビジュアルAIワークフロービルダー
aliases:
- GEN-LLM-003
- 04_Langflow ビジュアルAIワークフロービルダー
domain: LLM
doc_type: summary
status: active
unread: true
rev: '1.0'
moc: '[[00_MOC_LLM・RAG・メモリ]]'
source_id: '[[GEN-RAW-015_langflow-ai langflow（出典）|GEN-RAW-015]]'
related_ids:
- '[[GEN-AGT-011_Graph Engineering エージェントを行列から解放する|GEN-AGT-011]]'
- '[[GEN-ENG-001_MIXI新卒技術研修セキュリティ研修まとめ|GEN-ENG-001]]'
- '[[GEN-AGT-001_LOOP vs GRAPH vs HARNESS ENGINEERING|GEN-AGT-001]]'
- '[[GEN-LLM-002_LangChain エージェント・エンジニアリング・プラットフォーム|GEN-LLM-002]]'
source: https://github.com/langflow-ai/langflow
created: 2026-07-29
tags:
- 記事まとめ
- AI
- agent-engineering
- oss
- mcp
---

# Langflow ビジュアルAIワークフロービルダー

> [!info] 図番ナビ
> **図番**: `GEN-LLM-003` ｜ **台帳**: [[00_図番管理台帳]] ｜ **MOC**: [[00_MOC_LLM・RAG・メモリ]] ｜ **出典**: [[GEN-RAW-015_langflow-ai langflow（出典）|GEN-RAW-015]]
> **関連**: [[GEN-AGT-011_Graph Engineering エージェントを行列から解放する|GEN-AGT-011]], [[GEN-ENG-001_MIXI新卒技術研修セキュリティ研修まとめ|GEN-ENG-001]], [[GEN-AGT-001_LOOP vs GRAPH vs HARNESS ENGINEERING|GEN-AGT-001]], [[GEN-LLM-002_LangChain エージェント・エンジニアリング・プラットフォーム|GEN-LLM-002]]

> [!info] 出典
> [langflow-ai/langflow](https://github.com/langflow-ai/langflow)（GitHub、MITライセンス）
> 詳細メタデータ: [[GEN-RAW-015_langflow-ai langflow（出典）|langflow-ai langflow（出典）]]

AIエージェント・ワークフローを画面上でビジュアルに組み、そのままAPIやMCPサーバーとしてデプロイできるOSSプラットフォーム。ノードをドラッグ＆ドロップで繋いでLLMパイプラインを作るタイプのツールで、[[GEN-AGT-011_Graph Engineering エージェントを行列から解放する|Graph Engineering エージェントを行列から解放する]] の文脈で言えば「Graph層（ノード・エッジ・分岐・合流）をコードを書かずに視覚的に組む道具」に当たる。

## 主要機能

| 機能 | 内容 |
|---|---|
| ビジュアルビルダー | 画面上でワークフローを組んで即座に反復できる |
| ソースコードアクセス | 各コンポーネントをPythonでカスタマイズできる（ブラックボックスにしない） |
| インタラクティブプレイグラウンド | ステップ単位でリアルタイムにテストできる |
| マルチエージェント・オーケストレーション | 会話管理・検索機能つきで複数エージェントを組める |
| API/MCPサーバー化 | 組んだフローをJSONエクスポートするか、そのままAPI／MCPサーバーとしてデプロイできる |
| オブザーバビリティ | LangSmith、LangFuseなどと統合してトレースを確認できる |
| エンタープライズ対応 | セキュリティ・スケーラビリティを考慮した構成が可能 |

## アーキテクチャ

- バックエンド: Python（約65%）
- フロントエンド: TypeScript／JavaScript（合わせて約35%）
- ライセンス: MIT（商用利用・改変・再配布が自由）

## 使い方

**ローカル実行**
```bash
uv pip install langflow -U
uv run langflow run
# http://127.0.0.1:7860 でアクセス
```

**Docker**
```bash
docker run -p 7860:7860 langflowai/langflow:latest
```

Windows/macOS向けの依存関係内包型デスクトップアプリ（Langflow Desktop）も提供されている。

## 規模感（2026-07-29時点）

| 指標 | 値 |
|---|---|
| スター | 約15.2万 |
| フォーク | 約9,600 |
| オープンイシュー | 225件 |
| プルリクエスト | 750件 |
| リリース | 300以上（最新 v1.10.2） |

## 対象ユーザー

AI/LLM統合が必要な開発者、ノーコード/ローコードでエージェントを組みたい人、エンタープライズ規模のAIワークフローを構築したい組織、幅広いスキルレベルのコントリビューター。

## 所感・関連

- [[GEN-AGT-011_Graph Engineering エージェントを行列から解放する|Graph Engineering エージェントを行列から解放する]] の主張——「グラフは手描きせず、目的の記述からシステム自身に組ませる方向へ向かう」——とは逆に、Langflowは今のところ**人間が手でグラフを描く**前提のツール。位置づけとしては「今の主流」寄りで、記事が言う「次のフロンティア」とは方向性が異なる
- 「MCPサーバーとしてデプロイできる」点は、以前調べた [[GEN-ENG-001_MIXI新卒技術研修セキュリティ研修まとめ|MIXI新卒技術研修セキュリティ研修まとめ]] とは別文脈だが、`redmine-mcp-server` のような自作MCPサーバーを、コードを書かずに作る選択肢にもなり得る
- READMEベースの機能紹介が中心で、実運用でのつまずきどころ（大規模フロー時のパフォーマンス、バージョン管理のしやすさなど）は未確認。使ってみないと分からない部分が残る

## 次にやること

- [ ] 実際にローカルで起動して、redmine-mcp-serverのような自作ツールをLangflow経由でMCPサーバー化できるか試す
- [ ] Graph Engineering記事の6トポロジー（Fan-out/Fan-in/ダイヤモンド/ルーティング/検証/収束サイクル）をLangflow上でどう表現するか対応関係を確認する

関連: [[index]] / [[GEN-AGT-011_Graph Engineering エージェントを行列から解放する|Graph Engineering エージェントを行列から解放する]] / [[GEN-AGT-001_LOOP vs GRAPH vs HARNESS ENGINEERING|LOOP vs GRAPH vs HARNESS ENGINEERING]] / [[GEN-LLM-002_LangChain エージェント・エンジニアリング・プラットフォーム|LangChain エージェント・エンジニアリング・プラットフォーム]]
