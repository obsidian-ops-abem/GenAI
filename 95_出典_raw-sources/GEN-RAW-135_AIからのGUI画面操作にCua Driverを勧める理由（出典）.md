---
doc_id: GEN-RAW-135
title: MuseやClaude, Codex, Gemini からのGUI画面操作に Cua Driver を勧める理由
aliases:
- GEN-RAW-135
domain: OPS
doc_type: raw-source
status: raw-pending
rev: '1.0'
source: https://x.com/u1/status/2131374943254511991
author: '@u1'
published: 2026-12-11
created: 2026-12-13
original_filename: MuseやClaude, Codex, Gemini からのGUI画面操作に Cua Driver を勧める理由.md
description: AIを使って開発や業務効率化を進めたい時にはどうしてもGUIを使っての自動化が必須です｡ではそのGUI操作の時に必要な点が何があるかを考えてみると大きく2点が要素として出てきます｡･自分の画面やポインターを奪わずにデスクトップアプリを動かす「アプリの背面呼び出し」･限界まで並列に...
tags:
- clippings
- raw-source
---
AIを使って開発や業務効率化を進めたい時にはどうしてもGUIを使っての自動化が必須です｡ではそのGUI操作の時に必要な点が何があるかを考えてみると大きく2点が要素として出てきます｡

･自分の画面やポインターを奪わずにデスクトップアプリを動かす「アプリの背面呼び出し」

･限界まで並列に画面操作を行う「ブラウザーの中での並列実行」 ブラウザ以外でも並列動作が出来ればベストですが､これはOSの技術的仕組み的に困難ですがブラウザ内であれば実現可能です

上記2点についても技術進歩により､1つの製品の中で対話しながら単発の作業を頼むならClauceやChatGPTの標準機能で足ります。しかし例えば、常時起動の Mac miniをクラウド上の Claude のスレッド、Muse､Codex、Antigravity ､Gemini Appから共有しようとすると、標準の Computer Use やブラウザー拡張機能では管理と操作範囲の壁にぶつかります。

そこでOSSの GUI 操作基盤である [Cua Driver](https://github.com/trycua/cua/blob/main/docs/content/docs/cua-driver/guides/connect-your-agent.mdx)（trycua/cua）へ画面操作を一本化した経験から、標準機能と比べた利点と注意点をまとめます。

## 標準の Computer Use が複数エージェント併用に向かない理由

各社の標準 Computer Use も背面操作に対応してきましたが、自社製品の中から使う前提であり、他のエージェントや非対話の処理から呼ぶ公開仕様が見当たりません。

標準 Computer Use と Cua Driver の公開仕様（2026年12月10日時点）

| 対象 | アプリの背面呼び出し | ログイン済み Google Chrome | 他エージェントからの利用 |
| --- | --- | --- | --- |
| Claude Desktop / Claude Code CLI | macOS 15・CLI v2.1.340 以降で背面動作（CLI は対話・1セッション限定） | 表示のみ（操作は Claude in Chrome） | 公式手順なし |
| Codex（ChatGPT.app） | 専用カーソルで背面動作（ロック中も可） | ChatGPT ブラウザー拡張が背面動作 | 外部向けの公開仕様なし |
| Antigravity | 公開仕様なし | 内蔵の browser subagent や Chrome DevTools MCP | 内蔵は外部仕様なし（DevTools MCP は共有可） |
| Gemini.app | 仮想画面で背面動作 | Chrome auto browse で既存プロファイル対応 | Task の @Computer use のみで外部仕様なし |
| Cua Driver（0.69.0） | Accessibility API で背面動作 | 拡張なしで各 window\_id を並行操作 | cua-driver mcp と cua-driver call で共有可 |

ブラウザー拡張機能に頼ると、Claude Code CLI 用、Codex 用と呼び出し元ごとに導入と更新の手間がかかります。私の環境では [ChatGPT.app](https://chatgpt.app/) と拡張機能のバージョンをそろえるためだけに毎日午前3時に起動する LaunchAgent を動かしていましたがタイミング問題でうまく動かないことも頻繁したり、そもそもバージョンアップの時にはOS側での更新選択もぶつかるのでうまく更新が出来ない問題が起きてました

## ブラウザー拡張との違いと Cua Driver の利点

そこでCua Driverを導入し、常駐デーモンの cua-driver serve へ接続を集約しました。

Chrome の拡張機能は使わず、macOS のアクセシビリティ API（AX）でウィンドウごとに背面操作するため、開いたウィンドウの数だけ並列に動かせます。

![画像](https://pbs.twimg.com/media/HZQupHDbYAArScT?format=jpg&name=large)

## 並列動作の仕組みと自作ロック管理の統合

複数のエージェントが1台の Mac を共有するときは、背面で並行に動かせる対象とロック制御が要る対象を分けて扱います。

![画像](https://pbs.twimg.com/media/HZPhEGdawAA9Fdd?format=png&name=large)

Google Chrome はエージェントごとに自分用のウィンドウを背面に開くため、ロックなしで並行に動かせます。別プロセスで動くアプリへの背面入力も、手前の作業画面を奪わずに同時実行できるケースもあるのですが､一方でアプリによってはClaude.app のように画面の前面に出す必要があるアプリ操作には、順番待ちのロック制御が必要になります｡ここはアプリ毎に要件が異なります｡

図の agent-host gui-lock は Cua Driver の製品機能ではなく、以前から自作の管理ツール側に実装していたロックファイルの仕組みです。どのエージェントの画面操作も Cua Driver に集まったことで、このロック管理を1か所に統合できました（ロック有無の検査は現在 SSH 経由の前面操作に入れています）。今はアプリ側の操作を広めに1本ずつ流しているため、今後は実際に競合する処理のときだけロックする形へ改善しようとしています。

## Chrome を1セッション1ウィンドウにする理由

Cua Driver はタブを区別せず window\_id ごとに表示中のタブだけを読むため、同じウィンドウを複数セッションで共有すると片方のタブ切り替えでもう片方の読む中身が入れ替わります。

![画像](https://pbs.twimg.com/media/HZRg21Ra4AAogWs?format=jpg&name=large)

そこでセッションごとに自分用の Chrome ウィンドウを背面に1つ開いて window\_id を使い回し、作業の終わりに閉じる運用にしています。

## 実運用での注意点と選び分け

Cua Driver は操作できる範囲が広い分、人が使っている画面を誤って閉じないよう操作対象のウィンドウ指定を必須にし、外部通信を切ったうえで設定ファイルにより許可するアプリと機能だけを絞って常駐させています。

1つのアプリ内で対話しながら単発の操作を任せるなら各社標準の Computer Use が手軽であり、Google Chrome だけを複数の CLI から触るなら Chrome DevTools MCP も候補にはなりえます。しかし､複数のエージェントでブラウザーの並列実行とアプリの背面呼び出しを共有し、操作範囲の制限と自前のロック制御まで1台の Mac に統合したいなら Cua Driver をおすすめします。

なお､速度的にもGPT6.2 Sol Fast modeで使った時の速度もNative Computer UseとCua Driverで比較してもほぼ同等速度であり､利用トークン量もそこまで差異もないので特にデメリットもなく利点を得られるという話でもあります｡