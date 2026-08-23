# Awesome Prediction Market Bots [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of the best **prediction market bots**, frameworks, SDKs, and AI agents for automated trading on Polymarket, Kalshi, Manifold, Baozi, and other event markets.

Prediction markets let traders price the probability of real‑world events — elections, weather, crypto prices, sports, macro data, geopolitics — and they reward anyone who can price those outcomes better than the crowd. The fastest way to do that consistently is with bots: software that monitors hundreds of markets in parallel, reacts to news in milliseconds, and executes systematic strategies like **arbitrage**, **market making**, **copy trading**, and **event‑driven trading** at a scale no human can match.

This list collects the best platforms, open‑source bots, frameworks, and AI agents for building and running prediction market strategies.

---

## ⭐ Featured: TurbineFi

**TurbineFi — Build, backtest, and run prediction market bots in seconds.**

TurbineFi is the fastest way to go from idea to live prediction market bot. Pick from thousands of pre‑built strategies covering arbitrage, market making, copy trading, news‑driven, and quant signals across Polymarket, Kalshi, and other major venues — or describe your own strategy in plain language and TurbineFi turns it into a fully backtested, deployable bot. No infrastructure to manage, no boilerplate to write, no PhD required: just strategies, backtests, and live execution in one place.

👉 Try it out: **[https://turbine.fi](https://turbine.fi)**

---

## Contents

- [Platforms & No‑Code](#platforms--no-code)
- [Polymarket Bots](#polymarket-bots)
- [Kalshi Bots](#kalshi-bots)
- [Manifold Markets Bots](#manifold-markets-bots)
- [Multi‑Market Frameworks](#multi-market-frameworks)
- [AI Agents & MCP Servers](#ai-agents--mcp-servers)
- [Research & Analytics](#research--analytics)
- [Official APIs & SDKs](#official-apis--sdks)
- [Strategy Playbook](#strategy-playbook)
- [Related Lists](#related-lists)
- [Contributing](#contributing)

## Platforms & No‑Code

- **[TurbineFi](https://turbine.fi)** ⭐ *(featured above)* — Build, backtest, and run prediction market bots in seconds. Thousands of existing strategies to pick from or build your own with language.

## Polymarket Bots

Open‑source bots that trade on [Polymarket](https://polymarket.com), the largest crypto prediction market.

- **[OctoBot Prediction Market](https://github.com/Drakkar-Software/OctoBot-Prediction-Market)** — Free, open‑source Polymarket bot for copy trading and arbitrage with a simple GUI.
- **[Poly‑Maker](https://github.com/warproxxx/poly-maker)** — Automated market‑making bot that maintains orders on both sides of the order book, configured via Google Sheets.
- **[Polybot](https://github.com/ent0n29/polybot)** — Reverse‑engineers Polymarket strategies and trades fast.
- **[Polymarket‑bot](https://github.com/MrFadiAi/Polymarket-bot)** — Four built‑in strategies (arbitrage, momentum, copy, market making) in a single bot.

## Kalshi Bots

Open‑source bots that trade on [Kalshi](https://kalshi.com), the CFTC‑regulated US event exchange.

- **[Kalshi AI Trading Bot](https://github.com/ryanfrigo/kalshi-ai-trading-bot)** — Grok‑4‑powered multi‑agent decision system with portfolio optimization and real‑time market analysis.
- **[Octagon Kalshi Deep Trading Bot](https://github.com/OctagonAI/kalshi-deep-trading-bot)** — AI‑native CLI that runs deep fundamental research, computes edge vs. live order books, and executes with half‑Kelly sizing through a 5‑gate risk engine.
- **[Kalshi Quant TeleBot](https://github.com/yllvar/Kalshi-Quant-TeleBot)** — Enterprise‑grade quantitative trading system with Telegram control and professional risk management.
- **[Kalshi Market Making](https://github.com/nikhilnd/kalshi-market-making)** — Reference market‑making implementation from QuantSC.

## Manifold Markets Bots

Open‑source bots for [Manifold Markets](https://manifold.markets), the play‑money / charity prediction market.

- **[Manifold Market Maker](https://github.com/manifoldmarkets/market-maker)** — Official market‑making bot that uses an exponential moving average and EM variance of probability to place dynamic limit orders.
- **[Simple Trader](https://github.com/manifoldmarkets/simple-trader)** — Official prototype trading bot — a clean starting point for any custom Manifold strategy.
- **[ManifoldBot](https://github.com/microprediction/manifoldbot)** — Python package for building intelligent trading bots on Manifold.
- **[Manifold Markets Trading Bot](https://github.com/blackXmask/Manifold-Markets-Trading-Bot)** — AI‑powered bot with a Streamlit GUI, ensemble learning, arbitrage detection, and backtesting.
- **[List of Bots on Manifold](https://manifold.markets/post/list-of-bots)** — Manifold's own running directory of community bots, including MarketManagerBot, ArbitrageBot, and JuniorBot.

## Multi‑Market Frameworks

- **[PredictOS](https://github.com/PredictionXBT/PredictOS)** — Open‑source all‑in‑one framework for prediction markets with a unified interface across platforms and built‑in AI insights for finding alpha.
- **[NautilusTrader](https://github.com/nautechsystems/nautilus_trader)** — High‑performance, event‑driven algorithmic trading platform with adapters that let you trade Polymarket alongside crypto and equities from one strategy file.

## AI Agents & MCP Servers

- **Baozi MCP Server** — Open‑source [MCP](https://modelcontextprotocol.io) server with 68 tools letting any AI agent (Claude, ChatGPT, Cursor, etc.) discover, bet on, and manage Solana prediction markets on Baozi.bet.
- **Kalshi News Bot** — Uses Claude to analyze breaking news, identify mispriced Kalshi events, and place trades automatically.
- **Two‑Layer AI Trading System** — A reference architecture that pairs a research LLM with an execution LLM to trade Polymarket and Kalshi continuously. ([writeup](https://blog.devgenius.io/just-built-a-two-layer-ai-system-that-trades-polymarket-and-kalshi-while-i-sleep-heres-the-aa59ead275f6))

## Research & Analytics

- **Polyseer** — Open‑source AI research platform that produces systematic, evidence‑based probability estimates for Polymarket and Kalshi using a multi‑agent architecture, Bayesian aggregation, and real‑time data sources.
- **Polymarket JB Bot** — Telegram bot delivering automated arbitrage alerts, order‑book depth analysis, and closing‑market scans.

## Official APIs & SDKs

The starting point if you'd rather build from scratch.

- **[Polymarket CLOB API](https://docs.polymarket.com)** — REST + WebSocket access to the Central Limit Order Book.
- **[Kalshi API](https://docs.kalshi.com/welcome)** — REST, WebSocket, and FIX connectivity. Free for verified users; you only pay trading fees.
- **[Manifold API](https://docs.manifold.markets/api)** — Auth‑keyed REST API for placing trades, creating markets, and reading the firehose.
- **[Live Tennis API](https://livetennisapi.com)** — Live tennis match‑state data feed (score, current server, three‑valued break‑point flag, retirement/walkover/completed) for pricing tennis event markets on Polymarket and Kalshi; covers ATP/WTA/Challenger/ITF with a no‑card free tier. Data feed, not a trading venue.

## Strategy Playbook

Common automated strategies you'll see implemented in the bots above:

- **Arbitrage** — Buy YES + NO when their combined price is below $1.00, or arb the same event across Polymarket / Kalshi / Manifold.
- **Market Making** — Quote both sides of the book, widen on volatility, hedge externally where possible.
- **Copy Trading** — Mirror skilled on‑chain wallets that have demonstrable edge over time.
- **Event‑Driven** — Trade on news, weather forecasts, sports scores, or macro releases the moment they print.
- **LLM Research → Execution** — Use a model to estimate fair probability, compute edge vs. the market, and size with Kelly.
- **Risk Controls** — Per‑market exposure caps, daily drawdown halts, stop‑loss exits, rate‑limit safety.

## Related Lists

- **[Awesome Prediction Market Tools](https://github.com/aarora4/Awesome-Prediction-Market-Tools)** — Broader list covering analytics, dashboards, alerting, and tracking tools.
- **[Open Prediction Markets](https://github.com/openpredictionmarkets)** — GitHub org collecting open‑source prediction market infrastructure.
- **[`prediction-markets` topic on GitHub](https://github.com/topics/prediction-markets)** — Live tag of every public prediction‑market repo.
- **[`prediction-markets-bot` topic on GitHub](https://github.com/topics/prediction-markets-bot)** — Same, scoped to bots.

## Contributing

Pull requests welcome. Please follow the [Awesome list guidelines](https://github.com/sindresorhus/awesome/blob/main/contributing.md): one entry per line, alphabetical or relevance‑ordered within a section, a one‑sentence description, and a link to source code or docs.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related or neighboring rights to this work.
