---
doc_id: GEN-PRJ-001
title: 認証基盤リプレース
aliases:
- GEN-PRJ-001
- 01_認証基盤リプレース
domain: PRJ
secondary_domains:
- ENG
doc_type: project
status: active
rev: '1.0'
moc: '[[00_MOC_プロジェクト]]'
related_ids:
- '[[GEN-SYS-009_2026-07-28|GEN-SYS-009]]'
- '[[GEN-ENG-001_MIXI新卒技術研修セキュリティ研修まとめ|GEN-ENG-001]]'
created: 2026-07-28
tags:
- project
- engineering
owner: abem
due: 2026-09-30
---

# 認証基盤リプレース

> [!info] 図番ナビ
> **図番**: `GEN-PRJ-001` ｜ **台帳**: [[00_図番管理台帳]] ｜ **MOC**: [[00_MOC_プロジェクト]]
> **関連**: [[GEN-SYS-009_2026-07-28|GEN-SYS-009]], [[GEN-ENG-001_MIXI新卒技術研修セキュリティ研修まとめ|GEN-ENG-001]]

## 概要

自前実装のセッション管理を OIDC ベースへ寄せる。目的は運用コスト削減と、監査ログの一元化。

## 決定事項

| 項目 | 決定 | 理由 |
|---|---|---|
| プロトコル | OIDC (Authorization Code + PKCE) | モバイル含めて単一フローで済む |
| トークン保存 | HttpOnly Cookie | XSS 経由の持ち出しを防ぐ |
| 移行方式 | 二重稼働 → 段階切替 | ロールバック余地を残す |

## タスク

- [x] 要件整理
- [x] IdP 候補の比較
- [ ] 検証環境の構築
- [ ] 既存セッションの移行スクリプト
- [ ] 負荷試験

## 未解決の論点

- リフレッシュトークンのローテーション頻度
- 旧APIキーの廃止時期（社外連携先への通知が必要）

関連: [[GEN-SYS-009_2026-07-28|2026-07-28]] / [[index]] / [[GEN-ENG-001_MIXI新卒技術研修セキュリティ研修まとめ|MIXI新卒技術研修セキュリティ研修まとめ]]（責任共有モデル・クレデンシャル管理の観点）
