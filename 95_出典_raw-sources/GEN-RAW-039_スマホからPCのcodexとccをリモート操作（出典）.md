---
doc_id: GEN-RAW-039
title: スマホからPCのcodexとccをリモート操作（出典）
aliases:
- GEN-RAW-039
- 39_スマホからPCのcodexとccをリモート操作（出典）
domain: OPS
doc_type: raw-source
status: active
rev: '1.0'
summary_ids:
- '[[GEN-OPS-014_スマホからPCのcodexとccをリモート操作|GEN-OPS-014]]'
source: https://x.com/hi_bysir/status/2082786672614478160
author: Bysir (@hi_bysir)
published: 2026-07-30
created: 2026-08-01
tags:
- raw-source
---

# 出典メタデータ

- ポストURL: https://x.com/hi_bysir/status/2082786672614478160
- 著者: Bysir（@hi_bysir）
- 公開: 2026年7月30日
- 形態: X ポスト（中日バイリンガル、中国語コメント欄あり）
- 関連ツール: Herdr（herdr.dev）・Termius・Amphetamine・FRP

要約は [[GEN-OPS-014_スマホからPCのcodexとccをリモート操作|スマホからPCのcodexとccをリモート操作]] を参照。

> [!info] 本文取得について
> 本記事はユーザーが Clippings フォルダへクリップした全文を提供したため、それに基づき転記。

---

# 本文（再構成）

## ベッドで寝転がりながら AI に仕事をさせる

スマホで PC をリンクして codex や cc（Claude Code）を使う方法。**ベッドに寝転がったままでも AI に仕事をさせられる**。

codex と cc にはそれぞれモバイルアプリがあるが、**アカウントのサブスクリプションやネットワークの問題で使いづらく、しかも2つのアプリを切り替える必要がある**。1つのアプリで全部済ませられないか、という動機。

ちょうど Herdr を使っていたので、スマホでリンクしてみたら**スマホ側にめっちゃ優しい設計**だと気づいた。今ではこの方法が、デイリーになった Mac 上の Agent をリモート操作する手段。

## 構成要素（AI時代らしくシンプルに）

- **Herdr とは** —— ターミナルマルチプレクサ + Agent First。公式サイト: https://herdr.dev
- **スマホで PC のターミナルにリンクする方法** —— まず Mac でリモートログインを有効にし、スマホで Termius を開く（無料で使いやすい）。PC と同じ LAN にいて、`ssh [IPアドレス]` を入力するだけ
- **公網に公開する方法** —— 公網サーバー + FRP
- **Mac のスリープを防ぐ** —— 蓋をする前に Amphetamine と組み合わせる

## スマホ側の見え方

![画像](https://pbs.twimg.com/media/HOeNfRoasAAyv6u?format=jpg&name=large)

---

## コメント欄（中国語）の代替案

- **@terryaidev**: 「用 Paseo 就行了, 全终端支持」（Paseo でいいよ、全ターミナル対応）
  - @hi_bysir: 「我试试哈, 感谢分享」（試してみる、ありがとう）
- **@hinorthman**: 「网易 uu 为最佳😀」（網易UUがベスト）
  - @hi_bysir: 「当然可以, uu 对大部分人来说很好了。不过毕竟依赖了一个商业项目, 说不定哪天开始收费呢」（もちろんUUも大多数の人には良い。ただ商業プロジェクトに依存しているので、いつ課金が始まるか分からない）
