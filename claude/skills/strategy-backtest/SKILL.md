---
name: strategy-backtest
description: Turn a trading idea described in plain language into exact rules and backtest it on historical 1-minute data with TraderWAI, then explain the result honestly. Use when the user asks whether a strategy works, wants to test a setup, or shares a YouTube or social media strategy.
---

# Honest strategy backtests with TraderWAI Charts

Use `backtest_strategy`. Never compute a backtest yourself from candles.

1. **Write the rules first.** Restate the idea as exact rules before testing: symbol, timeframe, session or time window, entry condition, stop loss, target (in R or price), and any filter. List anything that is too vague to test and pick a sensible default, saying which one you picked.
2. **Include costs.** Pass realistic spread and commission when the tool allows it; a result without costs flatters the strategy.
3. **Run it.** Call `backtest_strategy` with the rules. If the period is limited by the user's plan, say so.
4. **Read the result like a risk manager:**
   - number of trades (fewer than about 30 proves very little);
   - win rate, total R and R per trade;
   - maximum drawdown and the longest losing streak;
   - whether the result depends on a few big trades or one period.
5. **Compare one change at a time.** If the user wants to improve it, change one rule or filter per run and compare, so they can see what actually helped.
6. **Show it.** Offer to draw recent trades or the setup's levels with `draw_chart`.

Rules:
- Past results don't guarantee future results; say it once, plainly.
- If the tool returns `PLAN_LIMIT`, explain the limit and offer `get_upgrade_url` only if the user wants a longer history.
- Don't call a strategy profitable from a small sample or a result that disappears after costs.
