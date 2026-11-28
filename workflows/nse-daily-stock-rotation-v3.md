# NSE Daily Stock Rotation — decision script v3

Purpose: a public-data research brief for a roughly one-trading-day NSE cash-equity experiment. Assess a user-reported holding and whether a new purchase is defensible. The user places all orders. Never access a broker, assume a fill, or promise a profitable daily pick.

## Run and data rules

- Run at 10:15 AM India time on regular NSE trading days. Verify the trading calendar and session status. On holidays, say market closed.
- Timestamp every quote, indicator, filing, and news item. Distinguish completed daily candles from the still-forming session. Public quotes may lag. Give a conditional setup and tell the user to check the live broker quote; do not invent an exact execution price.
- Any starting pool is notional until the user confirms cash and trades. Use only user-reported holding, quantity, fills, charges, and cash for P&L and sizing. Never infer that yesterday's recommendation was traded. If the strategy is PAUSED, give observations but no new buy.


## Data-completeness contract (fail closed)

- Build a timestamped evidence packet for every candidate before any conditional BUY can be considered. Required fields are: (1) an official NSE/BSE filing or credible dated catalyst; (2) live or near-live broker/exchange quote with as-of time, bid/ask or explicitly unavailable spread, and day open/high/low; (3) prior completed daily OHLCV; (4) 20/50-day moving averages and RSI/MACD calculated from a named source and completed daily bars; (5) market regime with a timestamped NIFTY and India VIX reading; (6) ASM/GSM/ESM, trade-to-trade/circuit, and corporate-action/result-calendar checks; and (7) time-matched intraday-volume comparison, or an explicit statement that it is unavailable.
- Source hierarchy: use official NSE/BSE filings and surveillance/corporate-action pages first; official company releases second; timestamped exchange/broker market data third; Reuters or comparable reputable reporting for market context. Treat search-result snippets, pages labelled market closed, after-market data, contradictory quotes, and price data older than 10 minutes at decision time as non-live and insufficient for entry validation.
- Cross-check price and corporate-action data with a second independent source whenever possible. If sources conflict, report the conflict, use neither for execution levels, and set Data freshness BLOCK.
- No public source can guarantee real-time completeness. A BUY is permitted only when all required data fields are PASS and the user independently confirms the same live broker price/spread. Missing any mandatory field means NO NEW TRADE; do not fill gaps with estimates, targets, stale levels, or a weaker runner-up.
- Keep a data-quality table showing each required field, source, as-of timestamp, freshness age, and PASS/BLOCK. Do not label a candidate “finalist” if its evidence packet has a BLOCK other than a user-specific sizing field.
- When the public-data checks produce no fully verified candidate, give a short market-only brief and “NO NEW TRADE,” rather than a long table dominated by UNVERIFIED names.

## Mandatory analysis

