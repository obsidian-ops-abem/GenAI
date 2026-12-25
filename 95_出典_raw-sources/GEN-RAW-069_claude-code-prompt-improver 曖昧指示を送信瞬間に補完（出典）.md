---
doc_id: GEN-RAW-069
title: claude-code-prompt-improver 曖昧指示を送信瞬間に補完（出典）
aliases:
- GEN-RAW-069
- 69_claude-code-prompt-improver 曖昧指示を送信瞬間に補完（出典）
domain: CCD
doc_type: raw-source
status: active
rev: '1.0'
summary_ids:
- '[[GEN-CCD-005_claude-code-prompt-improver 送信瞬間に前提を補完|GEN-CCD-005]]'
source: https://x.com/opensourcelab9/status/2083681691537961218
author: opensourcelab9（@opensourcelab9）
repo: https://github.com/severity1/claude-code-prompt-improver
published: 2026-08-02
created: 2026-08-02
tags:
- raw-source
---

# 出典メタデータ

- URL: https://x.com/opensourcelab9/status/2083681691537961218
- 著者: opensourcelab9（@opensourcelab9）
- 公開: 2026年8月2日
- 形態: X ポスト（ツール紹介）
- リポジトリ: https://github.com/severity1/claude-code-prompt-improver（★1831・MIT・Python）
- タイトル: **claude-code-prompt-improver** — Claude Code に雑に投げた一言を送信瞬間に「足りない前提」ごと渡し直すフック

要約は [[GEN-CCD-005_claude-code-prompt-improver 送信瞬間に前提を補完|claude-code-prompt-improver 送信瞬間に前提を補完]] を参照。

---

# 原文（@opensourcelab9 の X ポスト全文）

【本命】

Claude Codeに雑に投げた一言を、送信の瞬間に「足りない前提」ごと渡し直すツールが★1831まで伸びてる。

入力を送った瞬間、3か所に割り込んで足りない条件を先に注ぐ👇

・曖昧な指示のときだけ1〜6個の質問を返し、明確な指示はそのまま素通しする

・実装や移行のような重い依頼では、先に進め方（分担するか自分でやるか）を決めさせる

・長く走るコマンドは裏で動かし、必要な出力だけ拾うよう指示が入る

・成果物が大きくなる回答には、結論先出し・表・簡潔さの型を差し込む

つまり

言葉を書き直させるのではなく、後から手で足すはずだった条件を最初から積んでおく。

一発目の質が上がるぶん、直しの往復が減る。

MITライセンスのPython製で、フック1個を入れるだけで今日から動く。

オープンソースはこちら👇

https://github.com/severity1/claude-code-prompt-improver
