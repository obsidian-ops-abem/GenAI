---
doc_id: GEN-RAW-109
title: Claude Codeのmodelの仕様 セッション別固定とs決定（出典）
aliases:
- GEN-RAW-109
- 109_Claude Codeのmodelの仕様 セッション別固定とs決定（出典）
domain: CCD
doc_type: raw-source
status: active
rev: '1.0'
summary_ids:
- '[[GEN-CCD-027_Claude Codeのmodelの仕様 セッション別固定とs決定|GEN-CCD-027]]'
source: https://x.com/oikon48/status/2082468320960471251
author: Oikon（@oikon48）
published: 2026-07-29
created: 2026-07-30
tags:
- raw-source
---

# 出典メタデータ

- URL: https://x.com/oikon48/status/2082468320960471251
- 著者: Oikon（@oikon48）
- 公開: 2026年7月29日
- 形態: X 投稿＋リプライスレッド（Comments群を含む）
- タイトル: Post by @oikon48 on X（Claude Codeの `/model` の仕様について）

---

Claude Codeの /model の仕様について、あんまり知られてなさそうだったので共有

通常の /model からモデルを変更すると、並列で開いている複数のセッションに影響します。

そのセッションだけモデルを指定したい場合は、/model でモデル選択時に`s`で決定する、もしくは起動時に --model オプションで指定すると、他のClaude Codeのセッションに影響しないです。

e.g.)

claude --model fable

