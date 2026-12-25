---
doc_id: GEN-SYS-007
title: フロントマター
aliases:
- GEN-SYS-007
- 02_フロントマター
domain: SYS
secondary_domains:
- PKM
doc_type: concept
status: active
rev: '1.0'
moc: '[[00_MOC_管理・運用]]'
related_ids:
- '[[GEN-SYS-006_Wikilink|GEN-SYS-006]]'
created: 2026-07-28
tags:
- 用語
- obsidian
---

# フロントマター

> [!info] 図番ナビ
> **図番**: `GEN-SYS-007` ｜ **台帳**: [[00_図番管理台帳]] ｜ **MOC**: [[00_MOC_管理・運用]]
> **関連**: [[GEN-SYS-006_Wikilink|GEN-SYS-006]]

ノート先頭に YAML で書くメタデータ領域。`---` で挟む。

```yaml
---
title: ノートのタイトル
tags: [tag1, tag2]
created: 2026-07-28
status: 進行中
---
```

Dataview や Bases などのプラグインはここを読んで一覧表・クエリを組み立てる。手作業の整理をやめたいなら、まずフロントマターの項目を揃えるところから。

関連: [[GEN-SYS-006_Wikilink|Wikilink]]