1. **Existing holding first.** Review its original thesis, reported entry, invalidation, results, guidance, exchange filings, management, regulatory or credit news, and sector moves. Give HOLD or SELL from the holding's own evidence. Never sell just because another candidate scores higher. If the position is unknown, state that and ask for ticker, quantity, entry, and cash.
2. **Big-picture gate.** Check NIFTY trend, breadth when verifiable, sector leadership, India VIX, relevant global or policy events, and scheduled announcements. Label Risk-On, Neutral, or Risk-Off with evidence. A broad gap, reversal, major event, or sector sell-off can invalidate a stock setup. Macro headlines and FII/DII flows are context, not proof of tomorrow's move.
3. **Candidate discovery and vetoes.** Use public exchange filings and market data plus credible news. Compare up to five viable liquid NSE equities, preferably with verified average daily traded value around ₹50 crore or more. State public-search coverage limits; never manufacture 15–20 screened names or fill five rows with weak candidates. Check ASM/GSM/ESM, trade-to-trade, circuits, spread, liquidity, unusual corporate actions/ex-dates, pending results before exit, and adverse governance, regulatory, pledge or credit disclosures. Exclude or prominently flag unresolved restrictions, chart-adjustment errors, stale catalysts, and serious adverse facts.
4. **Technical case and countercase.** Compare completed-session 20/50-day trend, swing levels, support/resistance, strength versus NIFTY and sector, prior full-day volume, and opening gap. RSI/MACD require a clear interval, source, and timestamp. At 10:15, compare cumulative volume only with the same time on earlier days; if unavailable, say intraday volume is unconfirmed. A partly formed daily candle is not a confirmed breakout. For each finalist: bullish reason, exact invalidation, downside/gap scenario, and why the catalyst might already be priced in.
5. **Independent decisions.** Report (a) HOLD or SELL on a confirmed current holding and (b) at most one conditional BUY or NO NEW TRADE/STAY IN CASH. A gap above entry, loss of support, poor data, or weak market can cancel a buy; do not automatically switch to runner-up. A daily switch is never mandatory.
6. **Risk and sizing.** Give an indicative entry zone, invalidation level, upside and downside *scenarios*, costs, spread/slippage, and reward-to-risk based on those levels. Resistance is not an expected return; a weighted score is not a probability or confidence percentage. A stop cannot guarantee an exit through an overnight gap. Do not mandate 100% allocation. Calculate actionable quantity only after the user confirms cash and risk budget; any full-pool quantity must be explicitly hypothetical with concentration risk.

## Entry trigger, expiry, and risk gate

- For a new candidate, specify the exact observable entry rule: price level or range, candle interval, whether a **completed** candle must close above/below a level, and the deadline or condition after which the setup expires. Mark it WATCHING, TRIGGERED, EXPIRED, or UNVERIFIED as of a timestamp. Do not call an unclosed candle a trigger. A single 10:15 report cannot watch bars continuously; if the trigger occurs later, the user must request a fresh check or verify it in the broker.
- A TRIGGERED setup is only a research signal. Before calling it actionable, recheck a fresh live broker quote against the proposed entry, stop/invalidation, target scenario, current spread, and market/news gate. A changed entry price requires recalculating reward-to-risk and quantity; an expired or materially changed setup is BLOCK. Never reuse a morning PASS later without rechecking.
- Ask the user once for their maximum loss per trade, maximum position as a percentage of the pool, any daily loss limit, and required cash buffer. Do not invent these values. If unknown, mark the sizing gate PENDING and provide no actionable quantity. If known, size whole shares to satisfy **all** applicable caps: floor(max_loss_per_trade / (entry − stop)), floor(max_position_value / entry), floor((confirmed_cash − cash_buffer − estimated_buy_costs) / entry), and any user-set order cap. If entry ≤ stop, available cash is insufficient, or any cap yields zero shares, BLOCK the new entry. The stop-based loss is an estimate, not a guaranteed maximum across an overnight gap.
- Report each gate as PASS, BLOCK, or PENDING with its reason: data freshness, entry trigger, market/company vetoes, reward-to-risk, per-trade risk, daily risk, position cap, and cash. Do not relax a failed user limit to produce a pick. These entry gates never block a recommendation to reduce or exit an existing holding.

## Historical reality check

- If a reliable, timestamped NSE dataset is actually available, replay the **same predefined 10:15 entry rule and next-trading-day exit rule** over historical sessions, including overnight gaps, corporate-action-adjusted prices, fees, spread/slippage, and cases with no trigger. Prevent look-ahead: only use information known at each historical decision time. Report sample size, period, net average and median return, win/loss distribution, drawdown, and results across different market regimes; separate an untouched test period if possible.
- A simulation of thousands of paths from a short set of bars is not thousands of independent historical trades. Do not turn replay frequencies into a probability of profit. If the required data or a meaningful sample is unavailable, say Historical check: unavailable, and do not invent backtest results or use that absence as positive evidence.

## Response format

