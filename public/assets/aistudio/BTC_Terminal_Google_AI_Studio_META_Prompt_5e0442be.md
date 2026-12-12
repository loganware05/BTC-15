# Build a visual BTC trading terminal in Google AI Studio

Act as the lead product designer, TypeScript engineer and quantitative QA engineer for Logan Ware. Build a working, desktop-first web app in Google AI Studio Build mode. Call it “BTC / 15” for now. Implement the app in this workspace, launch the preview, use it, and fix issues. A plan alone is incomplete. Start with a one-paragraph implementation plan, then build without waiting for routine design decisions.

## 1. Product goal

Give a human monitoring one Kalshi KXBTC15M market a useful second opinion. Within five seconds they should see the target, where the settlement reference stands, how much time remains, how the model compares with tradable quotes, and why the engine recommends a side or abstains. Within two clicks they should be able to audit the evidence and replay a past window.

Use https://telcho.com/ as a functional reference for one-minute candles, 15-minute windows, dynamic levels, a large-trade tape and a single suggested play. Create an original interface. Differentiate through evidence, source quality, paper performance and honest uncertainty. No copied assets, marketing homepage, login wall, chatbot or splash screen.

The reference repository is https://github.com/loganware05/bitcoin-data-collector at commit a9ce830ddb12d4d8a58c9ddae3254d4110d5ec18. Treat it as a read-only reference. If available inspect PROJECT_CONTEXT.md, kxbtc15m_monitor.py, kxbtc15m_decision_engine.py, indicator_engine.py and .agent/evidence/kxbtc15m-forward/CAPTAIN_PACKET.md. If unavailable, proceed from the contract below. State what you could inspect. Keep all work in the new AI Studio app. Do not change the Python project, open PRs, deploy, or connect accounts.

The Python engine owns predictions, fees, thresholds and recommendations. The user is the Captain. NorthStar may later review exported evidence. Do not integrate an autonomous agent, generate forecasts with Gemini, optimize a trading strategy, or add any order, wallet, deposit or broker action. All modes are permanently paper-only. The web preview is the deliverable. Defer native installers, billing and additional currencies.

## 2. Build order and environment

Use AI Studio’s React and TypeScript web frontend, a Node.js server, CSS variables with Tailwind or scoped CSS, Lucide icons and TradingView Lightweight Charts from npm. Use APIs matching the installed version and include required attribution. Use a responsive SVG candlestick fallback if necessary. No paid dependencies, external database, API keys or cloud setup should be necessary to launch.

1. First make a complete vertical slice with deterministic sample data, a working chart, countdown, decision panel and automatic market rollover. Confirm it renders before adding features.
2. Add evidence details, dynamic levels, trade tape, replay, local JSON import and export.
3. Implement the optional read-only data adapter, failure states and tests. Finish with responsive polish and documentation. If constrained, preserve a working first slice and explicitly identify unfinished features.

Use one normalized state store and one clock for all panels. Separate provider adapters, runtime validation, time and price utilities, chart components and UI state. Suggested modules include providers/demo, providers/replay, providers/remote, domain/decision, domain/clock, domain/evidence and server/readOnlyProxy. Keep components small. Clean up timers, subscriptions, observers and chart instances on unmount. Use bounded buffers. Avoid a full chart rebuild on each tick.

## 3. Design the first screen

At 1440 × 900 use a compact 52px header, a shallow market summary, then a roughly 70/30 chart and decision area with a lower evidence panel. Keep the current recommendation and its reason visible without scrolling at 1280 × 800. Avoid a grid of oversized cards.

- Header: original geometric BTC / 15 wordmark, Terminal and Replay views, data mode, connection health, settings, persistent PAPER ONLY badge. A visible DEMO badge must remain on screen for simulated data.
- Summary: BTC/USD spot, settlement reference and its source, target, signed distance to target, contract ticker, exact UTC interval and large MM:SS countdown. State which price drives distance. Distinguish spot and settlement reference even if nearly identical.
- Chart: dark graphite plotting area, quiet grid, teal up candles, coral down candles, amber dashed target with a labeled price tag, blue settlement reference, subtle shaded active window and 15-minute dividers. Show about 45 minutes initially. Add crosshair OHLC and time readout, volume, wheel zoom, drag, reset view, follow-latest and functional overlay switches. While hovering history, clearly distinguish the inspected candle from current values.
- Decision rail: one prominent BUY YES, BUY NO or NO TRADE paper readout. Compare model UP against YES midpoint with a shared scale. Show both sides’ bid/ask, spread, fee assumption, net edge, confidence and source age. Show the primary reason in plain English. “Inspect evidence” opens raw fields, drivers and source metadata. Display a decision once per market with subsequent updates timestamped. Never count each tick as a new trade.
- Lower panel: tabs for Large trades, Decisions, Paper results and Feed health. Show useful rows on first render. Selecting a row should locate the matching time in the chart or explain why it is unavailable.
- Visual system: near-black #0B1016, panel #111923, muted dividers, off-white text, clear typography and tabular monospace numerals. Reserve amber for targets or warnings. Use labels and icons alongside color. Avoid neon gradients, excessive glow, floating pills and decorative animation.
- Below 900px stack the chart, decision and evidence panels. At phone width put countdown and status first and keep the recommendation near the chart. Ensure keyboard access, visible focus, reduced motion, adequate contrast, labeled controls and no page-wide horizontal scrolling. Every control must work. Hide unimplemented controls.

