<p align="center"><img src="logo.png" width="96" alt="TraderWAI"></p>

# TraderWAI Charts plugin for Claude

Live trading charts, exact market data and strategy backtests inside Claude, from [TraderWAI](https://traderwai.com), plus three skills that make Claude analyse the markets the way a careful trader would.

![Claude draws its analysis on a live gold chart](ai-draws-on-your-chart.png)

## What it does

- **Live charts** for 40 symbols: major and cross forex pairs, gold, silver, oil, natural gas, stock indices, index and energy futures, Bitcoin and Ethereum, from 1 minute to monthly.
- **Charts marked with Claude's analysis:** support and resistance, supply and demand zones, trendlines, Fibonacci, patterns and the levels of a trade plan, drawn on a real chart.
- **Exact OHLC candles and the latest price,** so the levels in the analysis are precise.
- **Backtests:** describe a rule in plain language (breakouts, moving average crosses, fair value gap retests, liquidity sweeps, session ranges, time windows) and get every trade, the win rate, the total in R and the drawdown, on historical 1-minute data.

### Skills included

- **market-analysis:** top-down analysis (higher timeframe first, then the entry timeframe), key levels from the exact data, bullish and bearish scenarios, drawn on the chart.
- **strategy-backtest:** turns an idea (including one from YouTube or social media) into exact rules, backtests it with costs and explains the result honestly.
- **trade-plan:** entry, stop, targets, invalidation and position size from your risk, drawn on the chart.

## Read-only

Every tool only reads market data or runs a calculation. This plugin does not connect to brokerage accounts, cannot place or manage orders and never moves money. It is an analysis tool, not investment advice; trading involves risk of loss.

## How it works and what data it sends

The plugin adds one remote MCP server, `https://mcp.traderwai.com/charts` (Streamable HTTP). It runs no code on your computer.

- The first time Claude uses it, you sign in with a TraderWAI account (OAuth, free to create). TraderWAI receives your account's email to identify you.
- Each tool call sends TraderWAI the request Claude makes: the symbol, timeframe and, for marked charts and backtests, the levels or rules Claude passes. TraderWAI returns chart images, candles, prices or backtest results.
- TraderWAI stores the marks Claude draws so you can open them on a live chart, and counts usage per account for the daily plan limits. It does not receive your conversation, only the tool calls.

Privacy policy: https://traderwai.com/en/privacy · Terms: https://traderwai.com/en/terms

## Plans

Charts and market data are unlimited on every plan, including the free one. The free plan has daily limits on marked charts and backtests; paid plans extend them and the backtest history.

## Support

- Docs: https://traderwai.com/en/docs
- Contact: https://traderwai.com/en/contact · info@traderwai.com

Operated by FLEXIN AGILE LTD (United Kingdom). Licensed under CC BY 4.0 (see LICENSE).
