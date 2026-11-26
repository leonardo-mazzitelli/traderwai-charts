---
name: trade-plan
description: Build a written trade plan for a symbol from live TraderWAI charts, with entry, stop loss, targets, invalidation and position size from the user's risk, and draw it on the chart. Use when the user asks for a trade idea, an entry, a stop and target, or how big a position should be.
---

# Trade plan with levels and risk

TraderWAI Charts is read-only: it can't place orders. The user decides and places any trade on their own platform.

1. **Context.** Follow the top-down steps of the market-analysis skill (higher timeframe, entry timeframe, exact levels from `get_ohlc`, latest price from `get_quote`).
2. **The plan:**
   - direction and the reason in one line;
   - entry (market, or a limit or stop level) and the condition that triggers it;
   - stop loss at a level that invalidates the idea, not at an arbitrary distance;
   - one or two targets, with the reward-to-risk of each;
   - what cancels the plan (time or price).
3. **Size from risk.** If the user gives account size and risk per trade (for example 1%), compute the position size from the stop distance and show the maximum loss in money. Say that contract sizes and pip values differ between brokers and must be checked on their platform.
4. **Draw it** with `draw_chart`: entry, stop, targets and the key level.

Rules:
- Present it as a plan to review, never as a recommendation or a sure trade.
- If the stop would be too close to be realistic given recent candles, say so.
- Remind the user that trading involves risk of loss and this is not investment advice.
