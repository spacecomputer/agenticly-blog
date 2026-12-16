---
layout: post
title: "Turtle Strategy Explained: Rules, Entries and Exits"
date: 2026-12-16 09:00:00 -0000
categories: product
description: "Learn the turtle strategy step by step: 20 and 55 day breakout entries, ATR based position sizing, 2N stops and exit rules, plus where modern results differ."
image: /blog/assets/img/turtle-strategy-explained-rules-entries-exits.webp
---

![Price chart showing a 20-day breakout entry and a 2N ATR stop for the turtle strategy](/blog/assets/img/turtle-strategy-explained-rules-entries-exits.webp)

The turtle strategy is a mechanical trend-following system Richard Dennis taught in the 1980s. You buy breakouts of the 20-day (System 1) or 55-day (System 2) high, size each position using the N volatility measure (ATR), stop out at 2N, and exit on a 10-day or 20-day opposite breakout.

You can follow the whole thing without a finance degree. This guide walks through the rules in the order you apply them: markets, volatility, sizing, entries, adds, stops, exits. It also flags where modern results are mixed, because the legend is better than the data.

## Where the Turtle Strategy Came From

Richard Dennis and William Eckhardt disagreed: could trading skill be taught, or did you have to be born with it? Dennis said teach it. Eckhardt said no. Dennis recruited and trained a group of novices to prove his point, and they became known as the Turtles.

Dennis had credibility. According to Investopedia, he turned an initial investment of less than $5,000 into a fortune of more than $100 million before the experiment began. That track record is why people listened.

What the Turtles earned depends on who you ask. Investopedia reports that the two groups Dennis trained generated more than $175 million in profit over a five-year span. Alchemy Markets, a broker that publishes trading education, states the Turtles generated over $150 million in a four-year period. The totals and time windows differ, so treat each figure as one source's account, not a settled number.

The rules the Turtles traded matter more than the stories around them, so the steps below focus on those.

## What Is the Turtle Strategy?

The turtle strategy is a rules-based trend-following system. It enters when price breaks out to a new multi-week high or low, sizes every position by market volatility so each trade carries similar risk, and leaves through fixed stop and exit rules. No forecasting. No gut feel.

That last part is the point. Dennis wanted rules specific enough that a beginner could run them without discretion.

The system is built from four pieces:

- **Entry:** a breakout of the 20-day or 55-day price extreme
- **Sizing:** position size set by volatility, not by conviction
- **Stop:** a fixed loss limit placed relative to volatility
- **Exit:** an opposite breakout that ends the trade

Each piece gets its own step below.

## Step 1: Choose Liquid Markets for the Turtle Strategy in Forex and Futures

Start with where you trade. The Turtles worked in highly liquid futures markets spread across different sectors: commodities, currencies, and stock indices. Liquidity matters because your orders should not move the market. Diversification matters because trends rarely run in every sector at once.

Diversification matters because trends rarely run in every sector at once.

If you want to apply the turtle strategy in forex, the logic carries over. Major currency pairs are among the most liquid markets anywhere, so slippage stays small. But this is an adaptation. The original rules were written for futures, and none of the sources here show forex results for them. Test any forex version yourself before you risk real money.

Apply the same filter to any market you consider:

- Trades fill at or near your intended price
- It trends at least some of the time
- It adds a different sector to your mix, not a duplicate of one you already hold

Pick the markets first. The volatility math in the next step runs on each one separately.

## Steps 2 and 3: Calculate N and Size Your Position

A one-point move in crude oil and a one-point move in a stock index mean different things. The Turtles solved that with a volatility measure called N, which is the Average True Range (ATR): the indicator that measures volatility by averaging each day's full price range over a set period.

The true range is the largest of three numbers: today's high minus today's low, today's high minus yesterday's close, or yesterday's close minus today's low. That catches overnight gaps a simple high-low range would miss.

N does two jobs: it sizes your position and it places your stop. Because it adjusts to each market's own volatility, it keeps your exposure consistent across assets with very different price behavior.

Now the sizing. The Turtles measured risk in Units. You set one Unit so that a price move of 1N equals a fixed small slice of your total account equity, and the example below uses a small slice for teaching.

Here is an illustrative example. These numbers are round figures for teaching, not sourced data. Say your account holds $100,000, and you risk $1,000 (1%) per 1N move. A market has an N of 2.00 points, and each point is worth $50 per contract. A 1N move costs $100 per contract (2 points × $50). Divide $1,000 by $100 and you get 10 contracts. That is one Unit.

Now swap in a calmer market with an N of 1.00 point at the same $50 per point. A 1N move costs $50 per contract, so one Unit is 20 contracts. Quieter market, bigger position. Wilder market, smaller position. The dollar risk per Unit stays the same.

Recalculate N as new price data arrives, and recompute your Unit size from your current equity. That's not a research problem. That's a bookkeeping problem, and a spreadsheet handles it.

## Step 4: What Are the Turtle Entry Rules for System 1 and System 2?

The Turtle entry rules are breakout rules: you buy when price exceeds a recent high and sell short when it drops below a recent low. The Turtles ran two systems that differ in lookback length.

**System 1** is the shorter, faster one. It enters when price breaks the 20-day high (long) or the 20-day low (short). **System 2** is slower and enters on a 55-day breakout. System 1 fires more often and catches trends earlier. System 2 fires less often and filters out more noise.

To see those levels on a chart, use Donchian Channels. They plot the highest high and lowest low over a set period, such as 20 or 55 days, which marks the exact breakout levels. The upper band is your long trigger. The lower band is your short trigger. Run one channel at 20 days and one at 55, and you can read both systems at a glance.

