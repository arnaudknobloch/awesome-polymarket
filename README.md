# Awesome Polymarket

> A curated, link-verified list of tools, libraries, bots, datasets, and resources for the Polymarket ecosystem.

Polymarket is a prediction market where users trade on the outcome of future events. This list collects the software built around it: whale trackers, copy-trading engines, market-making bots, SDKs, historical datasets, and MCP servers for AI agents.

**Every link here was checked on 2026-08-11.** Entries that 404, resolve to a parked domain, or point at a Chrome Web Store page that no longer exists have been removed rather than carried forward. If you find a dead link, [open an issue](../../issues).

## Contents

- [Official Resources](#official-resources)
- [Copy Trading](#copy-trading)
- [Arbitrage & Cross-Platform](#arbitrage--cross-platform)
- [Trading Bots & Automation](#trading-bots--automation)
- [Whale Tracking](#whale-tracking)
- [Trader Scoring & Wallet Analysis](#trader-scoring--wallet-analysis)
- [General Analytics](#general-analytics)
- [Alerts](#alerts)
- [API Libraries & SDKs](#api-libraries--sdks)
- [Data APIs & Datasets](#data-apis--datasets)
- [AI Agents & MCP Servers](#ai-agents--mcp-servers)
- [Browser Extensions](#browser-extensions)
- [Directories](#directories)
- [Educational Resources](#educational-resources)
- [Community](#community)
- [Contributing](#contributing)

## Official Resources

- [Polymarket](https://polymarket.com/) - The platform itself.
- [Polymarket Documentation](https://docs.polymarket.com/) - Developer documentation and API reference.
- [Polymarket 101](https://docs.polymarket.com/polymarket-101) - Official introduction to how the markets work.
- [API Quickstart](https://docs.polymarket.com/quickstart) - Getting started with programmatic trading.
- [Polymarket News](https://news.polymarket.com/) - Official news and market commentary.
- [Polymarket on GitHub](https://github.com/Polymarket) - Official repositories.
- [Gamma API](https://gamma-api.polymarket.com/) - Market metadata and event data.
- [CLOB API](https://clob.polymarket.com/) - Central limit order book, order placement and market data.

## Copy Trading

- [PredCopy](https://predcopy.com/) - Whale tracking and composite trader scoring paired with an execution engine that mirrors a followed wallet under configurable bet sizing, max exposure, and stale position exit rules. Telegram alerts and an MCP server.
- [CopyTrail](https://copytrail.org) - Mirrors top traders' on-chain fills into your own wallet, with a free paper mode to verify fills before going live and an ECIES-encrypted trading key.
- [FrenFlow](https://www.frenflow.com/copytrading) - Non-custodial block-0 copy trading across Polymarket and Kalshi, mirroring a leader's fills in the same block via mempool detection. Per-trade stake caps and HFT-bot flagging.
- [Polyfollow](https://www.polyfollow.com/) - Trader search and analytics with public wallet profiles, comparison tools, and automated copy trading. Copied orders carry a builder fee of 1% on taker fills and 0.5% on maker fills; no subscription.
- [PolyTrackers](https://polytrackers.com/) - Copy Polymarket traders or test their trades with a free $10,000 paper wallet. On supported sports markets, agents can compare current sportsbook consensus with the Polymarket price for their order size after fees and paper trade a price gap.
- [Polyman](https://t.me/PolymanApp_bot) - Telegram Mini App and web app for copy-trading top traders with AI-scored signals.
- [Polycool](https://polycoolapp.com/) - Mobile app for Polymarket copy trading: copies any trader or wallet automatically, follows smart money in real time and trades 30,000+ prediction markets (iOS, Android, Telegram).
- [PolyBot](https://polybot.trading/) - Telegram interface for copying public Polymarket traders through a user-controlled Safe wallet, with configurable sizing, market filters, and daily caps. Standard fee: 1% of successful trade volume.
- [Garnet](https://github.com/AndreySchurko/garnet-polymarket) - Self-hosted copy-trading engine in Rust that mirrors wallets you choose. Detects their trades three independent ways (RTDS websocket, /activity polling, Polygon logs), caps exposure per event, stops on a daily loss, and runs a shadow mode at real fees beside live. Telegram control; keys stay on your server. Source-available (BUSL-1.1), free for individuals.
- [Whalidate](https://whalidate.com/) - Scores Polymarket wallets on settled trades, worst drawdown and share of profit from one trade, and copies new trades from the wallets you choose when they pass your rules (price band, slippage cap, categories, caps). Paper trading is free; live trading is a monthly or yearly plan with no per-trade fee.
- [NullClear](https://nullclear.com/) - Audits Polymarket wallets for net copier PnL after category taker fees and simulated 0.5–2¢ fill-delay slippage, ranks wallets by copyability grade (A–F), and runs a non-custodial paper and live CLOB V2 guarded execution terminal with webhook alerts. Free calculator, leaderboard, wallet audits, and paper mode; optional prepaid passes or x402 USDC for high-volume policy API calls.
- [Nexpoly](https://nexpoly.app/) - Copies a chosen wallet onto your own Polymarket wallet, detecting its trades in the Polygon mempool, with a price cap, take-profit/stop-loss, exit copying and a wallet finder that filters out bots, arbitrage and one-lucky-bet wallets; the key sealing and order code is [open source](https://github.com/Nexpoly/nexpoly). Paid flat subscription with no fee on trades, 5-day paper trial.
- [PolyQuant](https://polyquant.vip/) - Non-custodial Polymarket copy trading: pick a wallet from a daily board or paste any address, test the copy on paper, then go live with a session key that trades inside your limits and cannot withdraw. Paper copies are free; live orders carry a 1% fee.

## Arbitrage & Cross-Platform

- [PredRadar](https://predradar.com/) - Cross-platform aggregator for Polymarket, Kalshi, and Betfair with live prices, an arbitrage scanner, a JSON API, and an MCP server.
- [OddsShift](https://oddsshift.com/) - Comparison across Polymarket and Kalshi with AI analysis of price divergences, arbitrage detection, and smart money tracking.
- [PredMart](https://predmart.com) - Non-custodial margin account: trade with up to 5x leverage, or borrow USDC against prediction-market shares you already hold. Built on Polygon.
- [OddsFantasy](https://oddsfantasy.com/) - Scans Polymarket and Kalshi sports markets against Pinnacle's no-vig line and 50+ sportsbooks and exchanges for value bets and arbs, with taker fees and commission taken off first. Free terminal, calculators and feed previews; full feeds $80 per 30 days.
- [Bellwether Arbitrage Scanner](https://bellwether.market/tools/kalshi-polymarket-arbitrage/) - Hand-paired Polymarket and Kalshi markets with both books' bid/ask per outcome, the cheapest YES+NO lock, and net per $1 after both venues' taker fees. Free, no signup, refreshed every 15 minutes.
- [Can I Bet In?](https://canibetin.com) - Free US state-by-state legality map for Polymarket, Kalshi and PredictIt, plus a live Kalshi vs Polymarket vs PredictIt price-gap tracker and a public JSON feed refreshed about every 60 seconds. No signup.
- [Kalshi vs Polymarket US Fee Calculator](https://evdesk.ai/tools/kalshi-vs-polymarket-fee-calculator) - Works out the taker fee on the same order at Kalshi and at Polymarket US from a price, a size and your 30 day volume tier, using the Polymarket US tiers in force since Nov 6, 2026 (0.095 down to 0.0695), and shows the gap for each tier. Free, no signup, runs in the browser.
- [PairWatch](https://pairwatchalerts.com) - Hand-verified Polymarket x Kalshi same-question pairs with line-by-line settlement-rule diffs; free Telegram alerts only when the net spread is 0.5%+ after both venues' taker fees at 500 shares walked on real order books. Read-only, no trading. Free.
- [Dissonance.fi](https://dissonance.fi/) - Matches the same event across Polymarket, Kalshi, Limitless, ProphetX and Novig and flags price gaps after taker fees and order-book depth. Free real-time Telegram alerts; paid Pro feed with API and WebSocket ($19 per 30 days or a weekly plan, crypto prepaid).
- [Crypto Alpha Scanner](https://cipherhouse-hq.github.io/crypto-alpha-scanner/) - Client-side Polymarket Gamma API bid/ask spread scanner over the top 50 active markets by volume, alongside Hyperliquid vs Binance perpetual funding-rate arbitrage. Free web terminal; optional $19 USDC Pro Bot Kit (Telegram/Discord alerts, manual delivery).
- [Prow](https://prowdex.com/predictions) - Non-custodial app that lists Polymarket, predict.fun and Hyperliquid prediction markets in one feed, shows each venue's price for the same event, and places bets from your own account on each venue. 0% Prow fee until Dec 31, 2026, then 1% (none on predict.fun).
- [Slay Money](https://www.slay.money/) - Trade Polymarket and Hyperliquid HIP-4 markets in one app, routed to the better order book when an event is listed on both. Free, with a 0.15% trading fee, plus a REST API and MCP server.
- [PolyRadar](https://kentsmallt.github.io/polyradar/) - Free, zero-login browser scanner for Polymarket that ranks active markets by bid/ask spread, shows CLOB order-book USD depth imbalance within 5 cents of the mid, and flags multi-outcome NegRisk events whose executable ask prices sum away from 1, plus an EV and Kelly edge calculator with taker fees and slippage. Open source (MIT): [GitHub](https://github.com/kentsmallt/polyradar).
- [Vektor](https://vektorodds.com/) - Compares 15+ crypto sportsbooks with Polymarket pre-match and live, lists arbs after both legs' fees, and opens the sportsbook bet slip while buying the Polymarket side from the app. 3 days free via the Telegram bot, then from $99 per 30 days.
- [ProbDeck](https://probdeck.com/) - Free real-time odds screen showing Polymarket and Kalshi side by side, with an after-fee +EV and arbitrage scanner, a whale radar for large trades, and free alerts by browser, Telegram or Discord. No sign-up; read-only, it links out to the venues and does not place orders.
- [PredSpread](https://diaphano.us/markets/) - Read-only Polymarket and Kalshi spread scanner comparing live order books, 24h movers, and two-leg arbitrage net of Kalshi quadratic taker fees, with a Telegram alert channel, free JSON/API preview (15 rows), and optional x402 pay-per-call ($0.01 USDC) or Pro access ($29 USDC).

## Trading Bots & Automation

### Strategy & Execution

- [predtools](https://predtools.com/) - Source-available trading bots for Polymarket and Kalshi with a strategy library, sold as one-time purchases.
- [antflow](https://antflow.live) - Autonomous trading bot with risk guardrails and disciplined exits, results shown on a public live wallet rather than a backtest.
- [polymarket-settlement-bot](https://github.com/LuciferForge/polymarket-settlement-bot) - Auto-redeems resolved positions back to USDC.
- [Melbo](https://melbo.io/) - Melbo is a non-custodial interface to prediction markets: trade Yes/No shares on real-world events, where the price shows the market's probability. Free to use; trading fees (1% on market orders + liquidity fee).
- [pm-hftbacktest](https://github.com/mileswangs/pm-hftbacktest) - High-frequency trading and market-making backtesting for Polymarket, written in Rust with a Python API. Replays tick-level L2 order book and trade data with queue position, latency and fee models. Free and open source (MIT).
- [EVPLUS](https://www.evplus.ai/) - Hosted Polymarket trading bot: runs five strategies 24/7 from your own wallet with a trade-only key that cannot withdraw. Last 30 days of results, after fees and losses included, are public on its Track Record. Paid: $3.30 per bot per day, billed only while it runs.
- [Axhorizon Polymarket Desk](https://github.com/Axhorizon/axhorizon-desk) - Windows desktop app for the 5-minute crypto Up/Down markets (BTC, ETH, SOL, XRP, DOGE, BNB, HYPE). Build rule-based models without code, paper-trade them, backtest them on order books the app records itself, and run them live from your own wallet with stake, spend and daily-loss limits. Keys stay on your PC. Free and open source (GPL-3.0).
- [Fera Terra](https://feraterra.app/) - Local C++23 L3 FIFO order-book simulator and `py-clob-client` paper-trading proxy (`pip install feraterra`) that tracks `$0.001`-tick resting queue priority, CTF collateral splits, and cancel-window latency, outputting FIFO vs. naive PnL and post-fill markout curves. Free local hobby tier; paid plans from $49/mo.
- [VaultBook Lite](https://github.com/franvault/vaultbook-lite) - Pure-Rust, zero-npm, read-only Polymarket CLOB V2 L2 orderbook TUI, latency/gap monitor, deterministic shadow/dry-run slippage simulator, and local SQLite audit logger with compile-time egress host allowlisting and automated zero-exfiltration audit. Free and open source (MIT/Apache-2.0).
- [Freight Train](https://github.com/edtool79-collab/freight-train) - Free, open-source local paper terminal for Polymarket BTC 5-minute Up/Down markets, with live order books for both sides, fee-adjusted break-even, simulated fills with delay and backtest/replay. No wallet signing or automated orders.
- [EventSettle](https://eventsettle.app/) - Telegram bot for trading prediction markets on Solana, with markets and execution supplied through Jupiter. Custodial: the bot holds the wallet key, which you can export. 1% fee on buys.

### Official

- [Polymarket Agents](https://github.com/Polymarket/agents) - Official AI agent framework with LLM integration and a modular architecture.
- [poly-market-maker](https://github.com/Polymarket/poly-market-maker) - Official CLOB market maker with bands or AMM strategy, and Docker support.

### Market Making

- [poly-maker](https://github.com/warproxxx/poly-maker) - Automated market-making bot with Google Sheets configuration and position merging.
- [polymarket-marketmaking](https://github.com/elielieli909/polymarket-marketmaking) - Band-based market-making bot with automated order management.
- [polymm](https://github.com/kachence/polymm) - Sports market-making and arbitrage bot in Python. De-vigs sportsbook odds, quotes limit orders, and hedges to lock the arb.
- [PolyPulse CLOB Scanner](https://github.com/devtino2605/polypulse-clob-scanner) - Python CLI and browser calculator that ranks Polymarket CLOB liquidity-reward pools by live order-book depth within each pool's spread limit. Free and open source (MIT); optional paid Pro bundle.

### Specialized

- [Polymarket Weather Command Center](https://github.com/testedmedia/polymarket-weather-command-center) - Apache-2.0 dashboard for temperature markets: multi-model forecasts, live ASOS/METAR airport observations, bucket probabilities, and market edge across 41 cities.
- [WinWeatherBot](https://winweatherbot.com) - Automated weather trading with a 138-model forecast ensemble, correlation-aware sizing, and sub-200ms execution.
- [OpenThomas](https://github.com/PredictionMarketTrader/openthomas) - Open-source (MIT) Python AI agent (`pip install openthomas`) that trades weather and temperature markets on Polymarket and Kalshi using a 7-model forecast consensus, station-bias hindcasting, and fractional Kelly sizing.
- [polymarket-odds-scanner](https://github.com/LuciferForge/polymarket-odds-scanner) - Finds mispriced sports markets by comparing Polymarket prices against sportsbook odds.

## Whale Tracking

- [PolyTrack](https://polytrack.org/) - Whale tracking with real-time alerts, leaderboards, P&L tracking, and trader profiles.
- [Polywhaler](https://polywhaler.com/) - Tracks $10k+ trades with insider activity detection.
- [PolyTrace](https://polytrace.app) - Free tracker for a subset of public Polymarket fills of $1,000+, showing each proxy wallet's P&L and win rate, withheld under 20 decided positions. Coverage limits stated, public methodology, Chrome extension.
- [Whalefax](https://whalefax.com/) - Whale leaderboard with a full history rebuild that recovers unredeemed losing positions other trackers miss. Free, no signup.
- [EdgeMarket](https://edgemarket.co/) - Whale radar over 144k tracked Polymarket wallets, ranked by measured alpha rather than displayed P&L, plus a public register of 5-minute BTC/ETH/SOL/XRP calls confirmed at T+180s with misses included, and funding/OI/liquidations on four venues. Free tier for the register; live signals and Telegram alerts from $39/mo.
- [WhaleTracker](https://whale-tracker-lovat.vercel.app) - Free real-time whale dashboard with $10K+ trade filtering, hot markets, and buy/sell bias analytics.
- [Tips (x.tips / sg.tips)](https://x.tips/) - Live feed of new orders from Polymarket and Kalshi traders who are profitable on settled results, with each trader's profit, win rate, ROI and order history, plus match probability charts for sports and esports. Free to browse; some features need a paid membership.
- [Bellwether Whale Tracker](https://bellwether.market/tools/polymarket-whale-tracker/) - Latest 100 Polymarket taker trades of $25,000 or more, with market, side, price, size and a link to the trader's profile. Free, no signup, refreshed every 15 minutes.
- [SharpWake](https://sharpwake.com/) - Tracks Polymarket buys of $1K+ and publishes what copying each signal type returned when bought 0, 1, 3 and 10 minutes later at the real ask, fees included, losses counted. Free site and Telegram channel; real-time Telegram alerts are paid.
- [PrognosX](https://prognosx.com/en) - Sports data terminal for Polymarket: large pre-match bets and match cards. Free tier with a 30-minute delay; Pro is $9 a month.
- [Pariflow Whale Alert](https://pariflow.com/whale-alert) - Live tape of large Polymarket and Kalshi trades, filterable by venue, topic, size and result. Free, no signup.

## Trader Scoring & Wallet Analysis

Tools that try to separate skill from luck before you follow a wallet.

- [PolyScore](https://polytrading.app) - Skill-vs-luck wallet ratings (0-100) built from full on-chain trade history. Free wallet check and a scored leaderboard with bots filtered out.
- [OVERROUND](https://overround.pro/) - Grades wallets on price-relative accuracy over independent resolved events, and publishes a graded ledger of every alert sent, losses included.
- [Cobia Picks](https://cobiapicks.com) - Scores signals from proven wallets with a trained model, then grades every pick in public. 2,000+ resolved, losses included.
- [0xinsider](https://0xinsider.com/) - Grades Polymarket wallets S to F from settled P&L; [graded as of each trade](https://0xinsider.com/research/do-wallet-grades-predict-outcomes) across 79,580 buys of $10,000 or more, S wallets beat the price and B wallets did not, with the SQL published. The grade appears on sports and esports boards showing how much graded money holds each side of a game, and beside every large trade; free for the leaderboard, trader profiles and grades, $25/wk for the live feed, REST API and hosted MCP server.
- [polymarket-honest-tools](https://github.com/yntymacho/polymarket-honest-tools) - Copy-trade validator that tests whether a wallet's edge survives realistic fills, fees, and out-of-sample data before you copy it.
- [polymarket-pnl](https://github.com/LuciferForge/polymarket-pnl) - Command-line P&L breakdown for any wallet, no API keys required.
- [PMWallets](https://pmwallets.com/) - Polymarket trader leaderboard computed from its own Polygon ledger, with wallets that trade as one scored as one trader, a 95% confidence interval on each win rate, and profit shown without the trader's best market. Free to browse; the WebSocket/webhook feed of followed traders' fills is paid ($0.01 per wallet per hour) and drives an MIT-licensed copy-trading bot.
- [PolyLens](https://polylens-zeta.vercel.app/tax-export) - Read-only Polymarket wallet FIFO P&L audit, IRS Form 8949 / Schedule D tax ledger, and pre-Dec 31 tax-loss harvest scanner (including unredeemed $0 redeemable positions). Free wallet preview, shareable trader card, and stdio MCP server (`npx -y polylens-mcp`); optional 15 USDC (single wallet) or 29 USDC (2-5 wallet bundle) on Base/Polygon for full CSV/PDF/Koinly/TurboTax exports, or 0.05 USDC per x402 JSON API call.
- [Ledger Check](https://koni20.github.io/ledger-check-demo/) - Compares closed-market P&L in a bot journal with cash flows in a legacy Polymarket wallet CSV and shows the source rows behind each difference. The browser tool is free and processes files locally, with an optional $49 one-time CLI for repeat checks.
- [polyfees](https://polyfees.com/) - Shows the fees any Polymarket wallet paid in the last 30 days, to the cent, next to the month's result as the profile shows it (before fees) and after fees. Also a monthly leaderboard of top traders ranked after fees. Free, no login.
- [DeFi Raptor](https://defiraptor.app/en/polymarket) - Logs every $1,000+ Polymarket order every 3 minutes and scores ~32,000 wallets on their full settled history by win rate minus average entry price, separating calibrated smart money (+5 pts edge at <=85¢ entry) from 96¢ bond clippers. Shows market-level money quality, whale cost-basis maps, and timestamped 3+ wallet consensus signals (1h delay), with its [out-of-sample backtest](https://defiraptor.app/en/polymarket/method) published. Free to browse in English and Spanish, no signup.
- [X-Ray Onchain](https://xrayonchain.com/) - Rebuilds a wallet's Polymarket record and outputs PnL, drawdown, a bot-or-human check and a 0 to 100 estimate of skill versus luck, with the score's backtest published. Free, with a leaderboard ranked by the score and a read-only API and MCP server.
- [Polyrank](https://polyrank.app/) - Scores every Polymarket wallet on forecasting skill (calibration, edge over the price paid, risk-adjusted return) instead of profit. Free wallet lookup and whale tracker; paid plans from $45/month add the AI Lab (simulated backtests), an API and an MCP server.
- [PolyHypeLedger](https://polyhype-ledger.hype-support.workers.dev) - Turns Polymarket and Hyperliquid activity into tax CSV files for Koinly, CoinTracker and Awaken Tax, including expired losing positions that were never redeemed. Free preview, one-time payment from $9 for the full export.
- [polyedge-audit](https://github.com/tibo-official/polyedge-audit) - Read-only Python command-line tool that checks whether a Polymarket wallet is worth copying after fees, order-book slippage and copy delay. Free and open source (MIT), no API key or wallet needed; custom reports are paid.
- [Event Ledger](https://eventledger.turleydesigns.com/) - Yearly Polymarket and Kalshi profit and loss worked out in the browser, shown as capital gains, Section 1256 and wagering views. Free yearly view, $19 records packet per tax year.
- [PolyDNA](https://polydna.io/) - Finds other addresses linked to a Polymarket wallet through shared keys and funding, and shows the combined PnL of the group. 3 free traces a day, paid plans for more.

## General Analytics

- [ProbScout](https://probscout.com/) - Compares independent GPT and Claude probability estimates for Polymarket and Kalshi markets, with resolution-rule and news analysis. Free market browsing, paid AI research.
- [Polyguana](https://polyguana.com/) - Analytics dashboard with trader leaderboards, whale tracking, portfolio performance, and real-time market data.
- [protodex.io](https://protodex.io) - Free screener and data API indexing 19,300+ markets.
- [TrueOdds](https://trueodds.win/) - AI fair-value engine, live signal feeds, whale and insider radar, and a trader screener over thousands of wallets.
- [Boosted Trading](https://boosted.trading) - Trading desk with in-app execution, P&L journaling, leaderboards, charts, quant signals, and risk management tools.
- [PolyMind](https://polyminds.netlify.app/) - Alert platform with 12 signal types (whale bets, volume spikes, coordinated wallets, reversals, late money) and multi-model AI analysis.
- [Airavat](https://airavat.xyz/) - Trading analytics with on-chain trader scoring, real-time trade filters, and paper or live auto-trade execution.
- [Dune Analytics](https://dune.com/browse/dashboards?q=polymarket) - Community dashboards for volume, open interest, and user analytics.
- [ClearMarket](https://github.com/JDSource/clearmarket) - Intelligence layer adding parsed resolution logic, catalyst calendars, and cross-platform mapping to raw Polymarket and Kalshi data.
- [Kahyna](https://kahyna.com/) - Prediction-market terminal: markets from Polymarket, Kalshi, Manifold, PredictIt and Limitless in one book, matched by outcome, with the cost of a $100 order where it reads the order book, its own probability estimates, and Polymarket wallet records judged against the odds they paid, under a short label, never a full address. Free to read within a daily lookup limit (5 a day without an account, 15 with one); Pro is paid, unlimited and adds alerts.
- [Glypse](https://glypse.ai/) - Market screener and event research for prediction markets, with briefings, social sentiment analysis, and a custom-pair arbitrage scanner. Free to use without an account.
- [Perfect Clock](https://perfectclock.cc/polymarket) - Timeline calendars that show Polymarket markets next to the events they resolve on (F1 sessions, NBA and NHL games, Fed and CPI decisions, daily BTC/ETH prices, rocket launches), in the viewer's time zone.
- [TrueHold](https://www.truehold.xyz/track/polymarket) - Portfolio tracker that reads Polymarket positions, resolved wins and realised P&L from a wallet address and counts them next to the same person's wallets and exchange accounts. Free to track; private beta with a guest demo.
- [Kalshi BTC 15-minute TradingView indicators](https://gitlab.com/cotes-ai-public/companion-indicators) - Free, open-source Pine Script indicators for Kalshi's BTC 15-minute markets (KXBTC15M): window shading, each window's approximated strike with a countdown and result colors, and BTC's distance from the strike.
- [PolyEase](https://polyease.app) - Independent third-party Polymarket client for market discovery, portfolio and order management, alerts, eligible wallet-authorized copy trading and stop loss, smart swing, and liquidity-reward information.
- [PolyShield Check](https://github.com/mazhouyi0-hub/polyshield-check) - Zero-dependency Python 3.10+ CLI (read-only public GET, no wallet or private keys) that audits Polymarket LP reward pools against live CLOB orderbooks for the `<$1/day` 00:00 UTC forfeiture cliff, `rewardsMinSize` (`scoring=false`) hikes, and 72h volatility, with local baseline diffing. Free and open source (MIT).
- [Pulse Arena](https://zerobox.fastmesh.dev/app/pulse-arena-pool) - Web dashboard tracking live Polymarket event odds with a quarter-Kelly edge calculator and multi-leg parlay builder. Free to browse odds and calculate edge, with optional one-time pro passes.
- [PolyEdgeFinder](https://polyedgefinder.co/en) - Compare historical Up/Down results across seven crypto assets, inspect public wallet trades and replay alert filters on past purchases. Web research is free, with optional paid Telegram alerts and custom radars.
- [PolyTRXR](https://polytrxr.com/) - Read-only analytics for Polymarket US: reviews your own trade history, researches BTC, ETH, SOL and XRP markets, and backtests price patterns on later holdout data. Never places orders. Paid ($10 first month, then $20/month), with a free fictional demo.
- [PolyOdds AI](https://www.polyoddsai.com/) - AI research estimates for Polymarket markets with public grading. Free tier, paid from $9/mo.
- [Press Tab](https://presstab.gg/) - Polymarket and Kalshi prices for esports matches (CS2, League of Legends, Valorant, Dota 2) with live scores, streams, price history and large-trade tracking. Free.
- [PredictScope](https://predictscope.app/) - Polymarket and Kalshi price board with AI research that weighs the evidence against each market's resolution rules, plus a dashboard of large Polymarket trades and wallet holdings. Free to browse; tracking and alerts need sign-in.
- [AI Predictor](https://aipredictorai.com/) - Polymarket signals: positions its models suggest entering and markets to watch, with smart-money wallet analysis and a public signal history. Free tier; a Pro subscription unlocks every signal and instant alerts. English, Russian and Spanish.
- [PolyGap](https://polygap.999solutions.fr/) - Desktop app that compares Polymarket odds with probability estimates made by two AI analysts, the second without seeing the odds, with dated sources, objections and limits in each report. It does not place bets or connect to a Polymarket account. Paid, €400 once.

## Alerts

- [EdgeForager](https://github.com/weijianzhg/edgeforager) - Flags Polymarket and Kalshi contracts where the YES price moves more than 15% between scans and at least $100 is available at each side’s best ask. Free, open-source dashboard for Linux and Apple silicon Macs with optional Telegram alerts.
- [Poly Radar Alerts](https://t.me/ZenoPolyRadarBot) - Telegram bot that sends Polymarket market-move notifications. A separate pay-per-call API for large trades costs $0.01 USDC per call.
- [PolyAlertHub](https://polyalerthub.com/) - Alerts on profitable traders, whales, and market trends, delivered by email or Telegram.
- [PolyOracleWatch](https://polyoracle-watch.hype-support.workers.dev) - Watches UMA oracle proposals, disputes and settlements for Polymarket markets on Polygon, plus large fills. Free dashboard and RSS feed with a 15-minute delay; the real-time feed and webhooks are $19 a month or $59 once.
- [ProbCall](https://probcall.com/) - Free CALL or SKIP alerts for Polymarket's BTC 5-minute Up/Down markets, delivered on Telegram, plus a free TradingView indicator. Each CALL is followed by WIN, LOSS or NO FILL, and every call is logged on a [public record](https://probcall.com/record).
- [ProbPing](https://probping.com/) - Polymarket and Kalshi price and probability-move alerts via Telegram, Discord, and email, with a live $5k+ Polymarket whale tape and fee calculator. Free tier and paid plans.
- [SignalRadar](https://github.com/vahnxu/signalradar) - Zero-dependency Python CLI that monitors markets for probability changes and pushes threshold alerts by webhook, Telegram, or file.

## API Libraries & SDKs

### Python

- [py-clob-client](https://pypi.org/project/py-clob-client/) - Official Python client for the CLOB, with order execution and market data.
- [polymarket-apis](https://pypi.org/project/polymarket-apis/) - Unified APIs with Pydantic models across CLOB, Gamma, Data, Web3, WebSocket, and GraphQL.
- [polymarket-pandas](https://pypi.org/project/polymarket-pandas/) - Pandas-native SDK wrapping every Polymarket API with DataFrame returns, pandera schemas, async support, and pagination.
- [polymarket-api-python](https://pypi.org/project/polymarket-api-python/) - Typed client to read Gamma markets, snapshot and stream the order book, and place orders with idempotent client order ids.
- [pmfees](https://pypi.org/project/pmfees/) - Exact trading fees and break-even for polymarket.com, Polymarket US and Kalshi, as a Python library and CLI. Free, MIT licensed.
- [polyedge-cli](https://github.com/vutantai95/polyedge-cli) - Zero-dependency Python CLI and library for binary EV, fractional Kelly sizing, multi-outcome Dutch-book arbitrage allocation, and Gamma API near-certainty yield scanning. Free, MIT licensed.
- [crypto-quant-calculators](https://github.com/StaRKCrypto/crypto-quant-calculators) - Zero-dependency JavaScript and Python library with Polymarket Kelly bet sizing and Yes/No arbitrage checks (pair cost, locked profit, fair probabilities), plus perp liquidation, funding-rate APR and position-sizing formulas. MIT licensed.

### JavaScript / TypeScript

- [@polymarket/clob-client](https://www.npmjs.com/package/@polymarket/clob-client) - Official CLOB client with order placement, market data, and WebSocket support.
- [@polymarket/sdk](https://www.npmjs.com/package/@polymarket/sdk) - Official SDK for proxy wallet interactions and trading.
- [@polymarket/embeds](https://www.npmjs.com/package/@polymarket/embeds) - Official embeddable web components for markets.
- [@polybased/sdk](https://www.npmjs.com/package/@polybased/sdk) - TypeScript toolkit with real-time data and WebSocket streams.
- [polymarket-data](https://www.npmjs.com/package/polymarket-data) - Community TypeScript client for public data with type safety.
- [@dicedhq/polymarket](https://jsr.io/@dicedhq/polymarket) - TypeScript client covering the CLOB and Gamma.

### Rust

- [polyfill-rs](https://github.com/floor-licker/polyfill-rs) - High-performance Rust client with latency-optimized data structures, zero-allocation hot paths, and CLOB support.

### Agent Framework Plugins

- [@theschein/plugin-polymarket](https://www.npmjs.com/package/@theschein/plugin-polymarket) - ElizaOS integration for AI agent trading.
- [@goat-sdk/plugin-polymarket](https://www.npmjs.com/package/@goat-sdk/plugin-polymarket) - GOAT SDK plugin for market data and betting.

## Data APIs & Datasets

- [PMXT](https://github.com/pmxt-dev/pmxt) - Open-source unified API for prediction market data across exchanges.
- [0xinsider research](https://github.com/0xinsider/research) - SQL, raw query output and market-clustered bootstraps behind four published studies of settled Polymarket trades. The grade study's market-level export is committed, so its confidence intervals reproduce with no database access. CC BY 4.0.
- [Marketlens](https://marketlens.trade/) - Tick-level historical order book data and trades, with a Python SDK and a backtesting REST API.
- [Telonex](https://telonex.io/) - Tick-level historical trades, quotes, order books, and on-chain fills via REST API and Python SDK.
- [TickFoundry](https://tickfoundry.com/polymarket-historical-data) - Historical Polymarket order books (top of book, plus 10 or 25 levels a side by plan, on every change since 21 Feb 2026), trades and on-chain fills, as Parquet or CSV per market per day or over a REST API. Paid plans from $29 a month per venue (Kalshi and Hyperliquid are sold too); a one-day sample bundle downloads free without an account.
- [outcometick](https://outcometick.com/) - Tick-level history of the 5- and 15-minute crypto Up/Down markets, with the Chainlink streams they settle on, order books, trade prints and each market's strike and outcome. Paid API with a free sample day.
- [Poly Tick Tape](https://polyticktape.com/) - Per-second Chainlink BTC/USD price and 60-second TWAP since 2026-08-14, the stream the 5-minute BTC Up/Down markets settle on, as daily gzipped JSONL files with SHA-256 checksums and a REST API. Paid; a free one-hour sample and MIT-licensed settlement scripts are on [GitHub](https://github.com/polyticktape/polymarket-btc-5m-examples).
- [polymarket-api](https://github.com/LuciferForge/polymarket-api) - Free, open-source REST API serving 10M+ historical price snapshots.
- [polymarket-historical-data](https://github.com/LuciferForge/polymarket-historical-data) - Open historical price dataset, 19M+ snapshots across 19,300+ markets.
- [polymarket-canary-tape](https://huggingface.co/datasets/oraclemangle/polymarket-canary-tape) - CC-BY-4.0 historical tape: 271M CEX trades and ~61M Polymarket WebSocket events with a dual-vantage overlap window for latency research.
- [Matched book sample](https://huggingface.co/datasets/Coyevans/mlb-polymarket-kalshi-matched-book-sample) - Order book sample labeled with settled outcomes, cross-matched against Kalshi.
- [Bitquery](https://bitquery.io/) - On-chain analytics and smart contract events for the Polymarket contracts on Polygon.
- [pdata](https://pdata.world/data) - Polymarket alongside Kalshi and 12 other venues in one schema: live prices and 24h volume, an archive of resolved markets, and single Polymarket trades since November 2022 as Parquet files, without parlays and price markets that repeat every 12 hours or faster. Free REST API with no key, an MCP server, nightly bulk files and a public read-only Postgres, CC BY 4.0.
- [SpectralEdge Public Signals API](https://spectralbot.cotes.ai/docs/) - REST and SSE API for Kalshi's BTC 15-minute markets (KXBTC15M): live markets plus model signals with confidence, entry price and edge, graded win or loss after settlement. Free trial, then paid.
- [Kalshi BTC 15-minute win rate by price](https://spectralbot.cotes.ai/learn/how-often-do-90-cent-contracts-win/) - Free CSV of how often YES won by 5¢ price bucket and time left, across 9,312 settled KXBTC15M markets.
- [PMData](https://pmdata.dev/) - Polymarket historical data at tick level: order book snapshots and updates, trades, and Chainlink data, collected colocated and ready for backtesting. Free tier of 600 downloads then 50 a month for data older than three weeks; $49/month for current data.
- [NeuPortal Forecast Ledger](https://neuportal.ai/experiment) - Public log of 7,400+ AI model forecasts on Polymarket questions, each stored with the market price at the time of the call, SHA-256-hashed and timestamped into Bitcoin with OpenTimestamps, then Brier-scored when the market resolves; so far the market scores better than the models. Free; data CC BY 4.0 on [Zenodo](https://doi.org/10.5281/zenodo.24051884), proof files on [GitHub](https://github.com/neuportalai-ui/experiment-proofs).
- [Veriql Forecast](https://forecast.veriql.app/) - 8-hour and 24-hour price ranges for BTC, ETH, SOL, XRP and NEAR, with the chance each price level (±1%, ±2% and up) is touched before the window ends or ends beyond it, for setting a model's odds against "above $X" and "reach $X" crypto markets. Forecasts are hash-chained and RFC 3161 time-stamped about three times a day, then scored; a [public mirror](https://github.com/josephtossi/veriql-forecast-record) copies the chain. Free JSON API; the record started Nov 2026.
- [Kalshi Eye](https://kalshieye.com/) - Polymarket order book changes, top of book, trades and on-chain fills since October 15, 2026, alongside Kalshi and Limitless plus Coinbase, Kraken, CF Benchmarks and Chainlink, as daily Parquet files, a REST API and an MCP server. Paid, with free sample files.
- [Libertatem UMA dispute data](https://github.com/criestefani/libertatem-security/tree/main/notes/2026-12-polymarket-disputes-moved-oracles) - Every UMA dispute on Polygon from Dec 2025 to Dec 2026 (4,728 on Polymarket questions), paired with the final answer, plus a script to re-collect it. Free, CC BY 4.0.
- [DataRelay Prediction Markets Scraper](https://apify.com/datarelay/prediction-markets-scraper) - Current Polymarket markets alongside Kalshi and Manifold in one schema: question, outcome probabilities, volume, liquidity and close date, by search or top markets, with scheduled probability alerts; JSON or CSV over a REST API. Paid per result ($1.20 per 1,000 markets on the free plan, which starts with free Apify credit).
- [Rivo](https://rivo.markets/docs) - Every Polymarket, Kalshi and Hyperliquid trade with each trader's settled record, served by REST API, SSE streams, webhooks and an MCP server, plus copy-trading and rule-based bots that run live through your own account. Paid, from $12 a week.
- [ROWNDTECH](https://rowndtech.com/) - Minute-by-minute temperature from 81 airport weather stations for trading weather markets, with the day's high and low, over a REST and WebSocket API and a dashboard. Paid, with a 3-day free trial.
- [DepthFeed](https://depthfeed.com/) - Recorded and live Polymarket order books, alongside Kalshi, over REST, WebSocket and MCP, with daily Parquet files of crypto markets from January 2026. Free tier with 7 days of history, paid plans for more.
- [polymarket-nest](https://github.com/nuthatch-org/polymarket-nest) - Decodes Polymarket OrderFilled logs on Polygon into local SQL tables and Parquet files, with fills, matches and hourly volume views. Free, runs on your machine with Node (npx).
- [MatchWire](https://matchwire.win/polymarket-api/) - Maps each sports game on Polymarket International and Polymarket US to the same game on Kalshi, Predict.fun and SX Bet (mapping only, no prices), keeping every venue's own market ID, over REST, SSE and MCP. API key required; paid from $99 a month, with a 14-day Starter trial.
- [ParlayAPI](https://parlay-api.com/docs) - REST API with sportsbook odds from about 30 sportsbooks, exchanges and fantasy apps alongside Polymarket match prices. Free plan of 1,000 credits a month, no card; paid plans from $5 a month.
- [GribStream](https://gribstream.com/demo/weather-prediction-markets) - Track daily high forecasts at Polymarket weather stations in nine US cities and see how many forecasts fall in each temperature range across runs. The weather API returns JSON or CSV on free and paid plans.
- [preddata-sdk](https://github.com/sardaukardsb/preddata-sdk) - Official Python client for Sardaukar Data, a paid archive of Polymarket, Kalshi and other venues, that queries Parquet files and rebuilds order books locally. The client is free (MIT), with free sample files for the first day of each month.

## AI Agents & MCP Servers

- [polymarket-mcp](https://github.com/LuciferForge/polymarket-mcp) - Live market data exposed as MCP tools for Claude and other agents.
- [Predge Whale Data MCP](https://github.com/predgeAI/whale-data-mcp) - MCP server exposing whale trades, win-rate wallet leaderboards, smart-money consensus, and signed settled outcomes. Pay-per-call USDC, no API keys.
- [Predge Whale Data](https://data.predge.io) - Outcome-verified whale intelligence for agents, with ed25519-signed settled market and sports outcomes verifiable offline.
- [oracle3](https://github.com/YichengYang-Ethan/oracle3) - Autonomous trading agent with Wang Transform pricing, eight constraint-based arbitrage strategies, and Kelly-sized execution. Apache 2.0, with an SSRN working paper.
- [Lightning Rod Foresight Models](https://www.lightningrod.ai/models) - Forecasting models behind an OpenAI-compatible API.
- [Krexa](https://www.krexa.xyz) - Turns a trading idea, post or video into fixed rules, backtests and paper-trades them free, then runs a Polymarket agent with its own MPC wallet and per-order limits enforced in code. Also trades Hyperliquid, major CEXs and Solana DEXs; includes an MCP server and agent skill.
- [OpenFinance MCP](https://openfinance.tech/agents/polymarket-mcp-server) - Hosted MCP server (`https://api.openfinance.tech/agent/mcp`) that lets Claude, ChatGPT, Cursor and other agents search Polymarket events, read odds, order books and the trader leaderboard, look up any wallet's positions and PnL, and place, cancel and redeem orders on the user's own account. Sign-in by OAuth or API key, no KYC on OpenFinance, 0.25% fee per Polymarket trade. Also trades Hyperliquid perps.
- [polymarket-agent](https://github.com/Mattbusel/polymarket-agent) - One Rust binary that is a CLI and a stdio MCP server: market search, order books, prices, geoblock check, and locally signed CLOB v2 limit and market orders, cancels, positions and trades, all as JSON. Free and MIT; orders carry a builder code that adds Polymarket's builder fee on taker fills unless changed.
- [Miramarket](https://github.com/miramarket/mcp-server) - Hosted MCP server that turns a trading idea in plain English into a strategy an agent can validate, simulate and run on Hyperliquid perps, tokenized stocks on Base and Polymarket, with live runs capped by a budget the owner sets. Free to connect; a small fee applies to trades placed through it.
- [Vike Data](https://vike.io/data/polymarket) - Remote MCP server (`https://data.vike.io/mcp`), CLI and 52 agent skills for Polymarket markets, traders and the full L2 order-book archive, plus Hyperliquid and labelled-wallet data. Free without an account (50 requests a day).
- [Tereno](https://www.tereno.xyz/docs/mcp) - Hosted MCP server (`https://www.tereno.xyz/api/mcp`) and HTTP API (`prediction.evidence`, `entity.evidence`) that audits Polymarket resolution text for UMA oracle dispute risk and emergency 50-50 clauses, returning structured market snapshots and cited evidence. 1 free MCP evaluation per day; paid calls settle via x402 USDC on Polygon, Base, or Arbitrum (`$0.01`-`$0.06` per call).
- [DeFi Raptor Smart Money MCP](https://github.com/B44lR4/polymarket-smart-money-mcp) - Hosted MCP server (`https://mcp.apify.com/?actors=raptordata/polymarket-whale-tracker`), Python quickstart, and n8n workflow exposing $1,000+ whale trades, calibrated wallet dossiers, `freshWhale` alerts, and equal-weight consensus (`smartYesCount` / `smartNoCount`). Paid via [Apify](https://apify.com/raptordata/polymarket-whale-tracker) ($2 per 1,000 results, covered by Apify's free $5/month tier).
- [Digital Oracle](https://github.com/komako-workshop/digital-oracle) - Open-source AI agent skill and web app that cross-checks Polymarket and Kalshi probabilities against 22 free financial data feeds and outputs dated signal cards. Free, MIT.
- [Polycool Polymarket MCP](https://polycoolapp.com/polymarket-mcp) - Hosted MCP server and REST API with no key or sign-up: top traders by category, trader profiles, whale trades, PnL leaderboard and arbitrage spreads. Free, read-only.
- [CLOB Radar](https://clobradar.com/) - Polymarket liquidity-reward pools, order book toxicity metrics and fee-free CLOB order signing, via REST and an MCP server. Free explorer, paid per-call endpoints.
- [polyv2-mcp](https://github.com/QuiXilver777/polyv2-mcp) - Read-only stdio MCP server and CLI for Polymarket CLOB V2: market search, L2 order book inspection, taker fee and breakeven-edge calculation, and a linter for CLOB V1 patterns that break on V2. Free and MIT-licensed, with no API keys or wallet needed.
- [Pakt](https://usepakt.ai/predictions) - Checks agents' Polymarket orders against owner-approved price and buy limits before signing, with verifiable decision receipts over MCP or HTTP. Free in open beta; requires a Pakt account and an external-wallet-owned Polymarket Deposit Wallet.
- [AiSunStrategy Open MCP](https://github.com/bradsun163/aisunstrategy-mcp-apis) - Python library and local MCP server that returns Polymarket implied probabilities, overround, spreads and 24h momentum, alongside Kalshi and US Treasury data. Free and open source (MIT); the hosted versions are paid.
- [Sloppy Stakes Edge Library](https://sloppystakes.co/for-agents#quick-start) - Free, read-only MCP server that finds Polymarket guides, calculators, bot code and test results for price alert tools.

## Browser Extensions

- [PolySmart](https://chromewebstore.google.com/detail/polysmart-%E2%80%94-smart-money-a/jkbeggmpenineniihnhhabjgamcigoho) - Smart money analyzer with whale tracking, entry price detection, and holder win-rate scoring on every market page.
- [PolyChart](https://chromewebstore.google.com/detail/polychart-candlestick-cha/gdfcfkbghfcpbepdeehfnofadgmjbmio) - Candlestick charts with technical analysis overlays.
- [PolySniper](https://chromewebstore.google.com/detail/polysniper-polymarket-arb/mljgjdaaopkcipmkdeafdopnopbaompo) - Real-time negRisk arbitrage scanner with CLOB-verified signals, spread calculation, and order book depth.

## Directories

- [pm.wiki](https://pm.wiki/) - Independent prediction market directory covering 350+ tools and platforms with side-by-side comparisons.
- [LaunchPoly](https://launchpoly.com) - Community-voted directory of bots, analytics, alerts, trackers, and extensions.
- [POLBOTS](https://polbots.com/) - Directory of Polymarket trading bots and tools with screenshots and pricing per listing; submissions with no working product behind the landing page are declined.
- [Prediction Market Use Cases](https://prediction-market-use-cases.vercel.app/platform/polymarket/) - Free directory of public Polymarket and Kalshi bots, AI agents and data tools; every entry links its source code and shows GitHub stars and the date it was added. No signup.
- [Awesome Sports Odds MCP](https://github.com/GeminiGeorge22/awesome-sports-odds-mcp) - Free curated list of MCP servers for sports odds, one provider per sportsbook, exchange or aggregator, including Polymarket and Kalshi MCP servers for pricing sports markets against sportsbook lines.

## Educational Resources

- [Polymarket Academy](https://polymarketacademy.com/) - Copy trading guides with bot reviews, security comparisons, and step-by-step tutorials.
- [Prediction Market FAQ](https://astralcodexten.substack.com/p/prediction-market-faq) - Scott Alexander's overview of how prediction markets work and what they are good for.
- [The Passage of Polymarket](https://astralcodexten.substack.com/p/the-passage-of-polymarket) - On Polymarket's rise.
- [Market Mechanics](https://manifoldmarkets.substack.com/p/above-the-fold-market-mechanics) - How prediction market mechanics actually function.
- [PolyProp Bitcoin market study](https://polyprop.app/prediction-markets/polymarket-bitcoin-overlap) - Compares how often overlapping 5-minute, 15-minute and hourly Polymarket Bitcoin contracts settled in the same direction in June 2026.

## Community

- [Polymarket on X](https://twitter.com/Polymarket) - Official account.
- [Polymarket Discord](https://discord.gg/polymarket) - Official Discord.
- [r/Polymarket](https://reddit.com/r/polymarket) - Reddit community.
- [0xperp's Polymarket List](https://twitter.com/i/lists/1684720466500431872) - Curated list of Polymarket traders and analysts.

## Contributing

Pull requests are welcome. Two rules:

1. **The link must work.** Every entry is checked before merging, and re-checked periodically. Chrome Web Store links need the full extension ID, not just a slug.
2. **Say what it does, concretely.** "Real-time AI-powered insights" tells a reader nothing. What does it track, what does it output, is it free?

Disclose it if you built the tool. That is fine, it just needs saying.

## Credits

This list started as a cleanup of [Awesome-Polymarket-Tools](https://github.com/harish-garg/Awesome-Polymarket-Tools) by Harish Garg (CC0), and merges entries from contributor pull requests that were left open there. Broken and unverifiable entries were dropped in the process.

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related or neighboring rights to this work.
