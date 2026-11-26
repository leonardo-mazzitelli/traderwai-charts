---
name: market-analysis
description: Top-down technical analysis of a market (forex, gold, indices, oil, futures or crypto) on live TraderWAI charts, with the key levels drawn on the chart. Use when the user asks to analyse a symbol, read the trend, find support and resistance, or asks "where is gold going".
---

# Top-down market analysis with TraderWAI Charts

Use the TraderWAI Charts tools. Never invent prices or draw charts yourself: every level must come from the tools.

1. **Find the symbol.** If the user's symbol is ambiguous (for example "gold", "Nasdaq", "oil"), call `list_symbols` and use the exact TraderWAI symbol (for example `XAU_USD`, `NAS100_USD`, `WTICO_USD`).
2. **Higher timeframe first.** Call `get_chart` on the higher timeframe (D1 or H4) to read the structure: trend, swing highs and lows, ranges.
3. **Entry timeframe.** Call `get_chart` on the lower timeframe the user trades (H1, M15 or M5).
4. **Exact levels.** Call `get_ohlc` to read precise highs, lows and closes for the levels you mention, and `get_quote` for the latest price. Quote levels from the data, not from the image.
5. **Show it.** Call `draw_chart` once with the 2–4 levels or zones that matter, any trendline, and, if the user wants a trade idea, the entry, stop and targets.
6. **Answer briefly:**
   - trend on each timeframe in one line each;
   - the levels that matter and why (how many times price reacted there);
   - a bullish and a bearish scenario, each with the level that confirms it and the level that invalidates it.

Rules:
- Give scenarios, not certainties. Never promise a direction or a result.
- Say how fresh the data is when it matters (the feed updates every minute; markets close at weekends except crypto).
- If a tool returns `PLAN_LIMIT`, don't retry: explain the daily limit in plain words and offer `get_upgrade_url` only if the user wants more.
- Close with a short reminder that this is analysis, not investment advice.