The catch: breakout systems get faked out. In range-bound markets, Donchian breakouts can produce frequent whipsaws, meaning false breakouts that reverse almost immediately. Expect a run of small losses between the trends.

Write down your trigger levels each day before the market opens. When price touches one, you act. No debate.

## Steps 5 and 6: Add Units and Set the 2N Stop

Once you are in, the Turtles did not sit still. They added to winners and capped every loss. The two rules work as a pair.

**Pyramiding** means adding Units as the trade moves in your favor. In the example here, each time price moves half an N past your last entry, you add another Unit, up to a cap you set in advance for a single market. If you entered long at 100 and N is 2, your next buy comes at 101, then 102, then 103. You end up with a full position only if the trend proves itself.

That is the design. Small risk at the start, more size only after the market confirms you.

**The stop** is the other half. You set a hard stop loss exactly 2N away from your most recent entry price. Because one Unit is sized so that 1N equals a small fixed slice of equity in the example above, a 2N stop limits the loss on any single Unit to twice that slice of your account. The stop does not rely on your nerve in the moment. It sits in the order book before you need it.

Here is where the two rules interact. When you add a Unit, the stop moves up with it. Every stop in the position is raised to 2N below the newest entry, so the whole position shares the same exit level. A trader who buys four Units at half-N spacing ends up with the earliest Unit's stop sitting well above its original level.

Run the numbers on a long position with N of 2 and entries at 100, 101, 102 and 103. The stop on the full position sits at 103 minus 4, or 99. The first Unit, bought at 100, now risks only a 1-point loss instead of its original 4. That is how pyramiding builds exposure without stacking risk the same way.

Stops will stop you out often. The Turtles accepted that, because the losses stay small and the occasional large trend pays for them.

## Step 7: How Do Turtle Exits Work?

A Turtle trade ends one of two ways: the 2N stop hits, or the exit signal fires. The exit signal is an opposite breakout. System 1 closes a long when price falls to its lowest level in 10 days, and closes a short when price rises to its highest level in 10 days. System 2 uses the same logic over 20 days.

The Donchian Channels from Step 4 show both levels. Plot a 10-day and a 20-day channel, and the opposite band is your exit line.

Why a slow exit? Because it lets winners run. A trend that pulls back a few days does not shake you out. You stay until the market clearly turns, which captures the bulk of the move.

That takes patience. In a historical test of Turtle markets from 1984 to 2026, winning trades lasted a median of 49 sessions, according to Whitman Trading. Most of that time you are sitting through pullbacks, not collecting gains.

## Does the Turtle Strategy Still Work Today?

The honest answer is mixed. The backtests disagree, and which one you trust shapes your verdict.

| Test | Result | Source |
|---|---|---|
| Original rules, 2000 to 2019 | -0.38% annual return | tradingwithrayner.com (vendor-reported) |
| Academic replication of System 2 | 9.0% CAGR, -84.0% maximum drawdown | SSRN Electronic Journal |
| Winning trade length, 1984 to 2026 | Median of 49 sessions | whitmantrading.com |

A slightly negative return and a positive return with a very deep drawdown are very different outcomes. That drawdown is the number to sit with: few traders hold a system through a loss that large. Neither test proves the strategy works or fails. They show it is fragile and demands discipline.

Weigh these trade-offs before you try it:

- **Whipsaws:** range-bound markets produce repeated false breakouts and string together small losses
- **Drawdown tolerance:** you need to hold through deep declines without overriding the rules
- **Filters:** some traders add a trend filter such as a 200-day moving average to skip weak setups, which cuts trades but may cut noise too
- **Market choice:** the rules were built for liquid futures, so any other market is an adaptation

If you build a rules-based approach, the research around it still takes time. [Agenticly](https://agenticly.app/) is an AI agent platform that lets you schedule agents to track real-time data across crypto and US equities, which can cover the monitoring and research side. It is not a Turtle system.

Prices and plan limits verified as of December 2026.

## FAQs

### What is the Way of the Turtle strategy?

The turtle strategy covered in this guide combines breakout entries on 20-day or 55-day highs and lows, volatility-based position sizing using N, a 2N stop, and exits on 10-day or 20-day opposite breakouts. Every decision follows a written rule, so no judgment calls remain.

### What is the turtle technique an example of?

The turtle technique is a rules-based, trend-following approach. It enters when price breaks out of a recent range, holds while the trend continues, and exits when price reverses by a fixed amount. It relies on rules rather than forecasts, so the trader responds to what the market does instead of predicting it.

### How did Richard Dennis make his money?

According to Investopedia, Dennis turned an initial investment of less than $5,000 into a fortune of more than $100 million before the Turtle experiment began. He did it through commodities trading. This guide covers only what the sources support, so it gives no further detail on his methods before the experiment.

### Can the turtle strategy work in forex and other markets beyond futures?

You can apply the rules to forex, since major currency pairs are highly liquid, but the original system was written for futures. Any forex or other market version is an adaptation, and none of the sources here show results for it. Test it on historical data and a small account before committing real capital.

### How much of the account should you risk per trade with the turtle strategy?

In the example in this guide, you size one Unit so a 1N move equals a small fixed slice of account equity, and you place a stop 2N from your entry. That limits the loss on a single Unit to twice that slice. Pyramiding adds Units, so total exposure in one market can grow.

### Why do most Turtle trades lose, and how long do winners last?

Breakout systems trigger on price moves that often reverse, so many trades hit the stop for small losses, especially in range-bound markets. The occasional long winner pays for them, and that is why you need patience to sit through the losing streaks.

## Conclusion

If you want to try the turtle strategy, start on paper. Chart the 20-day and 55-day Donchian Channels on one market, calculate N, and record each signal and result for a few months before you size a real position. Check how you handle the whipsaw losses before you trust the rules with money.