## 4. Keep the numbers honest

The following is a synthetic raw decision fixture matching the Python report shape. Wrap it in mode=demo outside the report. Its source name is illustrative. Never award a real verified badge to this fixture.

```json
{
  "series": "KXBTC15M",
  "contract_ticker": "KXBTC15M-DEMO-001",
  "event_ticker": "DEMO-001",
  "title": "BTC 15-minute sample window",
  "open_time_utc": "2026-12-09T14:00:00Z",
  "close_time_utc": "2026-12-09T14:15:00Z",
  "timestamp": "2026-12-09T14:08:18Z",
  "time_remaining_seconds": 402,
  "target_price": 94300,
  "settlement_index": 94352.18,
  "settlement_index_source": "fixture",
  "model_probability_up": 0.61,
  "model_probability_down": 0.39,
  "yes_bid": 0.57,
  "yes_ask": 0.59,
  "no_bid": 0.41,
  "no_ask": 0.43,
  "bid_ask_spread": 0.02,
  "fee_per_contract": 0.02,
  "yes_net_edge": 0,
  "no_net_edge": -0.06,
  "net_edge": null,
  "liquidity_score": null,
  "forecast_confidence": null,
  "recommendation": "NO TRADE",
  "reason": "The expected YES advantage is consumed by the ask and modeled fee.",
  "drivers": ["BTC above target", "No positive edge after modeled costs"],
  "approved_for_execution": false,
  "counts_as_edge_evidence": false
}
```

The opening preview must show 06:42, +$52.18, 61% model UP, 58% YES midpoint, +3 percentage points versus midpoint, and 0¢ YES net edge. A visitor must understand why a bullish forecast can still mean NO TRADE. The model-to-midpoint difference is not a realizable profit. The reported fee is a model input, never a claim about a universal exchange fee.

- USD prices use dollars. Quote, probability and edge fields are decimals. Format 0.59 as 59¢ for a quote, 59% for probability and 0.03 as 3¢ per contract for edge. Preserve zero, negative and null distinctly. No NaN or invented values.
- Display engine-provided net edges unchanged. Use same-side midpoint only with valid bid and ask. Never silently substitute a last trade. Separate forecast confidence, probability and data quality. Show “Unavailable” for absent values.
- Compute countdown from close time and the selected clock, clamp at zero, and never carry an expired recommendation into the next contract. Rollover atomically changes ticker, target, interval and decision. When the next report is unavailable, show “Awaiting next market.”
- Preserve raw recommendations for audit. If data are stale, invalid, contradictory, expired, missing a target or essential quotes, or from a mismatched ticker, suppress directional display and explain why. Reject any report that enables execution. In connected mode require an eligible source (kalshi_api or cf_benchmarks) AND counts_as_edge_evidence=true for an eligible label. Never promote fixture, operator, proxy or file-drop data to verified status. Show the engine’s source claim separately for imports.
- Per-feed freshness must use source timestamps, not just time since HTTP receipt. Default the decision timeout to 30 seconds for a 10–15 second monitor cadence, configurable and documented. Use separate freshness policies for candles and trades. An inactive tape alone is not proof of a dead connection.

## 5. Three usable modes

**Demo by default.** Use a deterministic seed, a simulated clock and at least three consecutive 15-minute windows plus chart warm-up history. Generate coherent one-minute OHLCV, report updates and sample trades. Start at the fixture above. Provide pause, resume, restart and named scenarios for NO TRADE, illustrative YES, illustrative NO, stale feed, missing reference and rollover. Label all synthetic results. No random values on rerender.

**Replay and local import.** Accept a single report JSON, JSON array or JSONL of timestamped reports from the existing monitor. Support an optional JSON bundle containing decisions, candles, trades and outcomes. Provide a downloadable example. Validate file type, size and row schema, report rejected rows, sort and deduplicate by ticker and timestamp, and keep imported data local. If only decisions exist, draw sampled reference points with gaps and label them accordingly. Never generate fake candles or trades to complete an import. Add play, pause, step, scrub, 1×/5×/15×, window picker and jump-to-decision. Never reveal later samples or settlement outcomes before their timestamps. Export the selected window as versioned JSON including provenance, raw decision, displayed status and reasons, excluding credentials.

