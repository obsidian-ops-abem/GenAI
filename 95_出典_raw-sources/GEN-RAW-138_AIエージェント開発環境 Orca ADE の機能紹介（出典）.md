---
doc_id: GEN-RAW-138
title: Orca使ってないやつおるか？
aliases:
- GEN-RAW-138
domain: OPS
doc_type: raw-source
status: raw-pending
rev: '1.0'
source: https://zenn.dev/kra8/articles/777dd3cd435e89
published: 2026-12-02
created: 2026-12-15
original_filename: Orca使ってないやつおるか？.md
tags:
- clippings
- raw-source
---
こんにちは！

今回は、AI Agentのための開発環境であるOrcaについて書きます。

![Orca](https://raw.githubusercontent.com/stablyai/orca/main/docs/assets/readme-hero.jpg)

<iframe src="https://embed.zenn.studio/card#zenn-embedded__5ea569fa995d8" frameborder="0" height="121.328125"></iframe>

Orcaは、Claude CodeやCodex、Grokなど、さまざまなAI Agentを一元管理できるOSSのADE（Agent Development Environment）です。

一般的な機能紹介はすでに世の中にたくさんあるので、今回は個人的に「これは便利！」と感じた機能と、あえてOrcaが向いていない人について書きたいと思います。

## Orcaのここが便利！

### Git Worktreeによる並列開発

![Parallel Worktrees](https://raw.githubusercontent.com/stablyai/orca/main/docs/assets/readme-features/parallel-worktrees.webp)

複数のAgentに並行してタスクを任せる際、Git Worktreeによる作業環境の分離をよしなにやってくれます。

Agentの稼働状況やコードの差分、ブラウザでの動作確認なども一つの環境に集約されています。

複数のAgentを使えること自体よりも、面倒なWorktreeの管理をわかりやすいUIで行えることが、Orcaの大きな魅力だと思います。

### Orca Bot

![Orca Bot](https://raw.githubusercontent.com/stablyai/orca/main/docs/assets/readme-features/bots.webp)

私は今のところ、以下の2つのBotを運用しています。

- **PRレビューボット**
	- 自分宛てにレビュー依頼が来たら、事前にPRをレビューしてくれる。
- **PR監視ボット**
	- PRがマージされたら、その変更内容をサマリーとして書き起こしてくれる。

他にも使い道はいくらでもあると思います。

Botのテンプレートが用意されているので、気軽に試せるのも良いところです。私のレビューボットも、テンプレートを少しカスタマイズしただけです。

カスタマイズも簡単で、Botに「こういう観点でレビューしてほしい」「こういう場合はこうしてほしい」と伝えれば、自身のディレクトリにナレッジを残してくれます。

設定ファイルを自分で編集する必要もなく、普段の業務を任せながらBotを育てていけるのが良いですね。

<iframe src="https://embed.zenn.studio/card#zenn-embedded__8d5c2cee6dc7" frameborder="0" height="121.328125"></iframe>

### Orca Mobile

![Orca Mobile](https://raw.githubusercontent.com/stablyai/orca/main/docs/assets/readme-features/mobile-companion.webp)

モバイル端末から、メインPCで動いているOrcaを操作できる機能です。

Orca Relayを利用することで、同じWi-Fiに接続している必要もなく、VPNなどを構築せずに外出先からでもアクセスできます。

Agentの進捗を確認したり、追加の指示を出したり、承認要求に応えたりできます。

メインPCさえ起動していれば、場所を問わずAgentに作業を進めてもらえるわけです。

### Remote Orca Server

![Remote Orca Server](https://raw.githubusercontent.com/stablyai/orca/main/docs/assets/readme-features/remote.webp)

別のPCにあるOrca環境を、手元の端末からリモートで操作できる機能です。

普段はデスクトップのメインPCで作業しつつ、必要なときだけノートPCから入って続きの作業をする、といった使い方と相性がいいです。

PCごとにモデルや設定、プロファイルを使い分けている場合にも便利で、仕事用PCと個人用PCの環境を切り分けたまま扱えます。

たとえば、メインPCでAgentに実装を任せつつ、サブPCではローカル環境で別の作業を進める、といった並行作業もできます。

![PC間の構成図](https://static.zenn.studio/user-upload/fe33324715e7-20261202.png)

同じ環境をすべてのPCに作り直さなくてよく、必要なときに必要なPCの環境へ入れるのが良いところです。

これはまだ試していませんが、Orca Mobileも組み合わせれば、手元のスマホから複数のPC環境を切り替えながら動かす、といった使い方もできるかもしれません。

**開発するPCと、操作する端末を分けられる** のがとても便利です。

## Orcaが向いている人

- 複数のタスクを並行して進める人
- 複数のAgentやプロファイルを使い分ける人
- 日常的な業務をBotに委譲したい人
- 複数のPCで開発する人
- PCの前にいなくても開発を進めたい人

こういった方にとっては、かなり魅力的なツールだと思います。

## Orcaが向いていない人

おったわ。まさしく私です。

これだけ魅力を語っておきながら、私は普段、複数のAgentを並行して動かすことがあまりありません。

一つのAgentと対話しながら設計を詰め、実装し、レビューするという開発スタイルなので、普段の開発はCursor（今はGrok Buildですが）で十分だったりします。

じゃあ、そんな私が何のためにOrcaを使っているのかというと、

- レビュー Bot には賢いモデルを使いたいので、Claude Fable 5.2とOrca Botを組み合わせて使う
- サブPCで作業するときに、メインPCの開発環境をリモートで操作する
- 気になるPRがあったときに、さっと手元にWorktreeを作って確認する

といった使い方をしています。

メインの開発環境として使っているわけではありませんが、こういった用途でも十分にOrcaを使う価値があると感じています。

無理にOrcaを中心とした開発スタイルに変える必要もなく、今の開発スタイルにOrcaを取り入れるくらいでもいいと思います。

## おわりに

従来のIDEの延長ではなく、Agentを中心に開発環境を作るOrcaのアプローチは面白いなと思います。

正直、他のIDEやAgentツールと比べて、機能面で大きな差があるわけではありません。

それでも、UIの完成度が高く、非常に手に馴染むツールです。久々にいいAI周辺ツールが出たな、と感じました。

これからのOrcaにも期待しています。

Orcaを使う皆さんにシャチ多からんことを🐬。

---

画像素材の出典・ライセンス

本記事で使用しているOrcaの公式紹介画像は、以下のGitHubリポジトリを出典としています。

- [https://github.com/stablyai/orca](https://github.com/stablyai/orca)
- [https://github.com/stablyai/orca/tree/main/docs/assets](https://github.com/stablyai/orca/tree/main/docs/assets)
- [https://github.com/stablyai/orca/blob/main/LICENSE](https://github.com/stablyai/orca/blob/main/LICENSE)

MIT License

Copyright (c) 2026 Lovecast Inc.

Permission is hereby granted, free of charge, to any person obtaining a copy  
of this software and associated documentation files (the "Software"), to deal  
in the Software without restriction, including without limitation the rights  
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell  
copies of the Software, and to permit persons to whom the Software is  
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all  
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR  
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,  
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE  
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER  
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,  
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE  
SOFTWARE.

19