![画像](https://pbs.twimg.com/media/HOZpAVRbQAA93Qk?format=jpg&name=large)

---

モデルの設定

[code.claude.com モデル設定 - Claude Code Docs](https://t.co/kppXQhPeJu)

---

## Comments

> **かっつん @kitkattsun0531** · [2026-07-30](https://x.com/kitkattsun0531/status/2082617282166136907)
>
> 間違えていたらすみません！
>
> \> 並列で開いている複数のセッションに影響します。
>
> /model の通常選択は、「既存の他セッションに即座に影響する」というより、「今後新しく起動するセッションのデフォルトモデル」が変わる、という挙動になりました。
>
> > **Oikon @oikon48** · [2026-07-30](https://x.com/oikon48/status/2082621710608842915)
> >
> > ありがとうございます。「既存の他セッションに即座に影響する」という意図ではなかったですが、元の書き方が適切ではなかったですね。すみません。

> **ひも @him0net** · [2026-07-29](https://x.com/him0net/status/2082511225599189461)
>
> claude --model fable は罠で 200K の fable 起動しますね
>
> claude --model fable\[1m\] で指定すると 1M コンテキストの方が起動します
>
> > **Oikon @oikon48** · [2026-07-29](https://x.com/oikon48/status/2082616498271785149)
> >
> > ありがとうございます。手元で確認したら、claude --model fableでも1Mのコンテキストで起動され、claude --model fable\[1m\]はClaude Codeが起動しませんでした。
> >
> > ![画像](https://pbs.twimg.com/media/HObwe60bwAA1rMk?format=jpg&name=large)

> **FlOW | AIバイブコーディングTips @hymGGapp** · [2026-07-29](https://x.com/hymGGapp/status/2082614077621432753)
>
> これ地味にハマりました。並列でworktreeセッション開いてる時に通常の/modelで変えたら、探す系に割り当ててたhaikuセッションまで釣られて、意図しないコスト増になったことがあります。sで個別固定できるの助かりますね。

> **りゅう ｜TiaraAI @ryu\_tiaraai** · [2026-07-29](https://x.com/ryu_tiaraai/status/2082508514501763550)
>
> /modelから変更すると複数セッションに影響するんですね！
>
> 試してみます！

> **SparkTwo はると17歳のAI自動化屋 @SparkTwo34** · [2026-07-29](https://x.com/SparkTwo34/status/2082607439481053193)
>
> 並列で複数セッション立ち上げてる時は意図せず全部切り替わってたかもしれない。セッション固定したい場合は--modelで起動が確実ですね。

> **AIガチ勢オジ｜40代×Claude Code @ai\_gachi\_oji** · [2026-07-30](https://x.com/ai_gachi_oji/status/2082669369793085553)
>
> 知らなかったです、\`s\`で決定すると個別指定できるの助かります。共有ありがとうございます、早速試してみます。

> **tarotaro @HtaroY** · [2026-07-29](https://x.com/HtaroY/status/2082578358379143317)
>
> そんなところに書いていたんですねww全く気づかなかったので、共有ありがとうございます😊
>
> ちなみに、claude desktopの場合は特に気にすることないんですかね？

> **SNS GARAGE @SNSGARAGE** · [2026-07-29](https://x.com/SNSGARAGE/status/2082591867234103572)
>
> 細かい挙動の共有ありがとうございます。専門的ですが、こういう知られていない仕様は効率化に直結しますね。

> **桜木蓮｜AIエンジニア7年目 @r\_konno1005** · [2026-07-29](https://x.com/r_konno1005/status/2082612263996076306)
>
> これ知らずに全セッションのモデルが変わって焦ったことあります…。起動時 --model か s 決定でセッション限定にできるの、複数プロジェクトを並行で開くときほど効きますね。共有助かりました。

> **kazzz\_33 @hinata\_\_moon** · [2026-07-29](https://x.com/hinata__moon/status/2082596327398211992)
>
> 普通に/modelで変えると全セッションに影響するの、複数タブ開いて作業してると意図せず他のセッションのモデルまで変わってて気づきにくそうですね。
>
> sキーでの決定、さっそく試してみます。

> **うろぼろす @uroborosu\_ai** · [2026-07-30](https://x.com/uroborosu_ai/status/2082632682077614508)
>
> これ知りませんでした！
>
> 地味に怖い仕様ですね…
>
> sで一時的にできるの、覚えておきます。

> **懸賞自動化のりく @rikuauto25** · [2026-07-29](https://x.com/rikuauto25/status/2082490300702904659)
>
> sでセッション指定できるの知らなかった。試してみるわ

> **ミラボ｜AIと知識を生活に〝実装〟する人 @CryptoFox2025** · [2026-07-29](https://x.com/CryptoFox2025/status/2082565066650730575)
>
> これは知らないと結構ハマりますね…。
>
> 「なんで別セッションまで変わるんだ？」ってなりそうなので助かる情報です🙏

> **黒狼SNS攻略の裏技師 @bl\_fox26** · [2026-07-29](https://x.com/bl_fox26/status/2082484244895723671)
>
> Claude Codeのモデル切り替えの仕様、そういう挙動になるんですね。セッションごとにモデルを固定できるのは便利だけど、意図しない変更がないように注意が必要ですよ。知識共有助かります🙂

> **Kazuki Nagata @KazukiN74451** · [2026-07-30](https://x.com/KazukiN74451/status/2082646065254428714)
>
> s だと... ずっと知りたかったことでしたありがとうございます

> **よしだ健康｜AIと発信の実験室 @ai28hide** · [2026-07-29](https://x.com/ai28hide/status/2082562873856065636)
>
> これは助かります。並列セッションを回していると、気づかないうちに全体のモデルまで変わるのが厄介なので、セッション限定の指定を習慣にしたいです。

> **HSIAO YUAN @lliu54827** · [2026-07-29](https://x.com/lliu54827/status/2082529110518317282)
>
> これ知らなかった。
>
> Claude Code複数窓開けて使ってて、「あれ、モデル変えたのに挙動微妙に違う？」ってなったこと何度かある。
>
> s で決定か。今まで普通にEnter押し続けてた、自分が謎だった。

要約は [[GEN-CCD-027_Claude Codeのmodelの仕様 セッション別固定とs決定|Claude Codeのmodelの仕様 セッション別固定とs決定]] を参照。
