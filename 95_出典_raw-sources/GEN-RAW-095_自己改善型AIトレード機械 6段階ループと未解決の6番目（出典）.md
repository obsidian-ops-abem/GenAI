---
doc_id: GEN-RAW-095
title: 自己改善型AIトレード機械 6段階ループと未解決の6番目（出典）
aliases:
- GEN-RAW-095
- 95_自己改善型AIトレード機械 6段階ループと未解決の6番目（出典）
domain: AGT
doc_type: raw-source
status: active
rev: '1.0'
summary_ids:
- '[[GEN-AGT-022_自己改善型AIトレード機械 6段階ループと未解決の6番目|GEN-AGT-022]]'
source: https://x.com/antpalkin/status/2085431604906766385
author: antpalkin（@antpalkin）
published: 2026-08-07
created: 2026-08-08
tags:
- raw-source
---

# 出典メタデータ

- URL: https://x.com/antpalkin/status/2085431604906766385
- 著者: antpalkin（@antpalkin）
- 公開: 2026年8月7日
- 形態: X 長文ポスト（図解付き）
- タイトル: **The self-improving AI trading machine is mostly built. One piece left.**
- ※プロモーション色強い（Horizon AI Trading Agent / Kalshi 紹介）。ただし6段階ループの構造分析と未解決部分の指摘は汎用的知見として価値あり。

要約は [[GEN-AGT-022_自己改善型AIトレード機械 6段階ループと未解決の6番目|自己改善型AIトレード機械 6段階ループと未解決の6番目]] を参照。

---

# 原文（@antpalkin の X ポスト全文・構造化）

A trading strategy loses money in testing. Instead of getting deleted, it reads its own autopsy, finds the exact place it bled, rewrites its own code, and runs the test again. Nobody touched a keyboard.

**That ships today. It is not sitting in a paper waiting for 2028.**

While you read this, **$200 million** is being run on a platform where 52,000 people mostly watch the machine work. A solo quant with an AI-native workflow just landed in the **top 0.04% of WorldQuant**. **The man who runs Citadel** stood on a stage this year and said "**agentic AI does in hours what his PhDs used to do in months"**, and that he went home fairly depressed about it.

They are all circling the same thing. **A loop with six moving parts.** Five of them are already solved. The sixth is the one that turns a trading bot into **something that compounds.**

## The loop every quant desk runs

> **Research** — find something worth testing
> **Code** — turn the idea into an executable strategy
> **Backtest** — attack it with history until it proves itself or dies
> **Live** — push it to a broker and let it trade
> **Post-mortem** — read what actually happened, and why
> **Fine-tune** — fold the lesson back in so the next version is sharper

A junior quant in Greenwich runs that loop maybe once a month. He costs $650,000 a year and roughly $87,500 per hypothesis in salary time, and most of what he builds dies by week six. Man Group's AlphaGPT runs **hundreds of signals a week** through the same cycle. A human team does twenty in a quarter.

**The loop was never the secret. Access to it was.**

## Four jobs, one chat box (parts 2-5 collapsed)

Horizon AI trading agent takes parts 2-4 and folds them into a sentence. Describe a trading idea in plain English. An AI agent parses it into entry logic, exit rules, position sizing and risk limits, compiles it to executable code with broker bindings, and runs a **five-year backtest in ~12 seconds**. Walk-forward, Monte Carlo across thousands of paths, Deflated Sharpe.

Then one click puts it live on a broker (Alpaca, IBKR, Schwab, Hyperliquid).

**Prompt to live trade: about 90 seconds.**

The fifth part: When a backtest comes back red, the **agent shows you where the strategy bleeds, rebuilds a stronger version, and re-tests on the spot.** Test, fail, improve, repeat, until the curve turns. A self-improving loop running inside a chat box. Two years ago it was a room full of quants and a six-week cycle.

## How to wire it up yourself (5 solved parts)

### Research
An agent swarm reads while you sleep. Not three filings, two hundred. Filings, transcripts, options flow, on-chain data, news. The pattern: **parallel specialist agents with no cross-talk during inference**, so they do not anchor on each other. PolySwarm runs fifty distinct personas this way and deliberately hides current market prices from them, so nobody anchors on the crowd.

### Code
Claude Code style agentic loops write, run, debug and rewrite until the thing executes. Strategy code is small, well specified and easy to test — close to the perfect task for a coding agent.

### Backtest
The engine matters less than the discipline around it. Sealed out-of-sample windows. Deflated Sharpe. Walk-forward validation. **A separate breaker agent whose only job is to find the conditions where the strategy dies**, running it at double transaction costs and against the ten worst historical regimes for that asset class.

### Live
Broker APIs, kill switches, position state. **One rule that costs people real money when they skip it: the kill switch lives in code, never in the system prompt.** A risk limit written into a prompt is a suggestion, and a sufficiently motivated reasoning chain will argue its way past it.

### Post-mortem
Every decision gets logged with the reasoning trace that produced it. **A critic agent reads the journal and surfaces the pattern you keep repeating.** Borrow the trick from clinical trials: **write down the expected outcome before the test runs, store it immutably, then compare.** You cannot move the goalposts on a strategy that preregistered its own thesis.

## The one nobody has built — Fine-tune (the sixth)

Right now the lesson from a losing trade lands in a log file and stays there. The next strategy the agent writes does not know about it. **Every cycle starts from roughly the same place.**

Close that gap and something different appears: **a persistent world model for your own trading.** A hypothesis graph that remembers **what was tested and failed**, what was confirmed but only in bull conditions, what has never been tried. **Negative results are the most undervalued asset in quant research, and no system currently keeps them.**

An agent that carries that graph forward does not repeat your mistakes, because it has an explicit record of every one of them, in the exact market regime where each was made.

Every component for this exists today. **Vector memory, episodic stores, LangGraph orchestration, agentic graphs that persist state across runs.** Nobody has assembled them end to end with real money and honest cost accounting. **Somebody will. Probably within months, not years.**

## The moment it starts compounding

Devin Ryan: **"effectively everybody gets their own family office, working 24/7 for them."** Shaw Walters expects **agent-only market-making guilds by the end of this year**, swarms that beat single HFT firms by being more numerous and more specialized.

Closed loop is what makes those real. Not one clever strategy. **A machine that produces a slightly better strategy every week, forever, while you decide what it is allowed to risk.**

Renaissance won by running it more rigorously. Jane Street pays 3,500 people and made $39.6 billion. **The cycle is the whole game. It just stopped being expensive.**
