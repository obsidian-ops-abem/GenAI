---
doc_id: GEN-RAW-025
title: PixelRAG スクショで検索するRAG（出典）
aliases:
- GEN-RAW-025
- 25_PixelRAG スクショで検索するRAG（出典）
domain: LLM
doc_type: raw-source
status: active
rev: '1.0'
summary_ids:
- '[[GEN-LLM-019_PixelRAG スクショで検索するRAG|GEN-LLM-019]]'
source: https://x.com/cosmos_hzokujin/status/2082835937768473086
author: こすもす｜AIで起業しろ (@cosmos_hzokujin)
published: 2026-07-30
created: 2026-07-31
tags:
- raw-source
---

# 出典メタデータ

- ポストURL: https://x.com/cosmos_hzokujin/status/2082835937768473086
- 著者: こすもす｜AIで起業しろ（@cosmos_hzokujin）
- 公開: 2026年7月30日 14:29（JST）
- 形態: X ポスト（スレッド形式）
- テーマ: **PixelRAG** — スクリーンショット画像ベースで検索する新しいRAG手法の紹介

要約は [[GEN-LLM-019_PixelRAG スクショで検索するRAG|PixelRAG スクショで検索するRAG]] を参照。

---

# ポスト本文（要約再構成）

## 従来のRAGの課題

AIにWebページを読ませる従来のRAGは、**HTMLをテキスト化して検索**する。この過程で次の情報が失われる：

- 表・グラフ
- レイアウト・構造情報

## PixelRAGのアプローチ（テキストではなく「見た目」で検索）

PixelRAGは異なる発想をとる：

1. WebページやPDFを**スクリーンショット**としてキャプチャ
2. 画像タイルを **Qwen3-VL-Embedding** でベクトル化
3. **FAISS** などで検索
4. **VLM（視覚言語モデル）** が直接スクリーンショットを読み取る

つまりテキストではなく「見た目」のまま検索するRAGシステム。

## 実績・成果

- 開発元から **Wikipedia の事前構築インデックス**が公開済み
- 論文実験: **約3,000万枚**規模のスクショ画像を使用
- テキストベースRAGと比較して **最大18.1%の性能向上**を報告

## 投稿者の見解・補足

- 構造化データを抽出する用途では**HTMLやAPIが依然として有効**
- ただしAIエージェントにWebやPDFを理解させる際、「DOMを読む」よりも**「画面を見せる」方が自然**なケースが増えている
- 表や図、PDFの扱いに課題を感じている人にブックマークを推奨