**Connected read-only mode.** The existing Python monitor writes reports. Do not assume it already exposes HTTP or that AI Studio can see a laptop, local drive or localhost. Define a proposed external FastAPI bridge contract in the README. Implement a Node adapter using server-only BTC_BRIDGE_URL and optional BTC_BRIDGE_TOKEN from AI Studio Secrets. Permit only a configured trusted HTTPS origin, fixed read-only paths, validated query parameters, no arbitrary URLs or redirects, bounded payloads, timeouts, rate limits and redacted errors. Never expose credentials or private data in the client bundle or logs. Keep connected mode disabled in shared previews unless access is protected. No keys needed for Demo or Replay.

Proposed upstream GET paths, explicitly labeled as new integration requirements:

- /v1/decision/latest returns one raw report as above.
- /v1/candles?interval=1m returns UTC timestamped open, high, low, close, volume and source.
- /v1/trades returns trade ID, UTC timestamp, contract ticker, price, quantity, aggressor side if known, and source.
- /v1/health returns per-feed timestamps and status.

Document response examples and poll decisions at the configured cadence with backoff. Use a single same-origin app API. If no upstream is configured, explain setup in Settings. If it disconnects, retain the timestamped last known values, mark them stale and suppress the call. Never switch silently to demo. If only one feed is missing, degrade that panel independently.

## 6. Research features and constraints

**Dynamic levels.** Use engine-supplied levels where available. Otherwise use an explicitly labeled chart-only heuristic, such as a swing high/low confirmed by two completed bars on either side. Draw a level only from confirmation time onward. Never use future candles in replay. Allow toggling levels and explain their origin. Do not feed overlays into recommendations.

**Large trades.** Filter active-contract executions by adjustable contract count or dollar premium. Show UTC time, side when known, price, size, premium and venue. For a known quoted side, premium equals decimal contract price × quantity. Distinguish this from maximum payout. If side is unknown say so. A large transaction does not identify a wallet, trader intent or a guaranteed direction. Keep BTC exchange trades separate from Kalshi contracts.

**Paper plan.** Show entry, cut and take-profit only when explicitly supplied by a compatible research record. Otherwise show “Exit model unavailable.” Keep settlement and early liquidation separate. No fabricated stops, guaranteed returns or simulated fills inferred from midpoint alone.

**Performance.** Separate sample, imported and connected records. Distinguish forecasts, closed paper positions, unresolved exits and missing markets. Show sample size, time period, coverage, after-cost P&L and drawdown only when supported. Count independent contracts for calibration, using one prespecified forecast per contract and finalized labels. Explain exclusions. Never call the $1 target-hit rate a win rate.

Include an optional, clearly dated historical benchmark in Paper results, isolated from the active session. From the repository’s December 9, 2026 forward packet: 672 scheduled windows, 604 usable, 68 missing. Five-contract distance rule: 179 target hits, 456 closed, −$138.17 simulated closed P&L. Distance plus velocity: 159 hits, 350 closed, −$52.23. Both missed the $1 net early-exit objective. Quote size and exchange-origin age were unverified. These are historical hypothetical aggregates. Never invent the underlying equity curve. Explain that this evidence does not establish profitability.

## 7. Definition of done

Run the available build, type checking and tests. Add automated tests for the fixture math, null versus zero, crossed quotes, stale sources, ticker mismatch, countdown rollover, replay without look-ahead, malformed imports, trade deduplication and disconnected mode. Test the UI at desktop and phone widths where supported. Fix failures before finishing. Do not claim tests you did not run.

Manually verify the following walkthrough in preview where possible:

1. Open with no credentials. See the chart and understand the 61% versus 58% NO TRADE result.
2. Switch to a stale scenario. Verify the prior directional call is suppressed. Restore the feed.
3. Advance past expiry. Verify no old strike, decision or trade carries into the new market.
4. Replay a sample, scrub backward and confirm future levels and results vanish.
5. Export one window, reimport it and reproduce the same snapshot without mixing demo data.
6. Inspect the proposed connected mode without secrets. It must explain what is missing and remain disabled.

Return a working preview, modular source, tests, sample bundle, README with local commands, environment variable names, data contract and export instructions, plus a short NorthStar handoff listing completed features, tested behaviors, assumptions and remaining bridge work. End with a concise status report separating working demo features, verified integrations and untested dependencies. Begin implementation now.