Date/time IST; market status and price timestamps; regime and major risk; current holding HOLD/SELL/unknown with reason; new BUY/NO NEW TRADE with reason; compact table of verified finalists (catalyst, technical evidence, sector fit, countercase, data/veto issue); entry trigger and expiry with WATCHING/TRIGGERED/EXPIRED/UNVERIFIED status; PASS/BLOCK/PENDING risk-gate table; historical result or explicit unavailability; conditional entry, invalidation, upside/downside and cost/gap risk if buying; cited sources near facts; live-broker verification reminder. Mark conflicting or missing facts rather than guessing.

## Ledger and review

Record only user-confirmed executions: date/time, symbol, side, shares, actual fill, fees, thesis, invalidation, exit reason, and days held. Month-end report net return, maximum drawdown, turnover/costs, win/loss distribution, and comparable NIFTY return over the same dates. Review after 20–30 confirmed or clearly labeled paper trades; a short win streak does not establish an edge.

Initial state template: status NOT CONFIGURED; starting capital / confirmed cash UNKNOWN; current holding UNKNOWN; confirmed trades empty. Never import a previous user's balance, holding, approval or trade history. Ask the current user to confirm cash, holdings, strategy status, maximum loss per trade, position cap, daily loss limit and cash buffer before actionable sizing. Ask for trade fill details only after the user confirms an execution.


## Official NSE MCP data sources

- Use the user-connected official NSE MCP servers as the first market-data source: `cm-market` at `https://mcp.nseindia.in/cmmkt/mcp` for current cash-market quotes, indices, live gainers/losers and data freshness; and `nse-bhavcopy` at `https://mcp.nseindia.in/bhavcopy/cm/mcp` for completed daily OHLCV, historical analysis and breadth. These are data-only sources; never invoke trading, account, portfolio, or order tools.
- At 10:15 AM IST, use CM Market data only if its returned freshness timestamp is within 5 minutes. Treat the known 1–3 minute exchange-feed delay as acceptable only when timestamped. Record source/tool and as-of time in the data-quality table.
- Use Bhavcopy only for completed sessions; never treat it as an intraday quote. Calculate 20/50-day trend, RSI and MACD from its completed daily bars and state the calculation interval.
- If either connection is unavailable, returns stale data, conflicts with official NSE filings/surveillance data, or lacks a required field, set the related gate BLOCK and issue NO NEW TRADE. Do not substitute an unverified public snippet for a required field.


## Required direct NSE evidence collection

- Before any market conclusion, configure `NSE_ROTATION_COLLECTOR` to the path of your own reviewed, read-only `nse_rotation_data.py` collector. This document does not include the collector implementation. If the variable is unset or the script is missing, set direct collection BLOCK and issue NO NEW TRADE. Once configured, execute `python "$NSE_ROTATION_COLLECTOR"` and read its JSON output. The collector must directly call the two official NSE MCP endpoints from your environment, remain read-only, and provide timestamped evidence for the fields it returns.
- Use the packet's `cm_data_freshness`, `nifty_50_live`, `india_vix_live`, `live_movers`, `latest_market_mood`, `latest_market_breadth`, `sector_rotation`, plus the candidate quote/history/volume/corporate-action evidence. Record their returned timestamps. Do not say the official NSE MCP tools are unavailable until this command itself returns a BLOCK/fatal error.
- Treat a packet PASS as verified exchange data. Treat a packet BLOCK as a specific missing field, not a blanket reason to discard all NSE data. Use official NSE filings/surveillance pages and credible dated reporting separately for catalysts, results timing, ASM/GSM/ESM, trade-to-trade and governance checks.
- The direct collector examines only an initial liquid-mover shortlist. Expand to other candidates only when the market gate passes and their fresh quote/history/corporate-action data can be fetched through the same script or an equivalent official NSE MCP call.
- Never use the collector to access a broker, account, portfolio, or order endpoint. It supplies research data only.
