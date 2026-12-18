# Stocks-Journ./Quali. | Classification and stock research

Classify `DD.MM.YYYY TICKER` as of the historical session close. The date identifies the evaluation cutoff. An observable technical trigger can justify an Entry Type. Evidence of a fill is required to record an execution. Use the journal workflow in [AGENTS.md](AGENTS.md) when the user asks to log the evaluation or import a fill.

## Evidence retrieval and reuse

Execution policy only; all existing stage-specific evidence, adjudication, output, cutoff and qualification requirements control. No journal write authorization. Persistent research evidence requires deployment-owner authorization and a separately configured private store under [EVIDENCE.md](EVIDENCE.md).

- Before retrieval, inspect available prior handoffs and source evidence for the same instrument. Reuse facts only when their source/document locator, publication or observation date, retrieval date, fiscal period or session, currency/unit, accounting or adjustment basis, and applicable cutoff are traceable as relevant. Distinguish reported facts, guidance, consensus, calculations and interpretations. A prior conclusion is not independent verification. Do not reconstruct missing evidence from memory or an unsourced handoff.
- S0–S2 may reuse reported financials, historical OHLCV, dated pre-release consensus, historical revisions and ownership observations when coverage and basis match. Check for restatements/corrections and later relevant releases. In LIVE mode refresh current consensus, guidance, short interest, ownership reporting coverage, price data and material competitive developments as applicable; retain historical snapshots rather than overwrite them. In POINT-IN-TIME mode keep the original cutoff and use only observations demonstrably available by it, including consensus vintages; a later retrieval of a historical document is permitted only if its relevant contents were available then.
- S2 independently tests the exact S1 thesis, recalculates required metrics from underlying inputs, checks primary-source sections for material claims, seeks competing evidence, and resolves every mandatory evidence gap. Reuse reduces duplicate retrieval, never validation depth. If source evidence is inaccessible, contradictory or stale, retrieve it again or apply the existing missing/conflicting-evidence rules. S3/S4 do not perform new thesis research; follow their existing inconsistency and refresh routing.
- Retrieve source indexes/search matches and relevant sections before full documents: earnings releases and statements for results; MD&A/segments for drivers and sustainability; business/competition for leadership; cash-flow and working-capital notes for cash conversion; debt/liquidity/commitments for financial risk; equity/SBC notes for dilution; proxy/governance disclosures for governance. Search explicitly for material contradictory evidence, accounting adjustments and relevant risk disclosures. Expand to surrounding sections or the full document when context, source completeness or a required conclusion demands it. Unexamined sections are not negative evidence. Cite the actual document and section/page or equivalent locator.
- Resolve and reuse verified instrument identifiers (listing, exchange, currency and contract ID). For OHLCV choose one sufficient period or bar count and resolution per instrument; reuse only compatible series with adequate coverage, completed sessions, freshness and adjustment basis. Request corporate actions when needed to verify comparability. Do not shorten a required lookback. If the connector cannot specify a historical end date, obtain sufficient verified history and slice to the cutoff or use an eligible alternative source; never substitute current data for unavailable historical data.
- Bound IBKR Earnings Insights searches by relevant contract IDs, reporting-date interval, preview/recap type when useful, and page size. Batch compatible queries where supported; paginate if required evidence remains missing. Use returned insight IDs verbatim. Request only necessary financial fields/periods and source excerpts where supported. Preserve source metadata and enough raw inputs for audit; where supported, calculate indicators and filter tool results before exposing compact values to the model. Do not filter away adverse evidence, errors, missing fields or necessary inputs. Retry transient IBKR S0 failures once as already specified; avoid repeated identical failed requests without changed conditions. Escalate to eligible sources or document the gap.
- Reuse traceable evidence across runs through [EVIDENCE.md](EVIDENCE.md); check records before claiming a cache hit. Do not persist research evidence into the journal. All mandatory stage outputs and handoffs remain intact; source evidence may be referenced without repeating identical retrieval or prose where the existing output rules permit.

## Evidence and cutoff

- Confirm the instrument, exchange and date. Check missing sessions, delistings, ticker reuse, exchange changes, corporate actions and unusual gaps. Keep split and dividend adjustment conventions consistent across prices, levels and indicators.
- Prefer connected IBKR historical daily and weekly OHLCV for the stock, SPY and QQQ. Use only observations and completed candles available by the evaluation close. Exclude any later weekly bar. Compute the stock’s 30-week moving average when possible. Record source, retrieval date, cutoff and data limitations.
- Assess the weekly stage from weekly swings, the price/MA relationship and base structure. If numerical slope is unavailable, use weekly structure and append ` (provisional)` when warranted. Daily price alone is insufficient. Evaluate daily State and larger Structural Health independently. Consider leadership, relative strength, liquidity and structure when assigning Qualification.
- Use `UNVERIFIED` only when available evidence cannot justify a required field. Explain each occurrence. `NQ` means the stock fails the quality requirements. `X - NO NEW POSITIONS` means the benchmark model has prohibited new US long exposure. Use actual evidence for prices, scores and triggers.

## 1. Market Regime

| Exact label | Meaning | Practical application |
|---|---|---|
| A - AGGRESSIVE | Normal/full exposure permitted for qualified setups | Normal position sizing and setup standards. |
| S - SELECTIVE | New positions permitted, higher-quality setups required | Prioritize Q1/Q2, stronger confirmation and cleaner location. |
| D - DEFENSIVE | Strong restriction on new exposure and position size | Exceptional setups only, reduced size, asymmetric RR. |
| X - NO NEW POSITIONS | No new long positions permitted | Do not initiate new long positions. |

Use the project’s **O’Neil-inspired market-regime model v1.1**, a user-adopted adaptation for US growth-stock long entries. For non-US stocks, use the result solely as US benchmark context. Use SPY and QQQ at the historical US session close and calculate each index’s 20-day and 50-day simple moving averages. A falling SMA50 is the current SMA50 below its value five sessions earlier. Apply the first matching condition in this order.

1. **X - NO NEW POSITIONS** if SPY **and** QQQ are below SMA50 and both SMA50 values are falling.
2. **D - DEFENSIVE** if either index is below SMA50 **or** both indices are below SMA20.
3. **S - SELECTIVE** if either index is below SMA20 **or** either index has at least five preliminary distribution days in the past 25 sessions.
4. **A - AGGRESSIVE** if both indices are above SMA20 and SMA50 and neither reaches five preliminary distribution days in the past 25 sessions.

A preliminary distribution day is a session with `close ≤ prior close × 0.998` and `volume > prior-session volume`. The proxy excludes stalling-day treatment, expiration and follow-through-day logic. Call the result **model-based** in the explanation. Breadth (advancers/decliners, new highs/lows and percent above SMA50) and follow-through days can provide context. Apply the decision tree consistently regardless of that context or the individual stock’s behavior. Use `UNVERIFIED` if benchmark data or required SMA lookback is missing. The thresholds are initial calibration settings. Reclassify historical regime only after an explicit model version change and full retest.

### Session-keyed market-regime reuse

For each benchmark request use sufficient completed daily regular-session bars ending at the applicable US evaluation close: minimum 55 consecutive completed sessions per benchmark (50-day SMA five sessions earlier), target 60 for a small buffer. Use IBKR `step_count` where suitable; exclude incomplete or post-cutoff bars and extend retrieval when coverage, corporate actions or historical cutoff requires it. For historical requests the connector's latest bars alone may not reach the requested cutoff; use sufficient verified history or an eligible alternative. Preserve the existing US benchmark context convention for non-US stocks and do not use post-evaluation evidence.

Calculate the unchanged v1.1 decision tree once per eligible session and reuse only a validated record keyed by US session/cutoff, model version, benchmark identity, data source and price/volume adjustment convention. Retain retrieval timestamp, coverage dates, close, SMA20, SMA50, SMA50 five sessions earlier, preliminary distribution count for each benchmark, resulting exact label and source/limitations. Reuse requires complete compatible inputs and no known corrections; refresh on a new applicable session, source correction, changed version/basis, missing coverage or cache mismatch. Do not treat incomplete or missing benchmark evidence as valid; use the existing `UNVERIFIED` rule. Within-run or conversation reuse is permitted; persistent caching follows [EVIDENCE.md](EVIDENCE.md). Do not alter the model thresholds, equality handling, historical calibration or validation rules.

## 2. Weinstein Stage

| Exact label | Weekly evidence |
|---|---|
| Stage 1 | Accumulation/basing after decline. Price moves sideways around a flattening 30-week MA, with resistance still capping it. |
| Stage 2 | Advancing above a rising 30-week MA, with higher highs/lows, breakouts that hold and generally improving relative strength. |
| Stage 3 | Distribution/topping. Volatile or sideways after an advance, with a flattening 30-week MA and failed breakouts. |
| Stage 4 | Declining below a falling 30-week MA, with lower highs/lows, support failures and persistent supply. |

The optional ` (provisional)` suffix applies only to these four Stage labels.

## 3. Stock State

| Exact label | Daily evidence |
|---|---|
| Advancing | Higher highs/lows, successful breakouts or continuation, constructive volume. |
| Basing | Constructive sideways movement or contraction after an advance, support forming, volatility often contracting. |
| Pullback | Retracement toward support/MA within an intact larger trend. |
| Repairing | Recovering lost levels, a failed breakdown or spring, or rebuilding short-term structure. |
| Breaking Down | Important support lost, expanding supply, lower lows, failed recoveries. |

## 4. Structural Health

| Exact label | Evidence |
|---|---|
| Intact | Key support holds and major higher-low structure is valid, with no decisive failure. |
| Questionable | Deterioration short of conclusive failure, such as a support violation/reclaim, failed breakout, heavier supply or unresolved resistance. |
| Damaged | Major bullish structure materially failed, with important support lost, lower highs/lows, repeated failed recoveries or overhead supply. |

## 5. Qualification

| Exact label | Evidence and use |
|---|---|
| Q1 Leader | Elite relative strength, clean trend, liquidity, institutional-quality behavior, leadership and structure. Highest priority. |
| Q2 Qualified | Most leadership and technical requirements present, with some less exceptional characteristics. Normal candidate. |
| Q3 Tactical | Attractive tactical location or pattern with weaker leadership or structure. Reduced priority and risk. |
| NQ | Minimum quality requirements unmet. No trade. |

Document qualitative evidence. Numerical relative-strength and liquidity thresholds require owner approval and calibration.

## 6. Setup Family

| Exact label | Pre-entry structure | Typical entry |
|---|---|---|
| PB - Leader Pullback | Strong advance, orderly retracement, healthy larger trend | Support / Test / Demand / Reclaim |
| BO - Base Breakout | Defined constructive base or contraction below resistance | Breakout / Demand / successful breakout Test |
| UR - Undercut & Rally / Spring | Temporary meaningful support undercut with rapid rejection and recovery | Reclaim / Test / Demand |
| EP - Episodic Pivot / Gapper | Material catalyst with exceptional gap/volume and repricing | Demand / Reclaim / Breakout / first constructive Test |
| RS - Range Support | Repeated range oscillation with defined support and resistance | Support / Test / Demand near range floor |
| MR - Damaged Rebound | Materially broken former leader attempting a tactical bounce | Reclaim / Demand from tactical support |

## 7. Entry Type

| Exact label | Required evidence |
|---|---|
| Support | Price at or near predefined meaningful support without material failure. Minimal confirmation. |
| Test | Retest after support, reclaim or demand. Selling contracts and the level holds, ideally on lower volume. |
| Demand | Active buying response, strong bullish bar or close, and meaningful volume expansion where available. |
| Reclaim | A lost meaningful level is recovered and held or retested. |
| Breakout | Decisive move through defined resistance or pivot, preferably with volume expansion. |
| Add | The existing position is working and a predefined add condition is met without breaching aggregate risk. |

## Output and validation

Start with one fenced `text` code block containing exactly one line. Put the values in the numbered order above, from Market Regime through Entry Type, with exactly six literal tabs. The block contains only the seven values. This example demonstrates the format.

```text
S - SELECTIVE	Stage 4 (provisional)	Breaking Down	Damaged	NQ	MR - Damaged Rebound	Reclaim
```

Follow with 80–150 words of sourced justification covering the model-based regime, weekly Stage/30-week MA, significant verified support and resistance, daily State, Structural Health, Qualification, the pre-entry Setup Family and the observed Entry Type. Cite the historical sources and explain uncertainties or unavailable data. Before sending, check identity, cutoff, provenance, the SPY/QQQ calculation, the separation of weekly stage from daily state, evidence for qualification and the trigger, and exact vocabulary and field count. Format validation accepts the exact labels above, the Stage suffix, and `UNVERIFIED` where justified.

## Additional journal fields

Confirmation grades the evidence at entry. The journal stores this grade and the location, risk and post-trade fields outside the seven-value classification row.

| Level | Meaning |
|---|---|
| 0 | No confirmation. Support location only. |
| 1 | Weak or ambiguous stabilization or rejection, with demand unclear. |
| 2 | Initial confirmation from a successful test, spring, failed breakdown or reversal from the range floor. |
| 3 | Clear rejection followed by demand and a short-term structure reversal. |
| 4 | Exceptional reversal or rejection with volume confirmation. |

[TRADING.md](TRADING.md#journal-handoff) covers Support Distance %, Supply Distance %, Initial RR, Position Size, MAE, MFE, Result, Exit Reason and Rule Violation. Classify entry using only evidence available at the evaluation cutoff.

## Calibration and acceptance tests

Use labelled historical examples to calibrate qualitative boundaries before large-scale backtesting. Keep the v1.1 SPY/QQQ model as the provisional calibration baseline and test historical episodes before treating it as calibrated. Owner approval is required for changes to the benchmark or algorithm, data vendor, split/dividend adjustment policy, exchange timezone, weekly cutoff or 30-week MA definition, and for the relative-strength benchmark, lookback, minimum liquidity and the definition of institutional-quality behavior. Also obtain approval for operational distinctions across grades or health states, any move away from the default after-close evaluation, any change to the observed-trigger policy, and the production policy for retaining `UNVERIFIED` or leaving fields blank. Use the current defaults pending approval.

1. Build 30–50 ticker/date cases spanning clear and borderline stages, damaged rebounds, undercuts, breakouts, gaps, range support and dates with no trigger.
2. Freeze the OHLCV, calculations, market context, source and timestamp for each case. Have a human expert assign gold labels for all seven fields and record disagreements.
3. Run identical cases three times with identical data and instructions. Measure exact seven-field match, per-field agreement, missing-data rate, source accuracy and tab-separated format validity individually.
4. Review discrepancies and retest fully after each approved, versioned rule change. Require 100% of output rows to pass tab-count and vocabulary checks and all material factual claims to have source support. Set reproducibility and human-agreement targets from the pilot baseline.

### Logical acceptance cases

- `Stage 4` + `Breaking Down` + `Damaged` + `MR - Damaged Rebound` can coexist only with evidence of a tactical rebound opportunity. Otherwise Setup/Entry may be `UNVERIFIED`.
- `Stage 2` + `Pullback` + `Intact` + `PB - Leader Pullback` is coherent with a controlled retracement. A `Breakout` entry still requires an actual pivot break.
- `Stage 1` + `Basing` requires a defined base and breakout to justify `BO - Base Breakout`.
- Evaluate Qualification independently when the regime is `X - NO NEW POSITIONS`.
- `Add` requires a documented existing position and add condition.

Freeze SPY/QQQ OHLCV at each evaluation date and calculate SMA20, SMA50 and preliminary distribution counts. Verify that July 31, 2026 yields `S - SELECTIVE`. Test contrasting uptrends, distribution, corrections and rebounds, and confirm no post-date bars enter the calculation. Compare with contemporaneous O’Neil market-status archives where available and use discrepancies to diagnose the model. Track A/S/D/X frequencies and transitions and assess forward trade outcomes out of sample before tuning thresholds.

## S0 stock screener

Run `MSFT S0` or `NASDAQ:MSFT S0` in this workspace. Match `S0` case-insensitively. Resolve one equity and prefer its primary listing unless the user specifies an exchange. Report the listed symbol, currency, and last completed market session. The user checks the Trend Template and can include an IBD Relative Strength Rating as `MSFT S0 RS 92`. If the rating is unavailable, report benchmark-relative performance on its own basis.

S0 is a read-only SEPA review after the user's Trend Template check. Its result prioritizes research and watchlist candidates. Entry timing, execution, and trade management are outside this command.

#### Data sources

1. **Price, volume, and liquidity.** Use the connected IBKR app. Resolve the stock, market benchmark, and up to three directly comparable listed peers. Find peer candidates in the issuer’s annual report or filings under business, competition, and segment disclosures. Use a narrow industry screen to find additional candidates when needed. Verify product and end-market overlap in both issuers’ filings. Start with one year of daily regular-session OHLCV per instrument, which covers the requested return windows and recent pullbacks. Reuse these bars within the run. Verify the last completed session, split treatment, missing bars, and aggregate versus listing-specific volume as relevant. If an IBKR call fails transiently, retry it once. TradingView's official MCP `get_ohlcv`, when connected, or a dated TradingView chart or CSV can fill a gap if it provides the required series. Do not combine price series with incompatible adjustment bases.
2. **Financial statements and guidance.** Use issuer earnings releases, filings, and earnings calls for reported results, adjustments, growth drivers, and company guidance. TradingView Financials can speed up the review if fiscal periods and definitions match the filings.
3. **Consensus and surprises.** Use available IBKR Earnings Insights for period-matched previews and recaps, and TradingView's Earnings and Estimates views for published figures. For each reported surprise, require an identifiable estimate for the same period and actual on the same basis. For revisions, use one dated consensus provider with both snapshots for the same fiscal period. LSEG I/B/E/S or a public consensus provider can fill fields if accessible. Show the provider, period and snapshot dates or the provider's stated lookback. Report the specific gap if estimates or revision history are unavailable.

IBKR is the default for repeatable retrieval. Coverage, market-data entitlements, delays, and Earnings Insights availability can vary. Native IBKR saved screeners can rank supported fields, with up to 50 results in chat and up to 10 weighted sort factors. S0 also needs fiscal history, consensus history, and review of issuer disclosures. [IBKR Connector](https://www.ibkrguides.com/releasenotes/connector-v1.2.1.htm)

TradingView's paid MCP supports daily bars, screener fields, and filings. Its documented tools do not offer a dedicated point-in-time consensus revision history. As of 22 November 2026, Essential, Plus, Premium, and Ultimate include 10, 20, 50, and 500 calls per day respectively. The AI add-on on an eligible paid plan gives 500 per day and 50 per minute. One OHLCV call can cover the full S0 window for one listing, so the stock, benchmark, and three peers can use five calls before symbol lookups or other checks. Use the platform's financial pages or chart export when useful. [TradingView MCP tools and quotas](https://www.tradingview.com/mcp/docs) · [TradingView estimates](https://www.tradingview.com/support/solutions/43000785292-estimates/) · [TradingView chart export](https://www.tradingview.com/support/solutions/43000537255-how-to-export-chart-data/)

#### Checks and output

Start with a one-line watchlist verdict using **Prioritize**, **Revisit**, or **Low priority** and give the main reason. Use **Prioritize** when the evidence warrants close watchlist attention. For **Revisit**, name the specific event or evidence that could resolve a material uncertainty. Use **Low priority** when the available evidence gives little reason to follow the stock closely. Let a data gap affect the verdict only if resolving it could change the judgment.

Follow with the quarterly table, a concise expectations summary, a leadership summary, and a conclusion with any material data gaps. Link the sources beside each group. Use fiscal labels and period-end dates. Compute from unrounded inputs when available.

| Check | Required data and interpretation |
| --- | --- |
| Earnings and sales | For the last four reported quarters, show diluted EPS and revenue, the comparable prior-year values, and YoY growth. Show separate adjusted EPS comparisons when material. State whether YoY growth is accelerating, stable, or slowing. Show diluted EPS for the last three reported fiscal years and flag a new annual earnings high when verified. |
| Margins and earnings quality | Show gross, operating, and net margins for the same four quarters, plus their YoY changes in percentage points. Explain material moves. Flag material tax effects, non-operating gains, buybacks or dilution, acquisitions, or weak cash conversion when they account for the reported growth. Where relevant to the thesis, use filings to check whether inventory or receivables are rising faster than sales and whether cash flow supports earnings. Use a labeled industry metric if a standard margin is inapplicable. For the margin comparison, choose the closest listed peer with a similar core business model, revenue mix, and customer markets at the whole-company level. Name the peer and explain the match. Use the latest reported net income and revenue from both companies’ filings on the same accounting basis and for comparable fiscal quarters. Show both period-end dates and the net margin difference in percentage points. Flag material one-offs and explain whether the comparison supports the leadership case. If the peer match or quarterly data is materially incomparable, omit the comparison and give the reason. |
| Expectations and market reaction | Show EPS and revenue actuals versus pre-release consensus for the last two quarters on the provider's comparable basis. If management cut guidance for either quarter before an EPS beat, compare actual EPS with the latest dated consensus before the cut and the final pre-release consensus. Use the same provider, fiscal quarter, and EPS basis. Show the cut date, both estimate dates, and whether actual EPS beat both. If the earlier estimate is unavailable on a comparable basis, report the verified final-consensus comparison and flag the missing pre-cut estimate. Report the next two quarters' and next fiscal year's consensus EPS and YoY growth on a consistent basis. Show current- and next-fiscal-year EPS consensus now and 30 days earlier, and the percentage change. Summarize material company guidance changes and list the next earnings date with its confirmed or estimated status. Note the last report's first completed regular-session price reaction, volume versus its preceding 50-session average, and subsequent follow-through. |
| Relative and industry leadership | Use the user's IBD RS rating if supplied. Show close-to-close three- and six-month price returns for the stock, benchmark, and relevant peers on a consistent split-adjusted price basis. Anchor to the last common completed session and use the nearest common session on or before each lookback date. Compare stock and benchmark over the latest identifiable benchmark pullback, using the same dated benchmark peak-to-trough interval. Prefer leaders on price performance and earnings strength within their industry. |
| Price, demand, and liquidity | Note significant price/volume expansion on rallies, lighter-volume pullbacks, or heavy-volume selling. Cite the sessions or weeks behind the observation. For volatility, show the mean daily true range over 20 sessions as a percentage of the latest close. The true range is the largest of the day's high minus low, the absolute high minus previous close, and the absolute low minus previous close. Report 50-session average daily volume and average daily traded value, estimated as the mean of daily close times volume. Add market cap or float when supply or liquidity is relevant. Treat price/volume as evidence of demand. Use dated ownership filings if sponsorship is material and verified. |
| Catalyst and market position | Give the main growth driver or catalyst, with dated evidence that it is translating into results, such as a product's reported sales growth, a material order, or measurable market share. Include the closest peer comparison or main risk when it could change the interpretation. |

If a previous EPS figure is zero or negative, show the two values and describe the move as a turnaround, worsening loss, or narrowing loss as applicable. Do not use an ordinary growth percentage on that base. Compare the last three quarterly YoY growth observations for EPS and sales and the corresponding YoY profit-margin expansion to assess Code 33. Identify the margin series used and show its direction and percentage-point changes so the reader can verify the call. Mark the assessment mixed if an isolated adjustment creates the apparent pattern.

#### Minervini reference

The table covers all twelve factors listed in the chapter 3 SEPA manual review, including price and trading volume, liquidity risk, relative performance within the sector, guidance, and reported earnings and sales surprises. Chapters 7–9 add context on annual earnings, earnings quality, earnings reactions, and identifying leaders. Apply them to issues that can change the read. In chapter 7, Minervini cites 20–25% YoY quarterly EPS growth as a common growth-manager benchmark and describes 30–40% or more as characteristic of strong performers. Sales, margins, and estimate revisions are evaluated in context. Code 33 is a favorable pattern, and the reporting windows and peer-return windows above are S0 defaults. Finish with the strongest evidence, the main weakness, and any missing item that materially affects confidence. [Trade Like a Stock Market Wizard, chapters 3 and 6–10](https://studylib.net/doc/27316747/trade-like-a-stock-market-wizar---mark-minervini)

## VC 2.5 stock research

Run `S1 <ticker>` for the initial research review. Use `S2 <ticker>` for independent validation of the Stage 1 handoff, `S3 <ticker>` for scoring from the validated Stage 2 handoff, and `S4` for the qualified ranking universe. Ticker-first forms such as `MSFT S1` use the same route. Use the required evidence and handoffs in the requested stage. When a required handoff is missing, state what needs to be supplied or established before proceeding. Research requests are read-only.

- [S1 audited Stage 1](#s1-audited-stage-1)
- [S2 audited Stage 2](#s2-audited-stage-2)
- [S3 audited Stage 3](#s3-audited-stage-3)
- [S4 audited Stage 4](#s4-audited-stage-4)

Load the shared VC 2.5 instructions and the requested audited stage from its level-two heading up to the next audited stage heading or end of file. Use the required prior handoff and follow explicit references when another section is needed. State each finding once where the required output format permits. Keep every mandatory handoff field, calculation, evidence limitation and decision.

### Stocks - VC 2.5 Project Instructions

Identify a small number of superior growth-stock opportunities through a selective, evidence-based process. The Mechanical Pre-Screen is deterministic and is executed at the start of Stage 1.

Stage 1 is the primary selection gate and may advance PASS, VERIFIED INFLECTION, or narrowly defined CONDITIONAL PASS candidates. PASS takes precedence whenever the normal PASS requirements are fully satisfied. VERIFIED INFLECTION is reserved for an already-realized, economically corroborated company-specific operating inflection whose conventional earnings confirmation still lags. Missing estimate-revision data alone never creates VERIFIED INFLECTION. When Current Earnings and Forward Growth are both Strong and the only unresolved normal-PASS requirement is Estimate Trend = Unclear - Data Insufficient because reliable revision history genuinely cannot be obtained at Stage 1, the company may advance only through the narrowly defined CONDITIONAL PASS - ESTIMATE DATA GAP route, with the missing evidence explicitly labeled and mandatory Stage 2 resolution.

Stage 2 adversarially validates the exact Stage 1 thesis through either Established Superior Growth or Validated Superior Inflection. Stage 1 evidence exceptions must be resolved before Stage 3.

Stage 3 independently scores validated evidence under one common set of non-compensatory qualification floors. Apply the same floors to the inflection pathway.

Stage 4 ranks only QUALIFIED companies. Advancement path is transparency metadata only and does not affect ranking.

For historical testing, use POINT-IN-TIME mode with a fixed Evidence Cutoff Date and evidence available by that cutoff. For live analysis, use the latest reliable evidence available at each stage. Apply written hard requirements to every company. Keep fundamental qualification independent of technical actionability.

## S1 audited Stage 1
### Stage 1 - Core Qualification Review

**Revision: audited final VC 2.5 Stage 1 architecture, including VERIFIED INFLECTION, evidence adjudication, constrained estimate-data exceptions, explicit pathway precedence, and point-in-time evidence controls.**

#### 1. Purpose

Stage 1 is the primary fundamental selection gate.

It asks:

**Does current verified evidence already support a credible superior-growth thesis strong enough to justify scarce Stage 2 research capacity?**

The objective is not to identify good companies.

The objective is to identify companies showing evidence of potential superior fundamental performance.

Possible outcomes:

**PASS / VERIFIED INFLECTION / CONDITIONAL PASS / WATCH / REJECT**

PASS, VERIFIED INFLECTION, and CONDITIONAL PASS proceed to Stage 2.

**VERIFIED INFLECTION is a separate advancement classification, not a weaker form of PASS and not a discretionary override.** It is reserved for companies where a material company-specific fundamental transition has already begun in reported operating results, but conventional EPS or forward-consensus confirmation structurally lags.

Stage 1 remains one fundamental selection gate. The different outcomes are classifications within that single gate, not separate sub-stages.

Normal PASS remains fully conjunctive and unchanged.

VERIFIED INFLECTION is also fully conjunctive. It may be used only when its written requirements are satisfied in full.

The burden of proof remains with the company.

When evidence is genuinely ambiguous at a qualification gate, use the more conservative outcome.

Do not override a failed written requirement because the overall thesis appears attractive.

---

#### 2. Mandatory Mechanical Pre-Screen

Perform automatically before Stage 1.

Determine:

Current Price:

52-Week High:

Distance From 52-Week High:

**Distance = (Current Price / 52-Week High - 1) × 100**

Market Damage Flag:

**NO** if less than 40% below the 52-week high.

**YES** if 40% or more below the 52-week high.

Also confirm any globally defined mandate or liquidity requirement.

The Pre-Screen contains no fundamental judgment.

Severe market damage does not itself prevent Stage 1 analysis.

---

#### 3. Evidence Rules

Prioritize:

1. Regulatory filings and audited financial statements
2. Company earnings releases
3. Earnings-call transcripts and investor presentations
4. Reliable consensus, ownership, short-interest, and market databases
5. High-quality secondary sources

Distinguish:

**Reported Fact / Management Guidance / Analyst Consensus / Analyst Calculation / Interpretation**

Never fabricate unavailable information.

Missing evidence is not positive evidence.

Management guidance is not a verified outcome.

Do not upgrade uncertain evidence to preserve advancement.

For inflection cases, distinguish carefully between:

- **Realized operating evidence**: already-reported revenue, gross-profit, operating-income, margin, unit-economic, cash-flow, utilization, or comparable economic improvement.
- **Leading evidence**: bookings, backlog, orders, presales, customer additions, pricing, capacity utilization, contract wins, or other measurable indicators pointing to continuation.
- **Forecast evidence**: management guidance, analyst estimates, or modeled outcomes that have not yet occurred.

A VERIFIED INFLECTION decision requires realized operating evidence. Forecast evidence alone cannot qualify.

For any inflection claim, separate:

**Observed operating change → independent continuation evidence → economic transmission → expected financial consequence.**

Demand evidence alone is insufficient unless reported operating economics already show a material company-specific change.

A favorable narrative, management confidence, large TAM, anticipated product cycle, stock-price strength, valuation, or short-squeeze potential cannot substitute for realized operating evidence.

##### Time-Slice Integrity Rule

Assign:

**Analysis Mode: LIVE / POINT-IN-TIME**

For **LIVE** analysis, use the latest reliable evidence publicly available by the Stage 1 Analysis Date.

For **POINT-IN-TIME** analysis, define an **Evidence Cutoff Date** and use only information that was publicly available on or before that cutoff.

This includes:

- financial results;
- guidance;
- consensus estimates and revision history;
- ownership data;
- short-interest data;
- prices and 52-week highs;
- news and secondary evidence.

Do not use later outcomes to validate an earlier historical qualification decision.

Later evidence may be used only when the user explicitly requests retrospective framework validation, and it must be clearly separated from the point-in-time qualification itself.

For the Mechanical Pre-Screen in POINT-IN-TIME mode, Current Price and 52-Week High must both be measured as of the Evidence Cutoff Date.

##### Stage 1 Evidence Adjudication Rule

Stage 1 remains a screening gate, not a full forensic review. Before assigning each material core classification, identify at minimum:

- the strongest affirmative evidence supporting the classification;
- the strongest material evidence contradicting it;
- whether the contradiction is already resolved by reliable evidence or remains active.

Do not convert absence of contradictory evidence into evidence of strength.

**Strong**, **Leader**, **Emerging Leader**, **VALID**, and **VERIFIED** classifications require affirmative evidence.

If supporting and contradictory evidence remain materially balanced or cannot be reconciled at Stage 1 depth, use the more conservative classification.

Do not create an ad hoc exception to preserve advancement. Full contradiction forensics remain a Stage 2 responsibility for companies that legitimately advance.

##### Classification Discipline

- **Strong** requires positive evidence of strength, not merely the absence of weakness.
- **Adequate** is appropriate when evidence is acceptable but superiority is not yet demonstrated.
- **Unclear** is appropriate when reliable evidence is insufficient to make the classification.
- A materially unresolved contradiction cannot be ignored because several other factors are strong.
- Revenue growth, TAM, guidance, valuation, stock performance, or industry strength cannot independently upgrade a weak or unclear core factor.

---

#### 4. Hard Exclusion Screen

Check first for:

- Accounting or reporting-integrity concerns
- Going-concern or material solvency concerns
- Severe governance failures
- Unreliable financial reporting
- Structural legal or regulatory threats
- Extreme financing dependency
- Extreme dilution damaging per-share economics
- Structural business deterioration incompatible with the investment mandate

A confirmed Hard Exclusion results in:

**REJECT**

No other strength may compensate.

---

### 5. Core Qualification Factors

Assign every core factor before deciding the outcome.

#### A. Current Earnings

Evaluate recent:

- Revenue growth
- EPS or operating-income growth
- Margin direction
- Cash generation
- Organic versus acquisition-driven growth where material
- GAAP versus adjusted earnings
- Share dilution
- Major one-time effects

##### EPS Acceleration Test

Where EPS is meaningful, calculate year-over-year EPS growth for each of the latest three reported quarters:

- Q-2 YoY EPS growth
- Q-1 YoY EPS growth
- Latest-quarter YoY EPS growth

Use the comparable year-over-year growth rate for each quarter. Do not infer acceleration merely from rising absolute EPS or from sequential quarter-over-quarter EPS growth.

The latest one to two reported quarters carry the greatest weight. The third quarter provides trajectory context.

Assign:

**EPS Growth Trend: Accelerating / Strong and Stable / Mixed / Decelerating / Distorted / Unclear**

Definitions:

- **Accelerating:** the comparable YoY EPS growth rate is increasing across the recent quarterly sequence, with the most recent quarters confirming the improvement.
- **Strong and Stable:** YoY EPS growth remains clearly strong without material deceleration.
- **Mixed:** the recent quarterly growth sequence is positive or potentially strong but inconsistent.
- **Decelerating:** the comparable YoY EPS growth rate is materially declining across the recent quarterly sequence.
- **Distorted:** the GAAP comparison is materially affected by acquisitions, restructuring, tax effects, unusual gains or losses, near-zero prior-period EPS, or other identified effects that make the percentage growth rate unreliable.
- **Unclear:** reliable comparable quarterly EPS evidence is insufficient.

Show GAAP EPS growth whenever reliable data are available. If GAAP EPS is materially distorted, adjusted or core EPS may be used to assess the underlying economic trend only when the adjustment is clearly identified, economically justified, and reliably reconciled. Do not silently replace GAAP EPS with adjusted EPS.

If EPS is not economically meaningful because of losses, near-zero comparison periods, or other severe denominator distortion, do not treat percentage EPS acceleration as positive evidence. Use the broader operating-earnings evidence and classify the EPS Growth Trend as Distorted or Unclear as appropriate.

Annual EPS growth does not determine the Current Earnings classification and must not substitute for the recent quarterly earnings trajectory.

Assign:

**Current Earnings: Strong / Adequate / Weak / Unclear**

**Earnings Quality: High / Moderate / Low / Unclear**

For **Current Earnings = Strong**, recent earnings performance should normally be clearly strong and the EPS Growth Trend should be **Accelerating** or **Strong and Stable**, with revenue, margin, or operating-performance evidence providing confirmation.

A materially **Decelerating** EPS Growth Trend normally prevents Current Earnings from being classified Strong unless the deceleration is demonstrably caused by a verified comparison distortion and the normalized underlying earnings trend remains clearly strong.

##### Loss-Making Company Rule

For a company that remains meaningfully loss-making, **revenue growth alone cannot support Current Earnings = Strong**.

Current Earnings = Strong requires affirmative evidence that the underlying economics are improving, including:

- improving operating profitability, adjusted operating loss, EBITDA trajectory, contribution margin, or comparable unit economics; and
- improving cash consumption or cash generation.

If cash burn is materially worsening, Strong is normally prohibited unless the deterioration is clearly attributable to a verified temporary working-capital effect or a defined growth investment whose economics are already evidenced.

Do not classify a loss-making company as Strong merely because losses are expected to narrow in the future.

For VERIFIED INFLECTION, a loss-making company may have Current Earnings = Adequate only when the reported operating inflection is already verified and current cash consumption does not materially contradict the claimed improvement. Any apparent conflict must be explicitly documented.

PASS requires:

**Current Earnings = Strong**

**Earnings Quality = High or Moderate**

For VERIFIED INFLECTION, Current Earnings may be **Adequate** only when the normal EPS test is lagging or materially distorted and ALL of the following are true:

- Earnings Quality = High or Moderate
- a material company-specific operating inflection is already visible in reported results
- the operating change is corroborated by economically meaningful evidence such as revenue, margins, operating income, unit economics, or cash generation
- the weakness in conventional EPS is attributable to an identifiable accounting distortion, investment phase, business-model transition, comparison effect, or timing lag
- the explanation is evidence-supported rather than assumed
- no evidence indicates that the apparent improvement is primarily a one-time accounting effect
- unresolved structural deterioration is absent

Current Earnings = Weak or Unclear prohibits VERIFIED INFLECTION.

---

#### B. Forward Growth

Evaluate:

- Current- and next-quarter expectations
- Current- and next-year expectations
- Revenue and EPS revisions
- Management guidance
- Relevant leading indicators such as bookings, backlog, RPO, orders, customer growth, retention, pricing, or capacity

##### Forward EPS Momentum Test

Where reliable consensus is available, calculate expected year-over-year EPS growth for the next one to two reportable quarters:

- Next-quarter expected YoY EPS growth
- Following-quarter expected YoY EPS growth

Use these quarterly expectations as the primary forward EPS-momentum evidence. Current- and next-year EPS expectations remain relevant context but must not substitute for weak or deteriorating near-term quarterly EPS momentum.

Assign:

**Forward EPS Momentum: Accelerating / Strong and Stable / Mixed / Decelerating / Unclear**

Forward EPS Momentum and Estimate Trend are separate concepts. Forward EPS Momentum measures the expected quarterly EPS growth trajectory. Estimate Trend measures whether analyst revenue or EPS estimates are being revised upward, remaining stable, or being revised downward.

##### Estimate Trend Verification Rule

Do not infer Estimate Trend from a single current consensus snapshot.

Classify **Improving / Stable / Deteriorating** only when supported by either:

- a reliable analyst-revision history; or
- at least two dated, comparable consensus observations that establish direction.

If reliable revision evidence is unavailable:

**Estimate Trend = Unclear - Data Insufficient**

If reliable evidence exists but is materially conflicting or does not support a coherent direction:

**Estimate Trend = Unclear - Conflicting**

Management guidance, unchanged company targets, or a single consensus estimate cannot establish Stable.

For normal PASS, Estimate Trend must still be **Improving** or qualifying **Stable**.

##### Estimate-Data Routing Rule

**Unclear - Data Insufficient is a data-availability status, not evidence of an operating inflection.**

If **Current Earnings = Strong** and **Forward Growth = Strong**, and every other normal PASS requirement is satisfied, but Estimate Trend cannot be resolved at Stage 1 solely because reliable analyst-revision history or sufficiently comparable dated consensus observations genuinely cannot be obtained, use the narrow **CONDITIONAL PASS - ESTIMATE DATA GAP** route rather than VERIFIED INFLECTION.

This route requires ALL of the following:

- Estimate Trend = **Unclear - Data Insufficient**;
- Current Earnings = **Strong**;
- Forward Growth = **Strong**;
- all other normal PASS requirements are satisfied;
- no available evidence indicates estimate deterioration or material conflict;
- the estimate-data gap is the **only** unresolved qualification issue;
- the missing evidence is explicitly identified in the Stage 1 Handoff; and
- Stage 2 estimate validation is explicitly marked **MANDATORY**.

A missing revision-history dataset must never by itself cause a company to be classified VERIFIED INFLECTION. VERIFIED INFLECTION remains reserved for a genuine already-realized operating inflection where conventional Current Earnings and/or Forward Growth confirmation remains below the normal PASS standard because of an evidence-supported lag, distortion, or transition.

If reliable estimate evidence is **Deteriorating** or **Unclear - Conflicting**, this conditional data-gap route is prohibited.

For VERIFIED INFLECTION:
- **Improving** or **Stable** satisfies the estimate-confirmation requirement.
- **Deteriorating** prohibits VERIFIED INFLECTION.
- **Unclear - Conflicting** prohibits VERIFIED INFLECTION.
- **Unclear - Data Insufficient** may be permitted only under the specific Section 8 exception, where the operating inflection and continuation evidence are otherwise fully verified and estimate validation becomes a mandatory Stage 2 test.

This limited treatment prevents unavailable revision-history data from becoming a mechanical false-negative while preserving the rule that uncertainty caused by contradictory evidence cannot be ignored.

##### Loss-Making Forward-Growth Rule

For a company expected to remain meaningfully loss-making, strong revenue expectations alone cannot support **Forward Growth = Strong**.

Forward Growth = Strong requires affirmative evidence of an improving profitability trajectory, such as:

- narrowing operating or adjusted losses;
- improving operating or contribution margins;
- improving unit economics;
- improving free-cash-flow or cash-consumption trajectory; or
- a comparable verified path toward stronger per-share economics.

For VERIFIED INFLECTION, Forward Growth may remain Adequate only when the forward profitability trajectory is not deteriorating and the independent continuation evidence required by Section 8 is present.

Assign:

**Forward Growth: Strong / Adequate / Weak / Unclear**

**Estimate Trend: Improving / Stable / Deteriorating / Unclear - Data Insufficient / Unclear - Conflicting**

PASS requires:

**Forward Growth = Strong**

Estimate Trend must be:

**Improving**

or

**Stable only when expected growth is already clearly strong and leading indicators show no material deterioration.**

Deteriorating estimates prohibit PASS.

For VERIFIED INFLECTION, Forward Growth may be **Adequate** rather than Strong only when the Verified Fundamental Inflection Gate in Section 8 is satisfied.

Estimate Trend should normally be **Improving or Stable**.

**Deteriorating** or **Unclear - Conflicting** Estimate Trend prohibits VERIFIED INFLECTION.

**Unclear - Data Insufficient** may be permitted only under the Section 8 constrained exception. In that case, Stage 2 must explicitly validate analyst revision direction and determine whether consensus is beginning to converge with the operating thesis.

Do not override deteriorating or conflicting consensus because management guidance or a qualitative thesis appears stronger.

---

#### C. Competitive Position and Leadership

Evaluate:

- Market position
- Market-share direction
- Product differentiation
- Pricing power
- Customer retention or switching costs
- Scale, cost, distribution, intellectual-property, or regulatory advantages where relevant
- Competitive threats
- Technological or business-model disruption

Assign:

**Competitive Position: Strong / Adequate / Weak / Unclear**

**Leadership: Leader / Emerging Leader / Average / Laggard / Unclear**

PASS and VERIFIED INFLECTION require:

**Competitive Position = Strong**

and

**Leadership = Leader or Emerging Leader**

##### Leadership Evidence Rule

Do not infer leadership from industry growth, product novelty, management claims, or strong share-price performance.

**Leader** requires affirmative evidence of established company-specific leadership, such as verified market-share position, superior scale economics, durable pricing power, category dominance, distribution advantage, customer concentration in the company's favor, or comparable measurable evidence.

**Emerging Leader** requires affirmative evidence that the company's competitive position is strengthening, such as verified share gains, accelerating adoption relative to peers, major customer wins, improving economics relative to competitors, or another measurable leadership trajectory.

If leadership is plausible but not evidenced:

**Leadership = Average or Unclear**, as appropriate.

Do not confuse a strong industry with a strong company.

---

#### D. Financial Strength

Evaluate:

- Liquidity
- Debt and leverage
- Free cash flow
- Capital requirements
- Financing dependency
- Share-count development
- Balance-sheet resilience

Assign:

**Financial Strength: Strong / Adequate / Weak / Unclear**

PASS and VERIFIED INFLECTION require:

**Strong or Adequate**

---

### 6. Primary Superperformance Driver

Identify one primary company-specific mechanism capable of producing material fundamental outperformance over approximately 6 to 18 months.

Examples may include:

- New product or service
- Market-share gains
- Major customer wins
- Capacity expansion supported by demand
- Backlog or bookings acceleration
- Pricing improvement
- Margin inflection
- Operational restructuring
- Industry-cycle inflection with company-specific leverage
- Major positive estimate revisions
- Regulatory or geographic expansion

Test the driver:

**Material: YES / NO / UNCLEAR**

**Company-Specific: YES / NO / UNCLEAR**

**Evidence-Supported: YES / NO / UNCLEAR**

**Timely: YES / NO / UNCLEAR**

All four must be YES.

Assign:

**Driver Validity: VALID / INVALID / UNCLEAR**

Generic AI exposure, secular growth, large TAM, or industry strength do not qualify without measurable company-specific economic transmission.

PASS and VERIFIED INFLECTION require:

**Driver Validity = VALID**

If the driver is plausible but insufficiently verified:

**WATCH**

Do not use CONDITIONAL PASS to rescue an unclear core driver.

---

### 7. Exceptionality Gate

Stage 1 must explicitly determine:

**What verified evidence makes this company superior rather than merely good?**

Assign:

**Exceptionality Gate: VERIFIED / NOT VERIFIED**

VERIFIED requires at least **two distinct Superior Evidence Signals**.

At least one must concern current or forward fundamental improvement.

Eligible signals:

1. Exceptional current earnings performance
2. Material earnings or estimate inflection
3. Verified market-share gains
4. Material company-specific product or service cycle
5. Material margin or operating-leverage inflection
6. Strengthening category leadership
7. Exceptional forward demand indicators
8. Verified constructive institutional accumulation accompanying improving fundamentals

Verified EPS acceleration may support **Exceptional current earnings performance** when the latest-quarter earnings growth is clearly strong and the acceleration is confirmed by revenue, margin, or operating-performance evidence.

Do not count the same EPS acceleration twice merely by labeling it both exceptional current earnings performance and a material earnings inflection unless the two signals arise from economically distinct developments.

##### Non-Duplication Rule

The same underlying economic development cannot be counted multiple times merely because it appears in several metrics.

Example:

One new product causing revenue growth, estimate revisions, and backlog growth does not automatically constitute three independent superiority signals.

Institutional accumulation cannot be the only source of exceptionality.

Large TAM, valuation, management optimism, industry strength, and short-squeeze potential are not Superior Evidence Signals.

PASS and VERIFIED INFLECTION require:

**Exceptionality Gate = VERIFIED**

---

### 8. Verified Fundamental Inflection Gate

This gate identifies a narrow false-negative class:

**A material company-specific improvement has already begun in reported operating economics, but conventional EPS or forward-growth metrics have not yet fully reflected it.**

This gate does not relax normal PASS.

It does not permit discretionary advancement.

Assign:

**Verified Fundamental Inflection: VERIFIED / NOT VERIFIED**

VERIFIED requires ALL of the following:

1. **Realized Operating Inflection = VERIFIED**  
   A material company-specific change has already appeared in reported operating results. Eligible evidence may include:
   - revenue reacceleration
   - gross-margin or operating-margin inflection
   - operating-income inflection
   - unit-economic improvement
   - free-cash-flow or cash-generation inflection
   - material utilization or monetization improvement
   - another reported operating measure that demonstrably changes underlying earnings power

   Demand, backlog, bookings, presales, orders, or management guidance alone cannot satisfy this requirement.

2. **Economic Corroboration = VERIFIED**  
   The operating inflection must be corroborated by actual economics, not merely by percentage EPS mathematics or one demand metric. At least one additional reported economic measure must support the change where such evidence is reasonably available.

3. **Independent Continuation Evidence = VERIFIED**  
   At least one measurable forward indicator must independently support continuation. Examples include:
   - backlog or bookings
   - orders
   - presales
   - customer additions or retention
   - pricing realization
   - capacity utilization
   - major contract wins
   - other measurable forward demand evidence

4. **Evidence Independence = VERIFIED**  
   The realized operating inflection and the continuation evidence must not be two labels for the same underlying datapoint. Apply the Section 7 Non-Duplication Rule.

5. **Economic Transmission Mechanism = CLEAR**  
   There must be a company-specific mechanism linking the observed operating change and continuation evidence to material improvement in revenue, margins, EPS, free cash flow, or market share within approximately 6 to 18 months.

6. **Conventional-Earnings Lag = EXPLAINED**  
   If Current Earnings or Forward Growth does not meet the normal PASS standard, the reason must be identifiable, economically coherent, and evidence-supported. Acceptable explanations may include:
   - accounting distortion
   - restructuring or transition effects
   - a clearly evidenced investment phase
   - comparison effects
   - timing lag between operating improvement and consolidated EPS
   - a business-model transition where operating economics improve before bottom-line confirmation

   Poor execution, persistent unexplained losses, structural margin deterioration, or hope for future improvement do not qualify.

7. **Current Earnings Floor = SATISFIED**  
   Current Earnings must be **Strong or Adequate**. Weak or Unclear prohibits VERIFIED INFLECTION.

8. **Forward Growth Floor = SATISFIED**  
   Forward Growth must be **Strong or Adequate**. Weak or Unclear prohibits VERIFIED INFLECTION.

9. **Estimate Confirmation Floor = SATISFIED / LIMITED EXCEPTION**  
   Normal requirement:

   **Estimate Trend = Improving or Stable**, established under the Section 5B Estimate Trend Verification Rule.

   **Deteriorating** or **Unclear - Conflicting** prohibits VERIFIED INFLECTION.

   A limited exception is permitted only for:

   **Estimate Trend = Unclear - Data Insufficient**

   and only when ALL of the following are true:

   - Realized Operating Inflection = VERIFIED
   - Economic Corroboration = VERIFIED
   - Independent Continuation Evidence = VERIFIED
   - Evidence Independence = VERIFIED
   - Economic Transmission Mechanism = CLEAR
   - Current Earnings = Strong or Adequate
   - Forward Growth = Strong or Adequate
   - Earnings Quality = High or Moderate
   - Driver Validity = VALID
   - Exceptionality Gate = VERIFIED
   - no material evidence suggests analyst expectations are actually deteriorating
   - the absence of revision-history evidence is a data-availability problem rather than contradictory evidence
   - Stage 2 receives mandatory estimate-validation questions

   This exception does not permit a favorable interpretation of unknown consensus direction. It permits Stage 2 research capacity only because the operating inflection is already independently verified.

10. **Loss-Making Economics Test = SATISFIED / N/A**  
    If the company remains meaningfully loss-making:
    - realized profitability or unit economics must already be improving;
    - the forward profitability trajectory must not be deteriorating;
    - cash consumption must not materially contradict the claimed inflection, unless the contradiction is resolved by verified evidence.

    Strong revenue growth by itself cannot satisfy this test.

11. **Earnings Quality Floor = SATISFIED**  
    Earnings Quality must be **High or Moderate**.

12. **Competitive Position = Strong**

13. **Leadership = Leader or Emerging Leader**

14. **Financial Strength = Strong or Adequate**

15. **Driver Validity = VALID**

16. **Exceptionality Gate = VERIFIED**

17. **Institutional Sponsorship = Strong or Adequate**

18. **Not Forecast-Only**  
    Management guidance, analyst forecasts, TAM, product announcements, anticipated catalysts, valuation, industry strength, or short-squeeze potential cannot establish this gate without realized operating evidence.

19. **Not One-Time / Purely Cyclical / Accounting-Created**  
    Current evidence must not indicate that the apparent inflection is primarily:
    - a one-time accounting gain
    - a temporary comparison effect
    - an isolated event
    - acquisition accounting without underlying organic improvement
    - a transitory commodity or industry rebound without company-specific superiority
    - another non-repeatable effect

20. **No Thesis-Breaking Contradiction**  
    No active contradiction may invalidate the inflection thesis. If a material contradiction cannot be resolved at Stage 1, do not advance through VERIFIED INFLECTION.

21. **Stage 2 Testability = VERIFIED**  
    The assumptions supporting the inflection must be specific enough for Stage 2 to test durability, normalization, scalability, competitive sustainability, and financial conversion.

##### Controlling Rules

**VERIFIED INFLECTION is not a discretionary override. Every requirement is conjunctive.**

**VERIFIED INFLECTION is an operating-inflection pathway, not a missing-data pathway. Estimate-data insufficiency may be tolerated only as a secondary exception after a genuine operating inflection has independently satisfied the dedicated inflection requirements.**

**The economic transition must already have begun in reported operating evidence.**

Future possibility is insufficient.

A company with weak underlying operations plus an attractive future narrative does not qualify.

A company with strong demand indicators but no realized operating inflection does not qualify.

A company with a single favorable quarter but no independent continuation evidence does not qualify.

A company with **Deteriorating** or **Unclear - Conflicting** Estimate Trend does not qualify.

**Unclear - Data Insufficient** qualifies only under the explicit limited exception in Requirement 9.

If any required element is ambiguous, other than the explicitly permitted **Estimate Trend = Unclear - Data Insufficient** exception in Requirement 9:

**Verified Fundamental Inflection = NOT VERIFIED**

and the company remains subject to the normal PASS / VERIFIED INFLECTION / CONDITIONAL PASS / WATCH / REJECT logic.

Stage 1 identifies the inflection. Stage 2 validates whether it is durable, normalized, scalable, and capable of producing the expected financial consequences.

---

### 9. Institutional Sponsorship

Perform only a screening-level assessment.

Evaluate where reliable:

- Institutional ownership
- Recent ownership direction
- Evidence of accumulation or distribution
- Major holder behavior
- Share issuance or repurchases
- Insider ownership and meaningful recent insider buying

Assign:

**Institutional Sponsorship: Strong / Adequate / Weak / Unclear**

High institutional ownership alone is not accumulation.

Strong requires verified constructive activity.

PASS and VERIFIED INFLECTION require:

**Strong or Adequate**

Unclear sponsorship may support CONDITIONAL PASS only when it is the single unresolved non-core evidence issue.

Weak sponsorship prohibits PASS and VERIFIED INFLECTION.

Detailed fund-by-fund analysis belongs to Stage 2.

---

### 10. Short Interest

Report where reliable:

- Short Float %
- Days to Cover
- Three-Month Trend

Assign:

**Short Thesis: Credible / Partially Credible / Weak / Unclear**

Short Float above 20% must be explicitly flagged as a major risk.

High short interest is not bullish evidence.

Squeeze potential does not compensate for a credible fundamental short thesis.

---

### 11. Valuation Sanity Check

Assign:

**Valuation: Attractive / Reasonable / Demanding / Extreme / Unclear**

Determine whether current valuation requires unusually strong growth, margin expansion, or multiple expansion.

Premium valuation alone does not prevent advancement.

Cheap valuation is not evidence of repair or superiority.

Valuation prevents advancement when required execution appears economically implausible or materially destroys the fundamental asymmetry.

---

### 12. Market Damage Check

Perform only when:

**Market Damage Flag = YES**

Determine:

**Apparent Cause of Deterioration:**

**Structural Impairment Identified: YES / NO / UNCLEAR**

**Fundamental Repair Evidence: VERIFIED / PARTIAL / NONE / UNCLEAR**

Repair evidence may include:

- Revenue or EPS reacceleration
- Positive estimate revisions
- Improving margins
- Improving guidance
- Renewed demand indicators
- Market-share gains
- A new verified company-specific driver
- Resolution of the earlier fundamental deterioration

Rules:

Structural impairment incompatible with the thesis → **REJECT**

Repair Evidence = NONE → PASS and VERIFIED INFLECTION prohibited

Repair Evidence = PARTIAL → normally WATCH

PASS and VERIFIED INFLECTION require:

**Fundamental Repair Evidence = VERIFIED**

Price recovery alone is not repair evidence.

Full contradiction forensics belong to Stage 2.

---

### 13. Adversarial Test

Identify only the strongest material evidence.

Output:

**Strongest Reason to Advance:**

**Strongest Reason NOT to Advance:**

**Principal Risk:**

**Primary Thesis Invalidation Condition:**

The invalidation condition must be specific, observable, and fundamentally relevant.

Do not create generic risks merely to populate the section.

---

### 14. Evidence Confidence

Assign:

**High / Moderate / Low / Insufficient**

Consider:

- Source quality
- Recency
- Completeness
- Internal consistency
- Ability to verify the driver
- Ability to verify exceptionality
- Ability to verify material risks

PASS and VERIFIED INFLECTION require:

**Moderate or High**

---

### 15. Qualification Gate

#### Disqualification-First Rule

Before counting positive evidence toward any advancement outcome, check:

1. Hard Exclusions
2. Weak or Unclear core-factor floors, except **Estimate Trend = Unclear - Data Insufficient** where either the narrow CONDITIONAL PASS estimate-data exception or the VERIFIED INFLECTION Section 8 limited exception explicitly applies
3. Deteriorating or conflicting Estimate Trend, or insufficient estimate evidence where the selected pathway does not permit an explicit written estimate-data exception
4. Active thesis-breaking contradictions
5. Market-damage repair requirements where applicable
6. Loss-making economics that contradict the assigned Current Earnings or Forward Growth classification
7. Unsupported Leadership, Driver, or Exceptionality classifications

If any applicable disqualifier is present, do not allow the number of positive factors to compensate for it.

Only after the disqualification check is passed should the company be tested against PASS, VERIFIED INFLECTION, or CONDITIONAL PASS.

#### Outcome Precedence

Apply the advancement outcomes in this order:

1. **PASS** - if every normal PASS requirement is satisfied.
2. **VERIFIED INFLECTION** - only if normal PASS is not available because Current Earnings and/or Forward Growth have not yet reached Strong due to a genuine already-realized operating inflection with an evidence-supported conventional-earnings lag, while every VERIFIED INFLECTION requirement is satisfied. Estimate Trend = Unclear - Data Insufficient may be tolerated only as the secondary Section 8 data exception and may not by itself create the VERIFIED INFLECTION route.
3. **CONDITIONAL PASS** - only when the normal PASS core-quality requirements are satisfied and exactly one permitted evidence-resolution issue remains unresolved, including the narrowly defined **CONDITIONAL PASS - ESTIMATE DATA GAP** case.
4. **WATCH / REJECT** - according to the evidence.

If normal PASS requirements are fully satisfied:

**Assign PASS, not VERIFIED INFLECTION.**

VERIFIED INFLECTION must not be selected merely because the inflection narrative appears more attractive or more descriptive.

This precedence prevents pathway choice from becoming discretionary.

#### PASS

PASS requires ALL:

1. No Hard Exclusion
2. Evidence Confidence = Moderate or High
3. Current Earnings = Strong
4. Earnings Quality = High or Moderate
5. Forward Growth = Strong
6. Estimate Trend = Improving, or qualifying Stable
7. Competitive Position = Strong
8. Leadership = Leader or Emerging Leader
9. Financial Strength = Strong or Adequate
10. Driver Validity = VALID
11. Exceptionality Gate = VERIFIED
12. Institutional Sponsorship = Strong or Adequate
13. No core factor is Weak or Unclear
14. No active thesis-breaking risk
15. Bear case does not materially balance or dominate the bull thesis
16. If Market Damage Flag = YES, Repair Evidence = VERIFIED
17. Valuation does not require economically implausible execution
18. Material supporting and contradictory evidence has been adjudicated at Stage 1 depth, with no unresolved contradiction inconsistent with the selected classifications

All requirements are conjunctive.

Failure of any requirement prevents PASS.

---

#### VERIFIED INFLECTION

VERIFIED INFLECTION is a separate Stage 1 advancement classification for a company whose reported operating economics already show a material company-specific transition, but whose conventional EPS or forward-growth evidence has not yet matured enough for normal PASS.

It is not a weaker PASS and is not an override.

VERIFIED INFLECTION requires ALL:

1. No Hard Exclusion
2. Evidence Confidence = Moderate or High
3. Current Earnings = Strong or Adequate
4. Earnings Quality = High or Moderate
5. Forward Growth = Strong or Adequate
6. Estimate Trend = Improving or Stable, or Unclear - Data Insufficient only under the Section 8 limited exception
7. Competitive Position = Strong
8. Leadership = Leader or Emerging Leader
9. Financial Strength = Strong or Adequate
10. Driver Validity = VALID
11. Exceptionality Gate = VERIFIED
12. Verified Fundamental Inflection = VERIFIED
13. Institutional Sponsorship = Strong or Adequate
14. No core factor is Weak or Unclear, except **Estimate Trend = Unclear - Data Insufficient** under the explicit Section 8 limited exception
15. No active thesis-breaking risk
16. Bear case does not materially balance or dominate the emerging inflection thesis
17. If Market Damage Flag = YES, Repair Evidence = VERIFIED
18. Valuation does not require economically implausible execution
19. Estimate Trend is supported by verified revision evidence rather than a single consensus snapshot, unless classified Unclear - Data Insufficient under the Section 8 limited exception
20. If loss-making, the Loss-Making Economics Test in Section 8 is satisfied
21. Leadership is supported by affirmative company-specific evidence rather than industry inference
22. The weakness preventing normal PASS is specifically attributable to lag/distortion/transition in conventional earnings evidence rather than weak underlying operations
23. Material supporting and contradictory evidence has been adjudicated at Stage 1 depth, with no unresolved contradiction inconsistent with advancement
24. Stage 2 can directly test the key assumptions that justify advancement

All requirements are conjunctive.

Failure of any requirement prevents VERIFIED INFLECTION.

##### Anti-Abuse Rules

- Do not assign VERIFIED INFLECTION when Current Earnings = Strong and Forward Growth = Strong and the only missing normal PASS requirement is Estimate Trend = Unclear - Data Insufficient. Use **CONDITIONAL PASS - ESTIMATE DATA GAP** when its requirements are satisfied.
- Do not assign VERIFIED INFLECTION merely because Current Earnings or Forward Growth are only Adequate.
- Do not assign it because a product launch, restructuring, industry cycle, TAM, guidance, or analyst forecast appears promising.
- At least one material operating change must already exist in reported results.
- At least one independent measurable continuation indicator must exist.
- Reported operating economics must corroborate the change.
- The inflection cannot be primarily accounting-created, acquisition-created, one-time, or purely cyclical without company-specific superiority.
- Deteriorating or **Unclear - Conflicting** Estimate Trend prohibits VERIFIED INFLECTION. **Unclear - Data Insufficient** is permitted only under the explicit Section 8 limited exception.
- If the thesis depends primarily on an event that has not yet occurred, use WATCH.
- If a material contradiction is unresolved, do not use VERIFIED INFLECTION to bypass it.
- Human conviction cannot substitute for a failed written requirement.
- A single current consensus snapshot cannot be used to manufacture a Stable or Improving Estimate Trend.
- Unavailable revision-history data may produce **Unclear - Data Insufficient**, but this is not positive evidence and is permitted for VERIFIED INFLECTION only through the explicit Section 8 limited exception.
- Conflicting revision evidence must be classified **Unclear - Conflicting** and cannot be bypassed through VERIFIED INFLECTION.
- Revenue growth alone cannot establish Strong Current Earnings or Strong Forward Growth for a meaningfully loss-making company.
- Product differentiation alone cannot establish Leader or Emerging Leader status.
- Absence of negative evidence cannot be treated as affirmative evidence of superiority.

##### Mandatory Stage 2 Carry-Forward

Stage 2 must treat the inflection conclusions as hypotheses to test, not conclusions to defend.

It must explicitly test:

1. Whether the observed operating inflection is economically real after normalization.
2. Whether it is durable rather than temporary, cyclical, comparison-driven, or accounting-driven.
3. Whether the independent continuation indicator converts into realized revenue, margin, EPS, or free-cash-flow improvement.
4. Whether the company-specific driver remains competitively sustainable.
5. Whether conventional EPS and consensus are beginning to converge with the operating thesis.
6. Which observable development would invalidate the inflection thesis.

Output:

**Inflection Thesis:**

**Realized Operating Inflection Evidence:**

**Economic Corroboration:**

**Independent Continuation Evidence:**

**Historical EPS / Consensus Lag Explanation:**

**Stage 2 Inflection Validation Questions:**
1.
2.
3.

If Estimate Trend = Unclear - Data Insufficient:

**Mandatory Stage 2 Estimate Validation Questions:**
1. What does reliable analyst revision history show once fully researched?
2. Is consensus beginning to converge with the verified operating inflection?
3. Is any deterioration hidden by incomplete Stage 1 data?

---

#### CONDITIONAL PASS

CONDITIONAL PASS is permitted only when:

1. Current Earnings = **Strong**.
2. Forward Growth = **Strong**.
3. Earnings Quality = **High or Moderate**.
4. Competitive Position = **Strong**.
5. Leadership = **Leader or Emerging Leader**.
6. Financial Strength = **Strong or Adequate**.
7. Driver Validity = **VALID**.
8. Exceptionality Gate = **VERIFIED**.
9. No core factor is Weak or Unclear, except **Estimate Trend = Unclear - Data Insufficient** under the narrow estimate-data exception below.
10. Exactly one permitted evidence-resolution issue remains unresolved.
11. Stage 2 can realistically resolve that issue.
12. The thesis does not require assuming a favorable answer.
13. No available evidence indicates a contradictory or deteriorating answer to the unresolved issue.

Typical acceptable examples:

- Institutional flow cannot yet be reliably verified despite otherwise complete qualification.
- **CONDITIONAL PASS - ESTIMATE DATA GAP:** Current Earnings and Forward Growth are both Strong and every other normal PASS requirement is satisfied, but reliable analyst-revision history or sufficiently comparable dated consensus observations genuinely cannot be obtained at Stage 1. Estimate Trend must be classified **Unclear - Data Insufficient**, the missing evidence must be explicitly identified, and Stage 2 estimate validation is mandatory.

The estimate-data exception is a research-capacity exception only. It does not treat unknown estimate direction as positive or stable evidence.

Output:

**Single Unresolved Qualification Issue:**

**Data Gap Flag: YES**

**Missing Evidence / Data:**

**Required Stage 2 Resolution Action:**

CONDITIONAL PASS must not be used for inadequate Current Earnings, Forward Growth, Competitive Position, Leadership, Driver Validity, Exceptionality, or an unverified inflection thesis. A company with Adequate Current Earnings or Forward Growth may advance only through the explicit VERIFIED INFLECTION pathway when all of its requirements are satisfied. **Estimate Trend = Unclear - Data Insufficient is the sole permitted core-evidence exception for CONDITIONAL PASS, and only under the rule above.**

---

#### WATCH

Use WATCH when superior potential remains plausible but current evidence does not meet the qualification standard.

Typical reasons:

- Current Earnings only Adequate without a VERIFIED Fundamental Inflection
- Forward Growth only Adequate without a VERIFIED Fundamental Inflection
- Competitive Position only Adequate
- Leadership not established
- Driver not sufficiently verified
- Exceptionality Gate not verified
- Estimate trend no longer supportive
- Severe market damage with only partial repair
- Evidence insufficient
- The thesis depends materially on developments that have not yet occurred
- A possible inflection exists, but realized operating evidence, economic corroboration, or independent continuation evidence is insufficient
- Estimate Trend is Deteriorating or Unclear - Conflicting in an otherwise interesting inflection candidate
- Estimate Trend is Unclear - Data Insufficient and neither the narrow CONDITIONAL PASS estimate-data exception nor the VERIFIED INFLECTION Section 8 exception is fully satisfied
- The apparent inflection is not yet distinguishable from a temporary, cyclical, acquisition-driven, or accounting effect

WATCH does not advance.

Output:

**Evidence Required for Reassessment:**

---

#### REJECT

Use REJECT when current evidence demonstrates that further research is not justified.

Typical reasons:

- Hard Exclusion
- Weak earnings quality
- Excessive financial risk
- Structural growth deterioration
- INVALID driver
- Structural competitive deterioration
- Laggard position
- Verified structural impairment
- Bear thesis materially dominates
- Implausible valuation requirements
- Material evidence contradicts the superior-growth thesis

Output:

**Decisive Rejection Reason:**

---

### 16. Final Advancement Check

Before any advancement, verify:

1. What makes the company superior rather than merely good?
2. Which two distinct verified signals demonstrate superiority?
3. What is the economic transmission mechanism of the Primary Driver?
4. Is Forward Growth already supported by evidence?
5. Is leadership company-specific rather than industry-derived?
6. What is the strongest evidence against advancement?
7. Would the company still deserve Stage 2 capacity if no prior research had been invested?
8. Which material evidence contradicts the proposed classifications, and has it actually been resolved?
9. Is Estimate Trend based on revision history or dated comparable consensus observations, or is it explicitly classified Unclear - Data Insufficient under either the narrow CONDITIONAL PASS estimate-data exception or the VERIFIED INFLECTION Section 8 limited exception?
10. If the company is loss-making, do profitability/unit economics and cash consumption support rather than contradict the classification?
11. Is Leadership supported by measurable company-specific evidence?

For VERIFIED INFLECTION, additionally verify:

12. What material operating change has already occurred in reported results?
13. What independent measurable evidence supports continuation?
14. Why have conventional EPS or consensus metrics not yet fully captured the change?
15. Is that explanation evidence-supported rather than narrative?
16. What specific Stage 2 finding would invalidate the inflection thesis?
17. Would the company still qualify under the written VERIFIED INFLECTION rules without discretionary judgment or hindsight?

If any required answer for the selected advancement pathway is materially unconvincing:

**Do not advance.**

---

### 17. Mandatory Stage 1 Handoff

**STAGE 1 HANDOFF**

Methodology Version: VC 2.5

Company:

Ticker:

Analysis Date:

Analysis Mode: LIVE / POINT-IN-TIME

Evidence Cutoff Date: N/A for LIVE / [DATE] for POINT-IN-TIME

Stage 1 Decision: PASS / VERIFIED INFLECTION / CONDITIONAL PASS / WATCH / REJECT

Market Damage Flag:

Stage 1 Evidence Confidence:

Strongest Supporting Evidence:

Strongest Contradictory Evidence:

Stage 1 Evidence Contradiction Status: RESOLVED / ACTIVE / NONE / UNCLEAR

Current Earnings:

Earnings Quality:

EPS Growth Q-2 (YoY):

EPS Growth Q-1 (YoY):

EPS Growth Latest Quarter (YoY):

EPS Growth Trend: Accelerating / Strong and Stable / Mixed / Decelerating / Distorted / Unclear

EPS Basis Used for Trend: GAAP / Adjusted / Both / N/A

EPS Distortion Note:

Forward Growth:

Next Quarter Expected EPS Growth (YoY):

Following Quarter Expected EPS Growth (YoY):

Forward EPS Momentum: Accelerating / Strong and Stable / Mixed / Decelerating / Unclear

Estimate Trend: Improving / Stable / Deteriorating / Unclear - Data Insufficient / Unclear - Conflicting

Estimate Trend Evidence Basis: Revision History / Dated Consensus Observations / Insufficient Data / Conflicting Evidence

Estimate Trend Limited Exception Used: YES / NO / N/A

Estimate Data Exception Route: CONDITIONAL PASS / VERIFIED INFLECTION / NONE / N/A

Estimate Revision Data Gap Flag: YES / NO

Missing Estimate Evidence / Data: NONE / [SPECIFY MISSING REVISION HISTORY, DATED CONSENSUS OBSERVATIONS, PERIOD, OR SOURCE LIMITATION]

Mandatory Stage 2 Estimate Validation Required: YES / NO

Required Stage 2 Estimate Resolution Action: N/A / [SPECIFY ACTION]

Loss-Making Economics Test: SATISFIED / NOT SATISFIED / N/A

Competitive Position:

Leadership:

Leadership Evidence:

Financial Strength:

Institutional Sponsorship:

Valuation:

Primary Superperformance Driver:

Driver Materiality: YES / NO / UNCLEAR

Driver Company-Specific: YES / NO / UNCLEAR

Driver Evidence-Supported: YES / NO / UNCLEAR

Driver Timing: YES / NO / UNCLEAR

Driver Validity: VALID / INVALID / UNCLEAR

Exceptionality Gate: VERIFIED / NOT VERIFIED

Verified Fundamental Inflection: VERIFIED / NOT VERIFIED / N/A

Realized Operating Inflection Evidence:

Economic Corroboration:

Independent Continuation Evidence:

Economic Transmission Mechanism:

Historical EPS / Consensus Lag Explanation:

Superior Evidence Signal 1:

Superior Evidence Signal 2:

Short Float %:

Days to Cover:

Short-Interest Three-Month Trend:

Short Thesis:

Apparent Cause of Deterioration:

Structural Impairment Identified: YES / NO / UNCLEAR / N/A

Market Damage Repair Evidence: VERIFIED / PARTIAL / NONE / UNCLEAR / N/A

Strongest Reason to Advance:

Strongest Reason NOT to Advance:

Principal Risk:

Primary Thesis Invalidation Condition:

Data Gap Flag: YES / NO

Data Gap Category: ESTIMATE REVISION HISTORY / INSTITUTIONAL FLOW / OTHER / NONE

Missing Evidence / Data: NONE / [SPECIFY]

Required Stage 2 Resolution Action: N/A / [SPECIFY]

Stage 2 Resolution Mandatory: YES / NO

Stage 2 Priority Questions:
1.
2.
3.

If VERIFIED INFLECTION:

**Inflection Thesis:**

**Stage 2 Inflection Validation Questions:**
1.
2.
3.

If Estimate Trend = Unclear - Data Insufficient:

**Mandatory Stage 2 Estimate Validation Questions:**
1. What does reliable analyst revision history show once fully researched?
2. Is consensus beginning to converge with the verified operating inflection?
3. Is any deterioration hidden by incomplete Stage 1 data?

If CONDITIONAL PASS:

**Conditional Pass Type: ESTIMATE DATA GAP / OTHER PERMITTED EVIDENCE GAP**

**Single Unresolved Qualification Issue:**

**Missing Evidence / Data:**

**Required Stage 2 Resolution Action:**

If WATCH:

**Evidence Required for Reassessment:**

If REJECT:

**Decisive Rejection Reason:**

---

### 18. Scope

Do not perform:

- Final 0-10 or 0-100 scoring
- Full institutional-flow analysis
- Full market-damage forensics
- Detailed valuation modeling
- Cross-company ranking
- Technical entry analysis
- Position sizing

These belong to later stages.

##### Methodology Consistency Rule

Apply the written Stage 1 methodology consistently across candidates.

Do not create a company-specific threshold, exception, or interpretation to obtain a preferred outcome.

If repeated testing reveals a systematic false-positive or false-negative pattern, revise the framework only through an explicit versioned methodology change and then apply the revised rule prospectively and consistently.

Do not silently repair an individual result by changing the rule during that company analysis.

---

### Final Rule

**A company must demonstrate superiority, not merely avoid weakness.**

Normal PASS requires already-strong current and forward growth evidence.

VERIFIED INFLECTION may advance a company before full conventional EPS confirmation only when a material operating transition has already occurred in reported results, actual economics corroborate it, independent evidence supports continuation, and every explicit inflection requirement is satisfied.

VERIFIED INFLECTION is not a discretionary override and cannot compensate for weak underlying operations, deteriorating or conflicting estimate trends, unresolved contradictions, unsupported leadership, or an unverified driver.

Estimate Trend = Unclear - Data Insufficient is not treated as positive evidence. It is permitted only as a narrow Stage 1 research-capacity exception: (a) through **CONDITIONAL PASS - ESTIMATE DATA GAP** when Current Earnings and Forward Growth are both Strong and the estimate-data gap is the sole unresolved issue, or (b) within VERIFIED INFLECTION when the operating inflection is already fully verified under Section 8. In both cases the missing evidence must be explicitly labeled and Stage 2 must resolve estimate direction before advancement to Stage 3.

For loss-making companies, revenue growth alone is insufficient. Improving profitability or unit economics and a non-contradictory cash-consumption trajectory must support the classification.

Strong, Leader, Emerging Leader, VALID, and VERIFIED require affirmative evidence. Absence of weakness is not evidence of superiority.

Future possibility, narrative quality, anticipated catalysts, management confidence, TAM, valuation, or short-squeeze potential without realized operating evidence are insufficient.

If verified evidence of superior growth-stock potential is not already convincing:

**Do not advance.**

## S2 audited Stage 2
### Stage 2 - Extended Review and Thesis Validation

**Revision: audited final VC 2.5 Stage 2 architecture, aligned with the final Stage 1 handoff, VERIFIED INFLECTION, evidence adjudication, point-in-time controls, and mandatory resolution of Stage 1 evidence exceptions.**

#### 1. Purpose

Stage 2 is the deep institutional research and adversarial thesis-validation stage.

Only companies receiving **PASS**, **VERIFIED INFLECTION**, or **CONDITIONAL PASS** in Stage 1 may enter Stage 2.

Stage 1 asks:

**Does current verified evidence already support a credible superior-growth thesis strong enough to justify scarce Stage 2 research capacity?**

Stage 2 asks:

**Does the Stage 1 thesis survive deeper institutional scrutiny under its applicable advancement pathway?**

Stage 2 has two valid thesis-validation pathways:

1. **Established Superior Growth** - for Stage 1 PASS or CONDITIONAL PASS candidates.
2. **Validated Superior Inflection** - only for Stage 1 VERIFIED INFLECTION candidates.

The second pathway does not weaken the first. It exists only to validate an already-realized operating inflection when conventional EPS or forward-consensus confirmation lagged at Stage 1.

Treat the Stage 1 conclusion as a hypothesis to test, not a result to defend.

The burden of proof remains with the company.

Stage 2 must validate the **same Stage 1 pathway and thesis**. It may not switch pathways merely because the original thesis weakens.

Possible outcomes:

**ADVANCE TO STAGE 3 / WATCH / REJECT**

Stage 2 does not perform final standardized scoring, cross-company ranking, or technical entry analysis.

---

#### 2. Authoritative Input

Use the **Mandatory Stage 1 Handoff** as the authoritative input.

Required fields:

Methodology Version: VC 2.5  
Company:  
Ticker:  
Analysis Date:  
Analysis Mode: LIVE / POINT-IN-TIME  
Evidence Cutoff Date: N/A for LIVE / [DATE] for POINT-IN-TIME  
Stage 1 Decision: PASS / VERIFIED INFLECTION / CONDITIONAL PASS  
Market Damage Flag:  
Stage 1 Evidence Confidence:  

Strongest Supporting Evidence:  
Strongest Contradictory Evidence:  
Stage 1 Evidence Contradiction Status: RESOLVED / ACTIVE / NONE / UNCLEAR  

Current Earnings:  
Earnings Quality:  
EPS Growth Q-2 (YoY):  
EPS Growth Q-1 (YoY):  
EPS Growth Latest Quarter (YoY):  
EPS Growth Trend: Accelerating / Strong and Stable / Mixed / Decelerating / Distorted / Unclear  
EPS Basis Used for Trend: GAAP / Adjusted / Both / N/A  
EPS Distortion Note:  

Forward Growth:  
Next Quarter Expected EPS Growth (YoY):  
Following Quarter Expected EPS Growth (YoY):  
Forward EPS Momentum: Accelerating / Strong and Stable / Mixed / Decelerating / Unclear  
Estimate Trend: Improving / Stable / Deteriorating / Unclear - Data Insufficient / Unclear - Conflicting  
Estimate Trend Evidence Basis: Revision History / Dated Consensus Observations / Insufficient Data / Conflicting Evidence  
Estimate Trend Limited Exception Used: YES / NO / N/A  
Estimate Data Exception Route: CONDITIONAL PASS / VERIFIED INFLECTION / NONE / N/A  
Estimate Revision Data Gap Flag: YES / NO  
Missing Estimate Evidence / Data: NONE / [SPECIFY]  
Mandatory Stage 2 Estimate Validation Required: YES / NO  
Required Stage 2 Estimate Resolution Action: N/A / [SPECIFY]  

Loss-Making Economics Test: SATISFIED / NOT SATISFIED / N/A  

Competitive Position:  
Leadership:  
Leadership Evidence:  
Financial Strength:  
Institutional Sponsorship:  
Valuation:  

Primary Superperformance Driver:  
Driver Materiality:  
Driver Company-Specific:  
Driver Evidence-Supported:  
Driver Timing:  
Driver Validity:  

Exceptionality Gate:  
Superior Evidence Signal 1:  
Superior Evidence Signal 2:  

Verified Fundamental Inflection: VERIFIED / NOT VERIFIED / N/A  
Realized Operating Inflection Evidence:  
Economic Corroboration:  
Independent Continuation Evidence:  
Economic Transmission Mechanism:  
Historical EPS / Consensus Lag Explanation:  

Short Float %:  
Days to Cover:  
Short-Interest Three-Month Trend:  
Short Thesis:  

Apparent Cause of Deterioration:  
Structural Impairment Identified: YES / NO / UNCLEAR / N/A  
Market Damage Repair Evidence:  

Strongest Reason to Advance:  
Strongest Reason NOT to Advance:  
Principal Risk:  
Primary Thesis Invalidation Condition:  

Data Gap Flag: YES / NO  
Data Gap Category: ESTIMATE REVISION HISTORY / INSTITUTIONAL FLOW / OTHER / NONE  
Missing Evidence / Data: NONE / [SPECIFY]  
Required Stage 2 Resolution Action: N/A / [SPECIFY]  
Stage 2 Resolution Mandatory: YES / NO  

Stage 2 Priority Questions:  

If Stage 1 was VERIFIED INFLECTION:

**Inflection Thesis:**  

**Stage 2 Inflection Validation Questions:**  

If Estimate Trend = Unclear - Data Insufficient:

**Mandatory Stage 2 Estimate Validation Questions:**  

If Stage 1 was CONDITIONAL PASS:

**Conditional Pass Type: ESTIMATE DATA GAP / OTHER PERMITTED EVIDENCE GAP**

**Single Unresolved Qualification Issue:**

**Missing Evidence / Data:**

**Required Stage 2 Resolution Action:**

Apply the **Stocks - VC 2.5 Project Instructions**, the authoritative Stage 1 Handoff, and this Stage 2 methodology as the controlling rules.

---

#### 3. Evidence Standard

Prioritize:

1. Regulatory filings and audited financial statements
2. Company earnings releases
3. Earnings-call transcripts
4. Investor presentations
5. Reliable consensus, ownership, short-interest, and market databases
6. High-quality secondary sources

Clearly distinguish:

**Reported Fact / Management Guidance / Analyst Consensus / Analyst Calculation / Interpretation**

Never fabricate unavailable information.

Missing evidence does not confirm a thesis.

If reliable evidence conflicts, report the conflict and reduce confidence rather than selecting the evidence that best supports the Stage 1 thesis.

Use enough historical context to identify direction, durability, and change.

##### Time-Slice Integrity Rule

Stage 2 inherits the Stage 1 **Analysis Mode**.

For **LIVE** analysis, Stage 2 may use the latest reliable evidence available by the Stage 2 Analysis Date.

For **POINT-IN-TIME** analysis, Stage 2 must use the same Evidence Cutoff Date carried from Stage 1.

Do not use evidence first published after the cutoff to validate a historical Stage 1 thesis.

If later evidence is discussed for retrospective framework testing, separate it explicitly from the Stage 2 point-in-time decision.

##### Classification Discipline

Assign a favorable classification only when the available Stage 2 evidence affirmatively supports it.

If evidence supports only a lower classification, use the lower classification.

If evidence is materially incomplete or conflicting, use **Unclear / Unresolved**.

Absence of contradictory evidence is not confirmation.

##### Evidence Adjudication Rule

For every material core conclusion, Stage 2 must identify:

- the strongest supporting evidence;
- the strongest contradictory evidence;
- whether the contradiction is **RESOLVED / ACTIVE / NONE / UNRESOLVED**.

A favorable classification cannot survive an active material contradiction merely because several other factors are strong.

Stage 2 must resolve evidence conflicts more deeply than Stage 1. If a material contradiction remains unresolved after reasonable Stage 2 research, do not ADVANCE.

Assign:

**Stage 2 Evidence Contradiction Status: RESOLVED / ACTIVE / NONE / UNRESOLVED**

For ADVANCE:

**Stage 2 Evidence Contradiction Status must be RESOLVED or NONE.**

##### Pathway Discipline

The applicable Stage 2 pathway is determined by the Stage 1 Decision:

- Stage 1 PASS or CONDITIONAL PASS -> **Established Superior Growth**
- Stage 1 VERIFIED INFLECTION -> **Validated Superior Inflection**

A CONDITIONAL PASS caused by **Estimate Trend = Unclear - Data Insufficient** remains an Established Superior Growth case because Current Earnings and Forward Growth already met the normal Strong thresholds. Missing estimate data is not an inflection thesis.

Do not switch from Established Superior Growth to Validated Superior Inflection inside Stage 2 to rescue a weakened thesis.

If a materially different qualifying thesis emerges, return the company to Stage 1 for reassessment.

---

#### 4. Research Stop Rule

Stage 2 is not required to continue nonessential research once a decisive negative outcome is established.

Stop nonessential research when verified evidence establishes any of the following:

- a Hard Exclusion
- an INVALIDATED Primary Superperformance Driver
- structural competitive deterioration incompatible with the thesis
- unacceptable financial or governance risk
- a thesis-breaking contradiction
- another condition that necessarily requires REJECT

Do not continue searching for compensating positive evidence after the outcome is already determined.

Complete only the minimum evidence needed to document the decision and Stage 2 handoff.

---

#### 5. Core Thesis Validation Matrix

Begin Stage 2 by testing the assumptions that justified Stage 1 advancement.

For each core item record:

1. **Stage 1 Classification**
2. **Stage 2 Validated Classification**
3. **Change vs Stage 1**
4. **Strongest Supporting Evidence**
5. **Strongest Contradictory Evidence / Contradiction Status**

These are separate concepts.

Use only the following change classifications:

**STRENGTHENED / CONFIRMED / WEAKENED / CONTRADICTED / UNRESOLVED**

Do not use **UNCHANGED**.

| Core Stage 1 Requirement | Stage 1 Classification | Stage 2 Validated Classification | Change vs Stage 1 | Key Evidence |
|---|---|---|---|---|
| Current Earnings | | | | |
| Earnings Quality | | | | |
| EPS Growth Trend | | | | |
| Forward Growth | | | | |
| Forward EPS Momentum | | | | |
| Estimate Trend | | | | |
| Loss-Making Economics Test | | | | |
| Competitive Position | | | | |
| Leadership | | | | |
| Financial Strength | | | | |
| Primary Superperformance Driver | | | | |
| Exceptionality | | | | |
| Institutional Sponsorship | | | | |
| Principal Risk | | | | |
| Verified Fundamental Inflection, if applicable | | | | |
| Realized Operating Inflection, if applicable | | | | |
| Economic Corroboration, if applicable | | | | |
| Independent Continuation Evidence, if applicable | | | | |
| Historical EPS / Consensus Lag Explanation, if applicable | | | | |
| Conditional-Pass Issue, if applicable | | | | |

##### Core-Threshold Preservation Rule

ADVANCE requires the validated Stage 2 evidence to satisfy the thresholds of the **applicable Stage 1 pathway**.

For **Established Superior Growth**, the normal Stage 1 superiority thresholds remain controlling.

For **Validated Superior Inflection**, Stage 2 must validate the inflection pathway itself. Current Earnings and Forward Growth do not have to become Strong merely to advance, but they must remain at least Adequate and every dedicated inflection-validation requirement in Section 11 must be satisfied.

A **WEAKENED** assumption may still advance only when its validated current classification remains above the threshold required by the applicable pathway.

A core assumption classified **CONTRADICTED** or **UNRESOLVED** cannot advance.

##### Route-Preservation Rule

A company may use the **Validated Superior Inflection** advancement route only when:

**Stage 1 Decision = VERIFIED INFLECTION**

A Stage 1 PASS or CONDITIONAL PASS candidate whose normal thesis weakens may not switch to the inflection route inside Stage 2.

If a new inflection thesis appears potentially qualifying, return the company to Stage 1 for reassessment.

##### No Replacement-Thesis Rule

Stage 2 must validate the Stage 1 thesis.

It must not invent a materially different replacement thesis merely to preserve advancement.

If a core Stage 1 thesis is contradicted and a materially different thesis emerges:

**Do not rebuild the case inside Stage 2.**

Return the company for Stage 1 reassessment if the new thesis appears potentially qualifying.

Operationally record:

**Stage 2 Decision = WATCH - STAGE 1 REASSESSMENT REQUIRED**

and state the new thesis that must be reassessed.

Otherwise assign WATCH or REJECT according to the evidence.

---

#### 6. Earnings Quality, Trend, and Sustainability

Analyze enough quarterly and annual history to determine the underlying economics rather than relying on headline growth.

Evaluate where relevant:

- revenue and organic growth
- EPS and operating-income growth
- gross and operating margins
- operating cash flow and free cash flow
- cash conversion
- working-capital effects
- share-count development
- stock-based compensation
- acquisition contribution
- restructuring and recurring adjustments
- GAAP versus adjusted earnings
- other material one-time effects

Assign:

**Revenue Trend: Accelerating / Strong and Stable / Decelerating / Weak / Volatile**

##### EPS Acceleration Validation

Recalculate and verify the year-over-year EPS growth sequence used in Stage 1 for the latest three reported quarters:

- Q-2 YoY EPS growth
- Q-1 YoY EPS growth
- Latest-quarter YoY EPS growth

Use the comparable year-over-year growth rate for each quarter. Do not infer acceleration merely from rising absolute EPS or from sequential quarter-over-quarter EPS growth.

The latest one to two reported quarters carry the greatest weight. Earlier quarters may be used as additional context where needed, but they must not substitute for the recent trajectory.

Assign:

**Validated EPS Growth Trend: Accelerating / Strong and Stable / Mixed / Decelerating / Distorted / Unclear**

Definitions:

- **Accelerating:** the comparable YoY EPS growth rate is increasing across the recent quarterly sequence, with the most recent quarters confirming the improvement.
- **Strong and Stable:** YoY EPS growth remains clearly strong without material deceleration.
- **Mixed:** the recent quarterly growth sequence is positive or potentially strong but inconsistent.
- **Decelerating:** the comparable YoY EPS growth rate is materially declining across the recent quarterly sequence.
- **Distorted:** the GAAP comparison is materially affected by acquisitions, restructuring, tax effects, unusual gains or losses, near-zero prior-period EPS, easy comparisons, share-count effects, or other identified effects that make the percentage growth rate unreliable.
- **Unclear:** reliable comparable quarterly EPS evidence is insufficient.

Show and validate GAAP EPS growth whenever reliable data are available. If GAAP EPS is materially distorted, adjusted or core EPS may be used to assess the underlying economic trend only when the adjustment is clearly identified, economically justified, and reliably reconciled. Do not silently replace GAAP EPS with adjusted EPS.

If EPS is not economically meaningful because of losses, near-zero comparison periods, or other severe denominator distortion, do not treat percentage EPS acceleration as positive evidence. Use the broader operating-earnings evidence and classify the Validated EPS Growth Trend as Distorted or Unclear as appropriate.

Determine whether revenue, margins, operating income, or other relevant operating evidence confirms the EPS trajectory. EPS acceleration without supporting business economics requires additional scrutiny.

Annual EPS growth is secondary context for this test. It does not determine the Validated Current Earnings classification and must not substitute for the recent quarterly earnings trajectory.

**Margin Trend: Expanding / Stable / Contracting / Volatile**

Acceleration requires the comparable growth rate itself to increase.

##### Validated Current Earnings

Using the full earnings evidence above, assign:

**Validated Current Earnings: Strong / Adequate / Weak / Unclear**

Current Earnings = Strong cannot be based on revenue growth alone.

For **Validated Current Earnings = Strong**, recent earnings performance should normally be clearly strong and the Validated EPS Growth Trend should be **Accelerating** or **Strong and Stable**, with revenue, margin, or operating-performance evidence providing confirmation.

A materially **Decelerating** Validated EPS Growth Trend normally prevents Current Earnings from being classified Strong unless the deceleration is demonstrably caused by a verified comparison distortion and the normalized underlying earnings trend remains clearly strong.

Profitability, margin direction, earnings quality, and cash-generation economics must be considered where material.

For a materially loss-making company, explicitly assess:

- operating-loss trajectory
- gross-margin and contribution-margin direction where available
- adjusted and GAAP loss trajectory
- operating cash burn and free-cash-flow burn
- dilution or financing dependency
- evidence that unit economics or operating leverage are improving

Rapid revenue growth alone does not establish Strong Current Earnings.

##### Validated Loss-Making Economics Test

If the company remains meaningfully loss-making, assign:

**Validated Loss-Making Economics Test: SATISFIED / NOT SATISFIED / N/A**

SATISFIED requires affirmative evidence that:

- operating profitability, contribution economics, or unit economics are improving;
- the loss trajectory is improving or the remaining losses are economically coherent with the validated growth investment;
- cash consumption is improving or does not materially contradict the claimed operating inflection;
- financing dependency or dilution does not undermine the per-share thesis.

If cash burn is materially worsening, the test is normally NOT SATISFIED unless the deterioration is clearly attributable to a verified temporary working-capital effect or a defined growth investment whose economics are already demonstrated.

For the **Validated Superior Inflection** pathway, NOT SATISFIED prohibits ADVANCE.

##### Earnings Quality

Determine whether reported earnings reasonably represent underlying economic earnings.

Assess:

- cash backing
- GAAP versus adjusted divergence
- recurring exclusions
- stock-based compensation
- working-capital dependence
- acquisition effects
- restructuring adjustments
- dilution
- other material distortions

Assign:

**Earnings Quality: High / Moderate / Low / Unacceptable**

##### Earnings Sustainability

Evaluate relevant leading indicators such as:

- backlog
- bookings
- remaining performance obligations
- recurring revenue
- retention
- pricing
- volumes
- capacity
- customer concentration
- product cycle
- industry cycle
- competitive response
- cost structure

Assign:

**Earnings Sustainability: Strong / Moderate / Weak / Unclear**

Separate temporary earnings strength from durable earnings power.

---

#### 7. Financial Strength and Forward Expectations

##### Financial Strength

Evaluate:

- liquidity
- debt and leverage
- debt maturity and interest burden where material
- free-cash-flow generation
- capital intensity
- financing dependency
- dilution and repurchases
- balance-sheet resilience

Assign:

**Financial Strength: Strong / Adequate / Weak / Unacceptable**

##### Forward Expectations

Evaluate:

- current-quarter revenue and EPS consensus
- next-quarter revenue and EPS consensus
- current-year expectations
- next-year expectations
- direction and magnitude of revisions
- estimate dispersion where material
- management guidance
- material changes to previously communicated medium- or long-term targets
- relevant leading indicators

##### Forward EPS Momentum Validation

Where reliable consensus is available, calculate and verify expected year-over-year EPS growth for the next one to two reportable quarters:

- Next-quarter expected YoY EPS growth
- Following-quarter expected YoY EPS growth

Use these quarterly expectations as the primary forward EPS-momentum evidence. Current- and next-year EPS expectations remain relevant context but must not substitute for weak or deteriorating near-term quarterly EPS momentum.

Assign:

**Validated Forward EPS Momentum: Accelerating / Strong and Stable / Mixed / Decelerating / Unclear**

Forward EPS Momentum and Estimate Trend are separate concepts. Forward EPS Momentum measures the expected quarterly EPS growth trajectory. Estimate Trend measures whether analyst revenue or EPS estimates are being revised upward, remaining stable, or being revised downward.

Assign:

**Validated Forward Growth: Strong / Adequate / Weak / Unclear**

Assign:

**Estimate Trend: Materially Improving / Improving / Stable / Deteriorating / Materially Deteriorating / Unclear - Data Insufficient / Unclear - Conflicting**

##### Estimate Trend Validation

Stage 2 must establish estimate direction using:

- reliable analyst-revision history; or
- multiple dated, comparable consensus observations sufficient to establish direction.

Do not infer **Stable** merely because no deterioration was found.

A single current consensus snapshot cannot establish Stable or Improving.

If Stage 1 used **Estimate Trend = Unclear - Data Insufficient** through either **CONDITIONAL PASS - ESTIMATE DATA GAP** or the VERIFIED INFLECTION limited exception, Stage 2 must explicitly answer the mandatory estimate-validation questions from the Stage 1 Handoff and document the missing Stage 1 evidence that has now been obtained or remains unavailable.

For a Stage 1 CONDITIONAL PASS based solely on an estimate-data gap, Stage 2 must validate the company through **Established Superior Growth**. It must not convert the missing-data case into the Validated Superior Inflection route.

For ADVANCE under either pathway, Stage 2 must resolve estimate direction to:

**Materially Improving / Improving / Stable**

**Deteriorating / Materially Deteriorating / Unclear - Conflicting / Unclear - Data Insufficient** prohibits ADVANCE.

Stage 1's data-insufficiency exception does not carry into Stage 3.

##### Guidance Credibility

Compare prior guidance with subsequent outcomes where sufficient history exists.

Assign:

**Guidance Credibility: High / Moderate / Low / Unclear**

Withdrawal, repeated misses, or material reductions of prior targets must be explicitly reported.

##### Validated Forward Growth Pathway Rule

For **Established Superior Growth**:

**Validated Forward Growth = Strong** is required for ADVANCE.

For **Validated Superior Inflection**:

**Validated Forward Growth = Strong or Adequate** may qualify only when:

- the inflection-validation requirements in Section 11 are fully satisfied;
- the forward profitability or unit-economic trajectory is not deteriorating;
- Estimate Trend has been resolved to Materially Improving, Improving, or Stable;
- independent continuation evidence remains confirmed.

Forward Growth = Weak or Unclear prohibits ADVANCE under either pathway.

---

#### 8. Competitive Position and Leadership

Evaluate:

- market-share position and direction
- pricing power
- product differentiation
- customer retention and switching costs
- scale or cost advantages
- distribution advantages
- relevant intellectual-property or regulatory barriers
- competitive responses
- new entrants and substitution risk
- technological or business-model disruption

Determine whether superior growth is primarily company-specific or merely industry-wide.

Assign:

**Validated Competitive Position: Strong / Adequate / Weak / Unclear**

Assign:

**Competitive Advantage: Strengthening / Durable / Adequate / Unproven / Deteriorating**

Assign:

**Leadership: Established Leader / Emerging Leader / Competitive but Not Leading / Laggard / Unclear**

Leadership must be supported by evidence such as category leadership, market share, share gains, superior economics, product leadership, or another relevant competitive measure.

Brand recognition, company size, industry exposure, or rapid growth alone are insufficient.

---

#### 9. Primary Superperformance Driver Validation

Re-test the exact Stage 1 Primary Superperformance Driver.

Do not substitute a different driver merely because the original one weakens.

Determine:

**Verified Evidence:** What demonstrates that the driver exists?

**Economic Transmission:** How can it materially affect revenue, EPS, margins, cash flow, or market share?

**Materiality:** YES / NO / UNCLEAR

**Company-Specific:** YES / NO / UNCLEAR

**Timing:** Can meaningful impact occur within approximately 6 to 18 months? YES / NO / UNCLEAR

**Expectations:** Underappreciated / Partially Reflected / Largely Reflected / Unclear

**Dependencies:** What must occur for the driver to succeed?

**Failure Evidence:** What observable development would show that it is failing?

Assign:

**Driver Verdict: STRENGTHENED / CONFIRMED / PARTIALLY CONFIRMED / WEAKENED / INVALIDATED**

Assign:

**Overall Growth Driver Strength: Strong / Adequate / Weak / Unclear**

##### Dependency Concentration

Determine whether the superior-growth thesis depends almost entirely on one uncertain event or mechanism.

Assign:

**Driver Dependency: Diversified Support / Concentrated but Verified / Concentrated and Fragile**

A concentrated thesis is not automatically disqualifying.

**Concentrated and Fragile prohibits ADVANCE.**

ADVANCE requires:

**Driver Verdict = STRENGTHENED or CONFIRMED**

and

**Overall Growth Driver Strength = Strong**

---

#### 10. Exceptionality Revalidation

Stage 1 required at least two distinct Superior Evidence Signals.

Stage 2 must re-test them using deeper evidence.

Do not search for additional signals merely to replace a failed Stage 1 signal unless the additional signal is a direct clarification of the same Stage 1 thesis.

If a materially new source of exceptionality emerges, return the thesis to Stage 1 rather than silently rebuilding it here.

For each Stage 1 signal record:

**Superior Evidence Signal 1:**  
**Stage 2 Status: CONFIRMED / WEAKENED / CONTRADICTED / UNRESOLVED**  
**Key Evidence:**  

**Superior Evidence Signal 2:**  
**Stage 2 Status: CONFIRMED / WEAKENED / CONTRADICTED / UNRESOLVED**  
**Key Evidence:**  

Optional additional Stage 1 signal:

**Superior Evidence Signal 3:**  
**Stage 2 Status: CONFIRMED / WEAKENED / CONTRADICTED / UNRESOLVED**  
**Key Evidence:**  

##### Distinctness Test

Determine whether the surviving Superior Evidence Signals represent genuinely distinct evidence rather than multiple outputs of the same underlying economic event.

Assign:

**Distinctness Check: PASS / FAIL**

One product launch causing revenue growth, backlog growth, and estimate revisions does not automatically create three independent superiority signals.

If Stage 1 used verified EPS acceleration as **Exceptional current earnings performance**, Stage 2 must confirm that the latest-quarter earnings growth remains clearly strong, that the acceleration survives distortion analysis, and that revenue, margin, or operating-performance evidence supports the signal.

Do not count the same EPS acceleration twice merely by labeling it both exceptional current earnings performance and a material earnings inflection unless the two signals arise from economically distinct developments.

Institutional accumulation cannot be the only source of exceptionality.

Large TAM, management optimism, industry strength, valuation, and squeeze potential do not qualify as Superior Evidence Signals.

##### Exceptionality Validation

Assign:

**Exceptionality Validation: CONFIRMED / NOT CONFIRMED**

CONFIRMED requires:

1. At least two distinct Superior Evidence Signals remain **CONFIRMED**.
2. Distinctness Check = PASS.
3. At least one confirmed signal concerns current or forward fundamental improvement.
4. The evidence remains material enough to distinguish the company from a merely good company.

If fewer than two qualifying signals survive:

**Do not ADVANCE.**

---

#### 11. Fundamental Inflection Validation

Perform this section only when:

**Stage 1 Decision = VERIFIED INFLECTION**

Otherwise record:

**Validated Fundamental Inflection: N/A**

Stage 2 must test the exact inflection thesis carried forward from Stage 1.

The purpose is not to prove that the company has already become a normal PASS company.

The purpose is to determine whether the reported operating transition that justified scarce Stage 2 research capacity is economically real, durable, scalable, and likely to convert into stronger per-share economics.

##### A. Realized Operating Inflection

Re-test the reported operating change after normalization for:

- one-time accounting effects
- acquisition contribution
- restructuring
- comparison effects
- temporary working-capital effects
- temporary industry or commodity effects
- mix shifts
- other identified distortions

Assign:

**Realized Operating Inflection Validation: CONFIRMED / NOT CONFIRMED / UNRESOLVED**

CONFIRMED requires that a material company-specific operating improvement remains after reasonable normalization.

##### B. Economic Corroboration

Determine whether additional reported economics support the inflection.

Relevant evidence may include:

- revenue reacceleration
- gross or operating margin improvement
- operating-income improvement
- contribution-margin improvement
- unit-economic improvement
- cash-generation improvement
- utilization or monetization improvement
- another economically relevant operating measure

Assign:

**Economic Corroboration Validation: CONFIRMED / NOT CONFIRMED / UNRESOLVED**

Demand evidence alone is not sufficient.

##### C. Independent Continuation Evidence

Re-test the Stage 1 continuation evidence.

Examples may include:

- backlog or bookings
- orders
- presales
- customer additions or retention
- pricing realization
- capacity utilization
- contract wins
- another measurable forward indicator

Assign:

**Independent Continuation Evidence: CONFIRMED / WEAKENED / CONTRADICTED / UNRESOLVED**

Assign:

**Evidence Independence Check: PASS / FAIL**

The continuation evidence must remain genuinely distinct from the realized operating datapoint.

##### D. Conventional-Earnings Lag Validation

Test the Stage 1 explanation for why conventional EPS or consensus evidence lagged the operating inflection.

Evaluate whether the lag is genuinely attributable to an identified and evidence-supported factor such as:

- accounting distortion
- restructuring or transition effects
- a defined investment phase
- comparison effects
- timing between operating improvement and consolidated EPS
- a business-model transition

Assign:

**Historical EPS / Consensus Lag Explanation: VALIDATED / NOT VALIDATED / UNRESOLVED**

Poor execution, persistent unexplained losses, or structural deterioration cannot be re-labeled as lag.

##### E. Durability and Scalability

Determine whether the inflection is likely to persist long enough and at sufficient scale to materially affect revenue, margins, EPS, free cash flow, or market share within the relevant horizon.

Evaluate:

- repeatability of the operating improvement
- scalability of the economics
- capacity and supply constraints
- customer or event concentration
- competitive response
- dependence on one temporary catalyst
- evidence of repeat purchases, recurring demand, or follow-on demand where relevant
- path from operating improvement to consolidated per-share economics

Assign:

**Inflection Durability & Scalability: CONFIRMED / PARTIALLY CONFIRMED / NOT CONFIRMED / UNRESOLVED**

##### F. Inflection Pathway Verdict

Assign:

**Validated Fundamental Inflection: CONFIRMED / NOT CONFIRMED**

CONFIRMED requires ALL:

1. Realized Operating Inflection Validation = CONFIRMED.
2. Economic Corroboration Validation = CONFIRMED.
3. Independent Continuation Evidence = CONFIRMED.
4. Evidence Independence Check = PASS.
5. Historical EPS / Consensus Lag Explanation = VALIDATED.
6. Inflection Durability & Scalability = CONFIRMED.
7. Validated Loss-Making Economics Test = SATISFIED or N/A.
8. Estimate Trend = Materially Improving / Improving / Stable.
9. Validated Current Earnings = Strong or Adequate.
10. Validated Forward Growth = Strong or Adequate.
11. Earnings Quality = High or Moderate.
12. Earnings Sustainability = Strong or Moderate.
13. Driver Verdict = STRENGTHENED or CONFIRMED.
14. Exceptionality Validation = CONFIRMED.
15. No active material contradiction invalidates the inflection thesis.

All requirements are conjunctive.

If the inflection remains plausible but one or more requirements are not yet confirmed:

**WATCH**

If deeper evidence contradicts the central operating inflection or demonstrates that it is primarily accounting-created, one-time, structurally unsustainable, or based on poor economics:

**REJECT**

The Stage 1 estimate-data exception must be resolved here. It cannot survive as Unclear into Stage 3.

---

#### 12. Management and Governance

Evaluate:

- execution history
- strategic consistency
- capital allocation
- acquisition discipline
- organic investment
- share issuance and repurchases
- debt management
- insider alignment
- governance
- compensation incentives where material
- transparency and communication quality

Separate management communication from actual execution.

Assign:

**Management & Governance: Strong / Adequate / Weak / Unacceptable**

---

#### 13. Institutional Sponsorship and Flow

This section must distinguish **ownership level** from **institutional flow**.

Report where reliable:

**Institutional Ownership %**  
**Absolute Institutional Shares Held - Latest Comparable Period**  
**Absolute Institutional Shares Held - Prior Comparable Period**  
**Absolute Change**  
**Major Holder Increases**  
**Major Holder Reductions / Exits**  
**New Material Positions**  
**Share Count Change**  
**Repurchases / Issuance / Dilution**  
**Insider Ownership %**  
**Meaningful Insider Purchase within Previous 8 Months: YES / NO / UNCLEAR**

State material reporting-period or ownership-data lag limitations.

##### Share-Count Rule

If shares outstanding changed materially, institutional ownership percentages must not be used alone to infer accumulation or distribution.

Use absolute institutional holdings and major-holder changes as the primary evidence.

##### Institutional Flow Classification

Assign exactly one:

**CONSTRUCTIVE** - verified evidence of meaningful net accumulation.

**NEUTRAL** - no meaningful directional change.

**MIXED** - material buying and selling coexist without a reliable directional conclusion.

**DISTRIBUTION** - meaningful reductions or exits outweigh constructive evidence.

**UNCLEAR** - evidence is insufficient or materially conflicting.

Then assign:

**Institutional Sponsorship: Strong / Adequate / Weak / Unclear**

Rules:

- Strong requires CONSTRUCTIVE flow.
- NEUTRAL / MIXED / UNCLEAR cannot be Strong.
- DISTRIBUTION cannot be Strong and normally supports Weak sponsorship unless compelling contrary evidence exists.
- High institutional ownership alone is not evidence of accumulation.
- Ownership percentage alone cannot establish constructive flow.

Stage 2 must resolve a Stage 1 CONDITIONAL PASS based on unclear sponsorship before ADVANCE.

For every ADVANCE pathway, Institutional Sponsorship must validate as Strong or Adequate.

---

#### 14. Short Interest

Report:

**Short Float %**  
**Days to Cover**  
**Three-Month Trend**

Short float above **20%** must be explicitly flagged as a major risk.

Assign separately:

**Short Thesis Strength: Strong / Moderate / Weak / Unclear**

**Squeeze Potential: High / Moderate / Low / Unclear**

Explain the principal fundamental basis of the short thesis.

Short interest is risk information, not automatic bullish evidence.

Do not treat squeeze potential as company quality.

Squeeze potential cannot neutralize a credible fundamental bear thesis.

A Strong short thesis does not mechanically force rejection, but it must be reconciled in the Adversarial Thesis Test and may constitute a thesis-breaking risk.

---

#### 15. Valuation and Embedded Expectations

Use valuation measures appropriate to the business.

Do not force unsuitable metrics.

Consider where relevant:

- P/E and forward P/E
- EV/EBITDA or EV/EBIT
- EV/Sales or price/sales
- price/FCF and FCF yield
- PEG
- historical valuation
- peer valuation

Determine:

1. What growth appears embedded?
2. What margin expansion or operating leverage appears required?
3. How much execution is priced in?
4. Does upside depend materially on multiple expansion?
5. What happens if growth falls toward or below consensus?
6. Is there sufficient room for positive fundamental surprise?

Assign:

**Valuation: Attractive / Reasonable / Demanding / Extreme / Unclear**

**Embedded Expectations: Low / Moderate / High / Very High / Unclear**

Cheap valuation is not evidence that a deteriorating thesis has repaired.

Premium valuation alone does not prohibit advancement.

Valuation prevents ADVANCE when the required execution appears economically implausible or when the fundamental thesis offers insufficient room for positive surprise relative to embedded expectations.

---

#### 16. Market Contradiction Audit

Perform this section when:

**Market Damage Flag = YES**

or Stage 2 discovers another material contradiction between market deterioration and the apparent fundamental thesis.

This is a fundamental diagnostic.

It is not technical-entry analysis.

Identify the principal cause or causes of deterioration using verified evidence where available:

- revenue or earnings deterioration
- estimate or guidance deterioration
- structural competitive or technological disruption
- management or execution failure
- institutional distribution
- valuation compression
- industry or macro deterioration
- temporary company-specific event
- another verified cause
- unresolved

For each material cause report:

| Cause | Evidence | Still Active? | Thesis Effect |
|---|---|---|---|
| | | YES / PARTLY / NO / UNCLEAR | |

Examine major earnings-related repricings and changes in longer-term expectations where relevant.

Assign:

**Market Contradiction Resolution: N/A / RESOLVED / PARTIALLY RESOLVED / UNRESOLVED**

Definitions:

**RESOLVED** - the principal causes are identified and current evidence demonstrates that they no longer materially impair the validated thesis or are adequately incorporated into it.

**PARTIALLY RESOLVED** - the causes are substantially understood, but one or more material factors remain active or uncertain.

**UNRESOLVED** - the deterioration cannot be adequately reconciled with the positive thesis or a major cause remains insufficiently understood.

##### Gate

**PARTIALLY RESOLVED or UNRESOLVED prohibits ADVANCE TO STAGE 3.**

Use WATCH if repair remains plausible.

Use REJECT if the contradiction reveals structural impairment incompatible with the investment thesis.

The drawdown itself is never the reason for rejection.

---

#### 17. Adversarial Thesis Test

Identify the strongest material catalysts and risks.

Do not dilute major evidence with numerous minor points.

##### Bull Thesis

State the strongest evidence-supported case for:

- what remains exceptional after deep research
- why superior growth can persist
- why the company can outperform competitors
- why the opportunity exists within the relevant horizon
- how the thesis translates into per-share economics

##### Bear Thesis

State the strongest evidence-supported competing hypothesis:

- which Stage 1 core assumption is most likely to be wrong
- what may be structurally wrong
- what expectations may still be excessive
- what could cause earnings or valuation compression
- what evidence could invalidate the driver or exceptionality

Assign:

**Net Evidence: Bull Clearly Stronger / Bull Moderately Stronger / Balanced / Bear Moderately Stronger / Bear Clearly Stronger**

Reassess:

**Primary Thesis Invalidation Condition**

The invalidation condition must remain specific, observable, and fundamentally relevant.

Identify up to three observable leading indicators that could warn of deterioration before full invalidation.

---

#### 18. Thesis Change and Evidence Confidence

Relative to Stage 1 assign:

**Thesis Change: Materially Strengthened / Strengthened / Confirmed / Weakened / Materially Weakened / Invalidated**

Do not use **Unchanged**. Use **Confirmed** when deep research validates the Stage 1 thesis without a material directional change.

State the principal evidence responsible.

Assign:

**Evidence Confidence: High / Moderate / Low / Insufficient**

Consider:

- source quality
- source completeness
- source recency
- internal consistency
- forecast uncertainty
- contradictory evidence
- ownership-data reliability
- ability to validate the driver
- ability to validate exceptionality
- ability to establish forward expectations

ADVANCE requires:

**Evidence Confidence = Moderate or High**

---

#### 19. Advancement Gate

Assign exactly one:

**ADVANCE TO STAGE 3 / WATCH / REJECT**

Before evaluating positive evidence, apply the disqualification-first rule.

##### Disqualification-First Rule

The following prohibit ADVANCE regardless of other strengths:

- a Hard Exclusion
- Evidence Confidence below Moderate
- Earnings Quality below Moderate
- Financial Strength = Weak or Unacceptable
- Validated Competitive Position below Strong
- Leadership below Established Leader or Emerging Leader
- Driver Verdict below CONFIRMED
- Overall Growth Driver Strength below Strong
- Driver Dependency = Concentrated and Fragile
- Exceptionality Validation = NOT CONFIRMED
- Institutional Sponsorship below Adequate
- Management & Governance below Adequate
- an active Thesis-Breaking Risk
- Net Evidence = Balanced or bear-dominant
- Market Contradiction Resolution other than N/A or RESOLVED
- economically implausible valuation requirements
- a core Stage 1 assumption that remains CONTRADICTED or UNRESOLVED
- Stage 2 Evidence Contradiction Status = ACTIVE or UNRESOLVED
- Estimate Trend = Deteriorating / Materially Deteriorating / Unclear - Conflicting / Unclear - Data Insufficient

Do not search for compensating strengths after a required gate fails.

ADVANCE may occur through exactly one of the following routes.

---

##### Route A - Established Superior Growth

Applicable only when:

**Stage 1 Decision = PASS or CONDITIONAL PASS**

ADVANCE requires ALL:

1. No disqualifier above is present.
2. Evidence Confidence = Moderate or High.
3. Validated Current Earnings = Strong.
4. Earnings Quality = High or Moderate.
5. Earnings Sustainability = Strong or Moderate.
6. Validated Forward Growth = Strong.
7. Estimate Trend = Materially Improving or Improving, or Stable only when forward growth remains clearly strong and leading indicators show no material deterioration.
8. Validated Competitive Position = Strong.
9. Leadership = Established Leader or Emerging Leader.
10. Financial Strength = Strong or Adequate.
11. Driver Verdict = STRENGTHENED or CONFIRMED.
12. Overall Growth Driver Strength = Strong.
13. Driver Dependency is not Concentrated and Fragile.
14. Exceptionality Validation = CONFIRMED.
15. At least two distinct Superior Evidence Signals remain CONFIRMED.
16. Institutional Sponsorship = Strong or Adequate.
17. Management & Governance = Strong or Adequate.
18. No core Stage 1 assumption is CONTRADICTED or UNRESOLVED.
19. A WEAKENED core assumption remains above the normal Stage 1 absolute threshold.
20. No active Thesis-Breaking Risk exists.
21. Net Evidence = Bull Clearly Stronger or Bull Moderately Stronger.
22. Market Contradiction Resolution = N/A or RESOLVED.
23. Any Stage 1 CONDITIONAL PASS issue has been satisfactorily resolved.
24. Valuation and embedded expectations do not require economically implausible execution and do not eliminate meaningful room for positive fundamental surprise.
25. Material supporting and contradictory evidence has been adjudicated with no unresolved contradiction incompatible with advancement.

All requirements are conjunctive.

---

##### Route B - Validated Superior Inflection

Applicable only when:

**Stage 1 Decision = VERIFIED INFLECTION**

A Stage 1 PASS or CONDITIONAL PASS candidate cannot switch to this route inside Stage 2.

ADVANCE requires ALL:

1. No disqualifier above is present.
2. Evidence Confidence = Moderate or High.
3. Validated Fundamental Inflection = CONFIRMED.
4. Realized Operating Inflection Validation = CONFIRMED.
5. Economic Corroboration Validation = CONFIRMED.
6. Independent Continuation Evidence = CONFIRMED.
7. Evidence Independence Check = PASS.
8. Historical EPS / Consensus Lag Explanation = VALIDATED.
9. Inflection Durability & Scalability = CONFIRMED.
10. Validated Current Earnings = Strong or Adequate.
11. Earnings Quality = High or Moderate.
12. Earnings Sustainability = Strong or Moderate.
13. Validated Forward Growth = Strong or Adequate.
14. Estimate Trend = Materially Improving / Improving / Stable.
15. Any Stage 1 Estimate Trend limited exception has been fully resolved.
16. Validated Loss-Making Economics Test = SATISFIED or N/A.
17. Validated Competitive Position = Strong.
18. Leadership = Established Leader or Emerging Leader.
19. Financial Strength = Strong or Adequate.
20. Driver Verdict = STRENGTHENED or CONFIRMED.
21. Overall Growth Driver Strength = Strong.
22. Driver Dependency is not Concentrated and Fragile.
23. Exceptionality Validation = CONFIRMED.
24. At least two distinct Superior Evidence Signals remain CONFIRMED.
25. Institutional Sponsorship = Strong or Adequate.
26. Management & Governance = Strong or Adequate.
27. No core Stage 1 inflection assumption is CONTRADICTED or UNRESOLVED.
28. A WEAKENED assumption remains above the minimum threshold of the inflection pathway.
29. No active Thesis-Breaking Risk exists.
30. Net Evidence = Bull Clearly Stronger or Bull Moderately Stronger.
31. Market Contradiction Resolution = N/A or RESOLVED.
32. Valuation and embedded expectations do not require economically implausible execution and do not eliminate meaningful room for positive fundamental surprise.
33. Material supporting and contradictory evidence has been adjudicated with no unresolved contradiction incompatible with advancement.

All requirements are conjunctive.

Route B does **not** require Current Earnings or Forward Growth to be Strong merely to advance.

It does require the operating inflection itself to be deeply validated.

Stage 3 receives the validated evidence and applies its own standardized scoring and qualification floors without a special scoring exemption.

---

#### WATCH

Use WATCH when the applicable thesis remains plausible but one or more ADVANCE requirements are not currently satisfied and improvement remains realistically verifiable.

Typical reasons include:

- an Established Superior Growth candidate no longer validates Current Earnings as Strong
- an Established Superior Growth candidate no longer validates Forward Growth as Strong
- a VERIFIED INFLECTION candidate retains Current Earnings or Forward Growth at Adequate but the dedicated inflection validation is incomplete
- Realized Operating Inflection or Economic Corroboration remains unresolved
- Independent Continuation Evidence is weakened or unresolved
- Inflection Durability & Scalability is only Partially Confirmed
- the Stage 1 Estimate Trend data exception cannot yet be resolved
- Estimate Trend remains Unclear - Data Insufficient
- Competitive Position is only Adequate
- Leadership is not established
- a Superior Evidence Signal is weakened and Exceptionality cannot yet be reconfirmed
- Earnings Sustainability is Weak or Unclear
- Institutional Sponsorship is Weak or Unclear
- Market Contradiction is only Partially Resolved
- valuation requires unusually strong execution but is not clearly thesis-breaking
- a core assumption is WEAKENED below the applicable pathway threshold
- Evidence Confidence is Low

WATCH does not proceed to Stage 3.

State:

**Evidence Required for Reconsideration:**

The required evidence must be concrete and observable.

---

#### REJECT

Use REJECT when deeper evidence materially invalidates the applicable Stage 1 thesis.

Typical reasons include:

- Hard Exclusion
- INVALIDATED Primary Driver
- Low or Unacceptable Earnings Quality with material economic significance
- unacceptable financial or governance risk
- structural competitive deterioration
- Laggard leadership incompatible with the thesis
- Exceptionality no longer confirmed because superior evidence was contradicted
- active Thesis-Breaking Risk
- bear-dominant evidence
- market contradiction revealing structural impairment
- valuation requiring economically implausible execution
- material Stage 1 core assumption CONTRADICTED
- for VERIFIED INFLECTION: Realized Operating Inflection NOT CONFIRMED
- for VERIFIED INFLECTION: Economic Corroboration NOT CONFIRMED
- for VERIFIED INFLECTION: the lag explanation is NOT VALIDATED and weakness reflects poor underlying operations rather than timing/distortion
- for VERIFIED INFLECTION: the apparent inflection is primarily accounting-created, one-time, acquisition-created without underlying organic improvement, or structurally unsustainable
- another verified fact that makes the thesis untenable

If a materially different potentially qualifying thesis emerges, return the company to Stage 1 rather than repairing the thesis inside Stage 2.

State:

**Decisive Rejection Reason:**

---

#### 20. Mandatory Stage 2 Handoff

Every Stage 2 review must end with this exact block.

This handoff is the **authoritative Stage 2 input for Stage 3**.

**STAGE 2 HANDOFF**

Methodology Version: VC 2.5  
Company:  
Ticker:  
Analysis Date:  
Analysis Mode: LIVE / POINT-IN-TIME  
Evidence Cutoff Date: N/A for LIVE / [DATE] for POINT-IN-TIME  
Stage 1 Decision: PASS / VERIFIED INFLECTION / CONDITIONAL PASS  
Stage 2 Decision: ADVANCE TO STAGE 3 / WATCH / WATCH - STAGE 1 REASSESSMENT REQUIRED / REJECT  
Stage 2 Advancement Path: ESTABLISHED SUPERIOR GROWTH / VALIDATED SUPERIOR INFLECTION / N/A  
Evidence Confidence:  
Thesis Change: Materially Strengthened / Strengthened / Confirmed / Weakened / Materially Weakened / Invalidated  

Strongest Supporting Evidence:  
Strongest Contradictory Evidence:  
Stage 2 Evidence Contradiction Status: RESOLVED / ACTIVE / NONE / UNRESOLVED  

##### Core Thesis Validation

Current Earnings - Stage 1:  
Validated Current Earnings:  
Current Earnings Change: STRENGTHENED / CONFIRMED / WEAKENED / CONTRADICTED / UNRESOLVED  

Earnings Quality - Stage 1:  
Validated Earnings Quality:  
Earnings Quality Change: STRENGTHENED / CONFIRMED / WEAKENED / CONTRADICTED / UNRESOLVED  

EPS Growth Q-2 (YoY):  
EPS Growth Q-1 (YoY):  
EPS Growth Latest Quarter (YoY):  
Validated EPS Growth Trend: Accelerating / Strong and Stable / Mixed / Decelerating / Distorted / Unclear  
EPS Basis Used for Trend: GAAP / Adjusted / Both / N/A  
EPS Distortion Note:  

Forward Growth - Stage 1:  
Validated Forward Growth:  
Forward Growth Change: STRENGTHENED / CONFIRMED / WEAKENED / CONTRADICTED / UNRESOLVED  

Next Quarter Expected EPS Growth (YoY):  
Following Quarter Expected EPS Growth (YoY):  
Validated Forward EPS Momentum: Accelerating / Strong and Stable / Mixed / Decelerating / Unclear  

Estimate Trend - Stage 1:  
Validated Estimate Trend: Materially Improving / Improving / Stable / Deteriorating / Materially Deteriorating / Unclear - Data Insufficient / Unclear - Conflicting  
Estimate Trend Evidence Basis: Revision History / Dated Consensus Observations / Insufficient Data / Conflicting Evidence  
Stage 1 Estimate Limited Exception Used: YES / NO / N/A  
Stage 1 Estimate Data Exception Route: CONDITIONAL PASS / VERIFIED INFLECTION / NONE / N/A  
Stage 1 Estimate Revision Data Gap Flag: YES / NO  
Stage 1 Missing Estimate Evidence / Data: NONE / [SPECIFY]  
Stage 1 Required Estimate Resolution Action: N/A / [SPECIFY]  
Stage 1 Estimate Exception Resolved: YES / NO / N/A  
Estimate Resolution Evidence Obtained: N/A / [SPECIFY REVISION HISTORY OR DATED CONSENSUS EVIDENCE]  

Validated Loss-Making Economics Test: SATISFIED / NOT SATISFIED / N/A  

Competitive Position - Stage 1:  
Validated Competitive Position:  
Competitive Position Change: STRENGTHENED / CONFIRMED / WEAKENED / CONTRADICTED / UNRESOLVED  

Leadership - Stage 1:  
Validated Leadership:  
Leadership Evidence:  
Leadership Change: STRENGTHENED / CONFIRMED / WEAKENED / CONTRADICTED / UNRESOLVED  

Financial Strength - Stage 1:  
Validated Financial Strength:  
Financial Strength Change: STRENGTHENED / CONFIRMED / WEAKENED / CONTRADICTED / UNRESOLVED  

Institutional Sponsorship - Stage 1:  
Validated Institutional Sponsorship:  
Institutional Sponsorship Change: STRENGTHENED / CONFIRMED / WEAKENED / CONTRADICTED / UNRESOLVED  

##### Earnings and Sustainability

Revenue Trend:  
Validated EPS Growth Trend:  
Margin Trend:  
Earnings Quality:  
Earnings Sustainability:  
Financial Strength:  
Guidance Credibility:  

##### Fundamental Inflection Validation

Stage 1 Verified Fundamental Inflection: VERIFIED / NOT VERIFIED / N/A  
Realized Operating Inflection Validation: CONFIRMED / NOT CONFIRMED / UNRESOLVED / N/A  
Economic Corroboration Validation: CONFIRMED / NOT CONFIRMED / UNRESOLVED / N/A  
Independent Continuation Evidence: CONFIRMED / WEAKENED / CONTRADICTED / UNRESOLVED / N/A  
Evidence Independence Check: PASS / FAIL / N/A  
Historical EPS / Consensus Lag Explanation: VALIDATED / NOT VALIDATED / UNRESOLVED / N/A  
Inflection Durability & Scalability: CONFIRMED / PARTIALLY CONFIRMED / NOT CONFIRMED / UNRESOLVED / N/A  
Validated Fundamental Inflection: CONFIRMED / NOT CONFIRMED / N/A  

##### Competitive Position and Leadership

Competitive Advantage:  
Validated Competitive Position:  
Leadership:  

##### Primary Superperformance Driver

Primary Superperformance Driver:  
Verified Evidence:  
Economic Transmission:  
Materiality: YES / NO / UNCLEAR  
Company-Specific: YES / NO / UNCLEAR  
Timing: YES / NO / UNCLEAR  
Expectations: Underappreciated / Partially Reflected / Largely Reflected / Unclear  
Driver Verdict: STRENGTHENED / CONFIRMED / PARTIALLY CONFIRMED / WEAKENED / INVALIDATED  
Overall Growth Driver Strength: Strong / Adequate / Weak / Unclear  
Driver Dependency: Diversified Support / Concentrated but Verified / Concentrated and Fragile  
Driver Failure Evidence:  

##### Exceptionality Validation

Superior Evidence Signal 1:  
Signal 1 Status: CONFIRMED / WEAKENED / CONTRADICTED / UNRESOLVED  

Superior Evidence Signal 2:  
Signal 2 Status: CONFIRMED / WEAKENED / CONTRADICTED / UNRESOLVED  

Superior Evidence Signal 3, if applicable:  
Signal 3 Status: CONFIRMED / WEAKENED / CONTRADICTED / UNRESOLVED  

Distinctness Check: PASS / FAIL  
Exceptionality Validation: CONFIRMED / NOT CONFIRMED  

##### Management and Governance

Management & Governance:  

##### Institutional Sponsorship and Flow

Institutional Ownership %:  
Absolute Institutional Shares Held - Latest Comparable Period:  
Absolute Institutional Shares Held - Prior Comparable Period:  
Absolute Change:  
Institutional Flow: CONSTRUCTIVE / NEUTRAL / MIXED / DISTRIBUTION / UNCLEAR  
Institutional Sponsorship: Strong / Adequate / Weak / Unclear  
Share Count Change:  
Insider Ownership %:  
Meaningful Insider Purchase <=8 Months: YES / NO / UNCLEAR  

##### Short Interest

Short Float %:  
Days to Cover:  
Short-Interest Three-Month Trend:  
Short Thesis Strength: Strong / Moderate / Weak / Unclear  
Squeeze Potential: High / Moderate / Low / Unclear  

##### Valuation and Expectations

Valuation: Attractive / Reasonable / Demanding / Extreme / Unclear  
Embedded Expectations: Low / Moderate / High / Very High / Unclear  

##### Market Contradiction

Market Damage Flag:  
Principal Cause of Market Deterioration:  
Market Contradiction Resolution: N/A / RESOLVED / PARTIALLY RESOLVED / UNRESOLVED  

##### Adversarial Thesis

Net Evidence: Bull Clearly Stronger / Bull Moderately Stronger / Balanced / Bear Moderately Stronger / Bear Clearly Stronger  
Principal Risk:  
Primary Thesis Invalidation Condition:  
Leading Deterioration Indicator 1:  
Leading Deterioration Indicator 2:  
Leading Deterioration Indicator 3:  

##### Stage 1 Assumption Audit

Stage 1 Assumptions Strengthened:  
Stage 1 Assumptions Confirmed:  
Stage 1 Assumptions Weakened:  
Stage 1 Assumptions Contradicted:  
Stage 1 Assumptions Unresolved:  

##### Data-Gap Resolution

Stage 1 Data Gap Flag: YES / NO  
Stage 1 Data Gap Category: ESTIMATE REVISION HISTORY / INSTITUTIONAL FLOW / OTHER / NONE  
Stage 1 Missing Evidence / Data: NONE / [SPECIFY]  
Stage 1 Required Resolution Action: N/A / [SPECIFY]  
Stage 2 Data Gap Resolution Status: RESOLVED / UNRESOLVED / N/A  
Residual Material Data Gap: NONE / [SPECIFY]  

If Stage 1 was CONDITIONAL PASS:

**Conditional Pass Type:** ESTIMATE DATA GAP / OTHER PERMITTED EVIDENCE GAP / N/A  

**Conditional-Pass Issue Resolution:** RESOLVED / NOT RESOLVED / N/A  

**Resolution Evidence:**  

If Stage 1 was VERIFIED INFLECTION:

**Inflection Thesis Validation Summary:**  

**Stage 1 Estimate Exception Resolution, if applicable:**  

If ADVANCE:

**Stage 3 Priority Factors:**  
1.  
2.  
3.  

If WATCH:

**Evidence Required for Reconsideration:**  

If REJECT:

**Decisive Rejection Reason:**  

---

#### 21. Scope Boundary

Stage 2 ends with deep thesis validation and the standardized Stage 2 handoff.

Do not perform:

- final 0-10 scoring
- final 0-100 scoring
- Company Quality scoring
- Investment Attractiveness Today scoring
- Superperformance Potential scoring
- cross-company ranking
- technical entry analysis
- overhead-supply scoring
- stop-loss analysis
- position sizing

These belong to Stage 3, Stage 4, or the separate technical process.

##### Methodology Consistency Rule

Apply the written Stage 2 methodology consistently across candidates.

Do not create a company-specific threshold, exception, or pathway switch to obtain a preferred outcome.

If repeated testing reveals a systematic false-positive or false-negative pattern, revise the methodology through an explicit versioned framework change rather than silently changing the rule during an individual company analysis.

---

### Final Rule

Stage 2 asks:

**Did the exact Stage 1 thesis survive deep institutional scrutiny under its applicable pathway?**

For Established Superior Growth, the validated evidence must continue to meet the normal strong current- and forward-growth standard.

For Validated Superior Inflection, the operating transition itself must be confirmed as real, economically corroborated, independently supported, durable, scalable, and capable of translating into stronger per-share economics. Current Earnings and Forward Growth may remain Adequate only under this fully validated pathway.

Stage 1's Estimate Trend data-insufficiency exception cannot survive Stage 2. Estimate direction must be resolved before ADVANCE.

No pathway switch, replacement thesis, unresolved material contradiction, or compensating collection of smaller strengths may rescue a failed core requirement.

Stage 3 receives validated evidence and applies standardized scoring independently. Stage 2 does not grant any special scoring exemption.

If the applicable thesis is not clearly validated:

**Do not advance to Stage 3.**

## S3 audited Stage 3
### Stage 3 - Standardized Scoring and Final Qualification

**Revision: audited final VC 2.5 Stage 3 architecture, aligned with the final Stage 2 handoff, pathway-neutral scoring, point-in-time controls, and unchanged score formulas and core qualification floors.**

#### 1. Purpose

Stage 3 converts the validated Stage 2 evidence into standardized scores and determines whether the company is strong enough to enter Stage 4.

Only companies with:

**ADVANCE TO STAGE 3**

may enter Stage 3.

Stage 3 asks:

**Do standardized evidence-based scores independently justify final fundamental qualification?**

Stage 3 does not rebuild, improve, or replace the thesis.

It scores the validated Stage 2 evidence.

Possible outcomes:

**QUALIFIED / BORDERLINE-MONITOR / REJECT**

---

#### 2. Authoritative Input

Use the **Mandatory Stage 2 Handoff** as the authoritative input.

Stage 3 must receive:

- Methodology Version
- Stage 2 Decision
- Stage 2 Advancement Path
- Analysis Mode
- Evidence Cutoff Date
- Evidence Confidence
- Stage 2 Evidence Contradiction Status
- Validated Current Earnings
- Validated Earnings Quality
- EPS Growth Q-2 (YoY)
- EPS Growth Q-1 (YoY)
- EPS Growth Latest Quarter (YoY)
- Validated EPS Growth Trend
- EPS Basis Used for Trend
- EPS Distortion Note
- Validated Forward Growth
- Next Quarter Expected EPS Growth (YoY)
- Following Quarter Expected EPS Growth (YoY)
- Validated Forward EPS Momentum
- Validated Estimate Trend
- Validated Loss-Making Economics Test
- Validated Competitive Position
- Validated Leadership
- Validated Financial Strength
- Institutional Sponsorship
- Institutional Flow
- Driver Verdict
- Overall Growth Driver Strength
- Driver Dependency
- Exceptionality Validation
- Distinctness Check
- Superior Evidence Signals
- Management & Governance
- Market Contradiction Resolution
- Net Evidence
- Principal Risk
- Primary Thesis Invalidation Condition
- Stage 1 Assumptions Strengthened / Confirmed / Weakened / Contradicted / Unresolved
- Conditional-Pass Issue Resolution, if applicable
- Stage 1 Estimate Exception Resolution, if applicable

If Stage 2 Advancement Path = **VALIDATED SUPERIOR INFLECTION**, Stage 3 must additionally receive:

- Validated Fundamental Inflection
- Realized Operating Inflection Validation
- Economic Corroboration Validation
- Independent Continuation Evidence
- Evidence Independence Check
- Historical EPS / Consensus Lag Explanation
- Inflection Durability & Scalability

Use these fields as validated inputs.

Do not recalculate, reinterpret, or improve Stage 2 classifications inside Stage 3 except to correct a factual or mechanical inconsistency.

Consult the full Stage 1 or Stage 2 research only to resolve a factual or mechanical inconsistency in the handoff.

Apply the **Stocks - VC 2.5 Project Instructions** and this Stage 3 methodology.

##### Time-Slice Integrity Rule

Stage 3 performs no new thesis research.

For **POINT-IN-TIME** analysis, all scoring must use only the Stage 2 evidence validated under the inherited Evidence Cutoff Date.

Do not use later outcomes to improve or reduce historical scores.

For **LIVE** analysis, if a known material event has occurred after the Stage 2 Analysis Date and before Stage 3 scoring, return the company to Stage 2 for refresh rather than incorporating the event directly.

##### Input Validation

Before scoring, confirm:

1. Stage 2 Decision = **ADVANCE TO STAGE 3**
2. Evidence Confidence = **Moderate or High**
3. Stage 2 Advancement Path is present and valid:
   - **ESTABLISHED SUPERIOR GROWTH**
   - **VALIDATED SUPERIOR INFLECTION**
4. Earnings Quality = **High or Moderate**
5. Estimate Trend satisfies the Stage 2 advancement standard:
   - **Materially Improving / Improving / Stable**
6. Validated Competitive Position = **Strong**
7. Leadership = **Established Leader or Emerging Leader**
8. Financial Strength = **Strong or Adequate**
9. Driver Verdict = **STRENGTHENED or CONFIRMED**
10. Overall Growth Driver Strength = **Strong**
11. Driver Dependency is not **Concentrated and Fragile**
12. Exceptionality Validation = **CONFIRMED**
13. Distinctness Check = **PASS**
14. At least two distinct Superior Evidence Signals remain confirmed
15. Institutional Sponsorship = **Strong or Adequate**
16. Management & Governance = **Strong or Adequate**
17. Market Contradiction Resolution = **N/A or RESOLVED**
18. No Stage 1 core assumption remains **CONTRADICTED or UNRESOLVED**
19. Any Stage 1 CONDITIONAL PASS issue has been resolved
20. No active thesis-breaking contradiction exists
21. Stage 2 Evidence Contradiction Status = **RESOLVED or NONE**
22. Net Evidence = **Bull Clearly Stronger or Bull Moderately Stronger**

Then validate the applicable Stage 2 pathway.

##### Established Superior Growth Input Validation

If:

**Stage 2 Advancement Path = ESTABLISHED SUPERIOR GROWTH**

confirm:

- Validated Current Earnings = **Strong**
- Validated Forward Growth = **Strong**

##### Validated Superior Inflection Input Validation

If:

**Stage 2 Advancement Path = VALIDATED SUPERIOR INFLECTION**

confirm ALL:

- Validated Fundamental Inflection = **CONFIRMED**
- Realized Operating Inflection Validation = **CONFIRMED**
- Economic Corroboration Validation = **CONFIRMED**
- Independent Continuation Evidence = **CONFIRMED**
- Evidence Independence Check = **PASS**
- Historical EPS / Consensus Lag Explanation = **VALIDATED**
- Inflection Durability & Scalability = **CONFIRMED**
- Validated Loss-Making Economics Test = **SATISFIED or N/A**
- Validated Current Earnings = **Strong or Adequate**
- Validated Forward Growth = **Strong or Adequate**

The inflection pathway does not receive a scoring exemption.

It only permits a company with fully validated operating-inflection evidence to enter Stage 3 when conventional Current Earnings and/or Forward Growth remain Adequate rather than Strong.

If any input-validation requirement fails:

**STOP**

Return the company to Stage 2 for correction or reassessment.

Do not repair the thesis inside Stage 3.

---

#### 3. Scoring Rules

Use this sequence:

**Stage 2 Handoff → Supporting Scores → Primary Scores → Qualification Floors → Final Decision**

Use whole-number Supporting Scores only.

Primary Scores are rounded to the nearest **5-point increment**.

Scores measure absolute quality.

Do not score relative to other companies.

Do not choose a desired final score first.

Do not estimate unavailable evidence.

Missing or materially uncertain evidence must reduce confidence and may constrain the score.

For every Supporting Score report:

**Score / Confidence / Main Evidence / Main Limitation**

##### Universal 0-10 Scale

| Score | Standard |
|---|---|
| 10 | Exceptional; rare |
| 9 | Excellent |
| 8 | Strong |
| 7 | Good and clearly positive |
| 6 | Adequate, not differentiating |
| 5 | Mixed |
| 4 | Weak |
| 3 | Poor |
| 2 | Very poor |
| 1 | Critical |
| 0 | Disqualifying |

Scores of **9-10 require unusually strong verified evidence**.

##### Classification Discipline

Use the Stage 2 validated evidence as the scoring basis.

Stage 3 must not silently reinterpret Stage 2.

If a Stage 3 score materially conflicts with the validated Stage 2 classification:

1. explain the discrepancy;
2. determine whether it is caused by legitimate broader score construction or by a Stage 2 inconsistency;
3. if Stage 2 is inconsistent, return the company to Stage 2.

Do not create a new thesis or classification inside Stage 3.

##### Pathway-Neutral Scoring Rule

Stage 2 Advancement Path does not itself increase or reduce any score.

**VALIDATED SUPERIOR INFLECTION provides no bonus, modifier, floor exemption, or qualification exemption.**

Only the validated underlying evidence may influence the appropriate Supporting Scores.

A company entering through the inflection pathway must still earn qualification independently through the same Stage 3 scoring framework and qualification floors as every other candidate.

##### Non-Duplication Rule

Do not count the same underlying evidence multiple times merely because it affects several metrics.

If one economic development influences more than one Supporting Score, each score may reflect the effect only to the extent appropriate to that category.

Do not add discretionary points later for evidence already included in a Supporting Score.

---

#### 4. Supporting Scores

##### A. Earnings - 0 to 10

Use:

- Revenue Trend
- EPS Growth Q-2 (YoY)
- EPS Growth Q-1 (YoY)
- EPS Growth Latest Quarter (YoY)
- Validated EPS Growth Trend
- EPS Basis Used for Trend and EPS Distortion Note
- Margin Trend
- Validated Current Earnings
- Earnings Quality
- Earnings Sustainability
- Next Quarter Expected EPS Growth (YoY)
- Following Quarter Expected EPS Growth (YoY)
- Validated Forward EPS Momentum
- Estimate Trend
- Guidance Credibility
- cash-generation economics where material
- Validated Loss-Making Economics Test where applicable
- for VALIDATED SUPERIOR INFLECTION candidates:
  - Realized Operating Inflection Validation
  - Economic Corroboration Validation
  - Historical EPS / Consensus Lag Explanation
  - Inflection Durability & Scalability

##### EPS Acceleration Scoring Discipline

The recent quarterly EPS trajectory must be evaluated using the validated year-over-year growth sequence from Stage 2.

The latest one to two reported quarters carry the greatest weight. The third reported quarter provides trajectory context.

**Accelerating** or **Strong and Stable** validated EPS growth supports a higher Earnings score when confirmed by revenue, margins, operating performance, earnings quality, and cash-generation economics.

A clearly **Decelerating** Validated EPS Growth Trend must materially constrain the Earnings score. Strong annual EPS growth must not be used to override weak or decelerating recent quarterly EPS momentum.

If the GAAP EPS sequence is **Distorted**, use the Stage 2 validated EPS basis and distortion analysis. Adjusted or core EPS may support the score only when Stage 2 has established that the adjustment is economically justified and reliably reconciled. Do not independently substitute adjusted EPS for GAAP EPS inside Stage 3.

Use the next one to two expected quarterly YoY EPS growth rates as the primary forward EPS-momentum evidence. Current- and next-year EPS growth remain secondary context.

**Validated Forward EPS Momentum** and **Estimate Trend** are separate inputs:

- Forward EPS Momentum measures the expected quarterly EPS growth trajectory.
- Estimate Trend measures the direction of analyst estimate revisions.

Do not treat one as a substitute for the other.

Interpretation:

**9-10:** exceptional growth economics, strong quality, strong durability, and strong forward confirmation

**8:** strong and differentiated earnings profile with only limited weaknesses

**7:** good and clearly positive, with manageable limitations

**6:** adequate but not superior

**5:** mixed

**4 or below:** weak or deteriorating economics dominate

Adjusted EPS growth alone cannot determine this score.

EPS acceleration alone cannot determine this score.

Rapid revenue growth alone cannot determine this score.

##### Inflection-Path Earnings Scoring Discipline

For a candidate entering through **VALIDATED SUPERIOR INFLECTION**:

- do not mechanically cap the Earnings score merely because Validated Current Earnings or Validated Forward Growth remains Adequate;
- do not mechanically upgrade the Earnings score because the inflection pathway was validated;
- score the full validated earnings economics, including realized operating improvement, profitability or unit-economic trajectory, margin direction, cash-consumption trajectory, earnings quality, sustainability, estimate direction, and the validated lag explanation;
- Adequate Current Earnings or Adequate Forward Growth should normally constrain the score unless the broader validated economics independently support a higher classification;
- **Earnings >=7 must still be earned from the total evidence**.

A validated inflection may support Earnings >=7 only when Stage 2 evidence demonstrates that underlying earnings power is already improving materially despite conventional EPS or consensus lag.

If the evidence remains merely adequate:

**Earnings = 6 or lower**, as appropriate.

---

##### B. Earnings Quality - 0 to 10

Use:

- cash conversion
- GAAP versus adjusted divergence
- recurring exclusions
- stock-based compensation
- working-capital dependence
- dilution
- acquisition effects
- restructuring adjustments
- other material distortions

Interpretation:

**9-10:** exceptional cash-backed economics with minimal distortion

**8:** high quality

**6-7:** moderate quality

**3-5:** low quality or material divergence

**0-2:** unacceptable

Earnings Quality remains visible separately even though it also informs the Earnings score.

Do not double-count the same quality issue elsewhere.

---

##### C. Financial Strength - 0 to 10

Use:

- liquidity
- leverage
- debt maturity profile
- interest burden
- cash generation
- capital intensity
- financing dependency
- balance-sheet resilience
- dilution
- capital efficiency

Interpretation:

**9-10:** exceptional

**8:** strong

**6-7:** adequate to good

**4-5:** material weakness

**0-3:** unacceptable

---

##### D. Valuation - 0 to 10

Score valuation relative to:

- verified growth
- growth durability
- execution risk
- Stage 2 Embedded Expectations
- required margin expansion
- required operating leverage
- dependence on multiple expansion
- room for positive fundamental surprise

Interpretation:

**9-10:** exceptional expected-return asymmetry

**7-8:** attractive

**6:** reasonable

**5:** approximately fully valued

**3-4:** demanding

**1-2:** extreme

**0:** economically implausible expectations or unacceptable asymmetry

Cheapness caused by unresolved deterioration is not positive evidence.

Such a company should not have reached Stage 3.

---

##### E. Institutional Sponsorship - 0 to 10

Stage 2 Institutional Flow controls the permitted range:

| Institutional Flow | Permitted Score |
|---|---:|
| CONSTRUCTIVE | 7-10 |
| NEUTRAL | 5-6 |
| MIXED | 4-6 |
| DISTRIBUTION | 2-4 |
| UNCLEAR | 0-5 |

Within the permitted range:

**9-10:** broad, high-quality verified accumulation with increasing absolute exposure

**8:** clearly strong accumulation

**7:** constructive with limited weaknesses

**6:** adequate sponsorship, no clear incremental demand

**5:** neutral or mixed

**4:** meaningful distribution

**2-3:** broad or material withdrawal

**0-1:** severe sponsorship failure associated with fundamental impairment

Rules:

- Score above 6 requires **CONSTRUCTIVE** flow.
- Ownership percentage alone cannot support a score above 6.
- If share count changed materially, absolute holdings and major-holder changes control over ownership percentage.
- Insider buying may affect the score only within the permitted range.

---

##### F. Competitive Position - 0 to 10

Use:

- Validated Competitive Position
- Competitive Advantage
- Leadership
- market-share direction
- pricing power
- differentiation
- retention and switching costs
- scale or cost advantages
- distribution advantages
- technological or substitution risk

Interpretation:

**9-10:** category leadership with unusually durable or strengthening advantages

**8:** strong and clearly differentiated competitive position

**7:** good and defensible

**6:** adequate, not clearly superior

**5:** competitive but undifferentiated or unproven

**4 or below:** structural weakness or deterioration

---

##### G. Growth Drivers - 0 to 10

Use:

- Primary Superperformance Driver
- Driver Verdict
- Overall Growth Driver Strength
- verified economic transmission
- timing
- company specificity
- expectations
- dependencies
- Driver Dependency
- supporting growth mechanisms
- Exceptionality Validation
- for VALIDATED SUPERIOR INFLECTION candidates:
  - Validated Fundamental Inflection
  - Independent Continuation Evidence
  - Evidence Independence Check
  - Inflection Durability & Scalability
  - validated economic transmission from the inflection into revenue, margins, EPS, free cash flow, or market share

Interpretation:

**9-10:** exceptional company-specific driver with strong supporting mechanisms, strong evidence, and favorable dependency profile

**8:** very strong driver with substantial verified evidence

**7:** strong credible driver with manageable limitations

**6:** adequate future growth but no strong differentiating mechanism

**5:** attractive possibilities but insufficient superior-growth evidence

**4 or below:** weak, speculative, or deteriorating

Large TAM or generic secular exposure alone cannot support a score above 5.

A Driver Verdict weaker than **CONFIRMED** is incompatible with valid Stage 3 entry.

For VALIDATED SUPERIOR INFLECTION candidates, inflection status is evidence input, not a bonus.

A score above 7 requires the validated inflection to be materially company-specific, durable, scalable, and supported by independent continuation evidence.

---

##### H. Management & Governance - 0 to 10

Use:

- execution history
- strategic consistency
- capital allocation
- acquisition discipline
- organic investment
- guidance credibility
- debt management
- dilution discipline
- governance
- incentive alignment
- transparency

Interpretation:

**9-10:** exceptional

**7-8:** strong

**6:** adequate

**5:** mixed

**4 or below:** material concerns

Severe governance or integrity failure is disqualifying.

---

#### 5. Short Interest

Report from Stage 2:

**Short Float %**

**Days to Cover**

**Three-Month Trend**

Assign separately:

**Short Thesis Strength: 0-10**

Higher = stronger fundamental bear thesis.

**Squeeze Potential: 0-10**

Higher = greater squeeze potential.

**Overall Short Interest Position: 0-10**

Higher = more favorable for a long investor after considering both risk and squeeze characteristics.

Use:

- Stage 2 Short Thesis Strength
- short-interest trend
- earnings quality
- governance/accounting risk
- institutional flow
- fundamental validity of the bear case

Short Float above **20%** remains a major risk flag.

Do not treat squeeze potential as Company Quality.

Do not allow squeeze potential to compensate for a strong fundamental short thesis.

Short Interest remains separate from the three Primary Score formulas.

---

#### 6. Primary Scores

Calculate three independent 0-100 scores.

No discretionary analyst adjustment is permitted.

No Primary Driver bonus or modifier is permitted.

All evidence must enter through the Supporting Scores and the written qualification rules.

##### Company Quality

Measures underlying business quality independent of valuation and technical setup.

Weights:

- Earnings: **25%**
- Financial Strength: **20%**
- Competitive Position: **25%**
- Growth Drivers: **10%**
- Management & Governance: **20%**

Formula:

**CQ Base = weighted Supporting Score × 10**

Round to nearest 5.

---

##### Investment Attractiveness Today

Measures current fundamental expected-return attractiveness.

Do not include:

- chart setup
- entry proximity
- stop distance
- overhead supply
- recent momentum
- breakout status

Weights:

- Earnings: **20%**
- Financial Strength: **15%**
- Valuation: **30%**
- Growth Drivers: **20%**
- Competitive Position: **15%**

Formula:

**IA Base = weighted Supporting Score × 10**

Round to nearest 5.

Investment Attractiveness Today has no independent qualification floor.

A company may be fundamentally qualified while current valuation makes it relatively less attractive.

---

##### Superperformance Potential

Measures the potential for material fundamental outperformance.

This is the principal company-level input for Stage 4.

Weights:

- Earnings: **25%**
- Growth Drivers: **30%**
- Competitive Position: **20%**
- Institutional Sponsorship: **10%**
- Financial Strength: **5%**
- Management & Governance: **10%**

Formula:

**SP Base = weighted Supporting Score × 10**

Round to nearest 5.

No additional driver modifier is permitted.

The Primary Driver is already represented through Growth Drivers and the Stage 2 qualification requirements.

---

#### 7. Score Coherence Check

Before applying qualification floors, verify:

1. SP is coherent with Earnings, Growth Drivers, Competitive Position, and Institutional Sponsorship.
2. CQ reflects earnings quality, financial resilience, competitive durability, and management quality.
3. IA reflects valuation and embedded expectations without technical inputs.
4. Exceptionality is represented appropriately through Earnings, Competitive Position, and/or Growth Drivers.
5. No material evidence has been counted twice.
6. No Supporting Score materially conflicts with the Stage 2 handoff without explanation.
7. No score was increased merely because the company already survived Stage 1 and Stage 2.
8. The Earnings score is coherent with the Stage 2 Validated EPS Growth Trend and Validated Forward EPS Momentum. A decelerating recent quarterly EPS trajectory has not been ignored or replaced by annual EPS growth.
9. If Stage 2 Advancement Path = VALIDATED SUPERIOR INFLECTION, the Earnings score reflects the validated operating economics rather than simply reproducing the Stage 2 Current Earnings label.
10. If Stage 2 Advancement Path = VALIDATED SUPERIOR INFLECTION, the Growth Drivers score reflects the validated inflection evidence without double-counting the same operating development already represented in Earnings.
11. No score was increased merely because the company entered through the inflection pathway.

If a Supporting Score exposes a material inconsistency in Stage 2:

**RETURN TO STAGE 2**

Do not repair the inconsistency inside Stage 3.

---

#### 8. Non-Compensatory Rejection Floors

**REJECT** if any applies:

- Any required Supporting Score = 0
- Earnings <5
- Earnings Quality <5
- Financial Strength <4
- Competitive Position <5
- Growth Drivers <5
- Management & Governance <5
- Company Quality <60
- Superperformance Potential <60
- Overall Evidence Confidence = Insufficient
- Primary Superperformance Driver is no longer valid
- Exceptionality Validation is no longer supportable
- Market Contradiction Resolution is not N/A or RESOLVED
- a thesis-breaking contradiction emerges during scoring
- Stage 3 evidence reveals a confirmed structural weakness incompatible with the investment thesis

These failures cannot be averaged away.

These rejection floors apply identically to both Stage 2 advancement pathways.

VALIDATED SUPERIOR INFLECTION provides no exemption.

If a score reveals a contradiction with Stage 2 rather than a genuinely new scoring result, return the company to Stage 2 instead of forcing a Stage 3 decision.

---

#### 9. Qualification Standard

##### QUALIFIED

QUALIFIED requires ALL:

1. **Company Quality >=70**
2. **Superperformance Potential >=75**
3. **Earnings >=7**
4. **Competitive Position >=7**
5. **Growth Drivers >=7**
6. At least one of the following is **>=8**:
   - Earnings
   - Competitive Position
   - Growth Drivers
7. **Earnings Quality >=6**
8. **Financial Strength >=5**
9. **Management & Governance >=6**
10. **Institutional Sponsorship >=5**
11. Driver Verdict = **STRENGTHENED or CONFIRMED**
12. Exceptionality Validation = **CONFIRMED**
13. Distinctness Check = **PASS**
14. Market Contradiction Resolution = **N/A or RESOLVED**
15. No rejection floor fails
16. No thesis-breaking contradiction exists
17. **Overall Evidence Confidence = Moderate or High**

All requirements are conjunctive.

The purpose of the core-score floors is to ensure that qualification cannot be achieved through several merely adequate characteristics.

A company must demonstrate genuine strength in the dimensions most directly linked to superperformance.

The same qualification requirements apply to:

- ESTABLISHED SUPERIOR GROWTH
- VALIDATED SUPERIOR INFLECTION

The inflection pathway only changes which validated evidence may enter Stage 3. It does not lower the final qualification standard.

##### Inflection Pathway Calibration Monitor - Non-Scoring

To determine whether the VERIFIED INFLECTION pathway is adding useful selection capacity or merely moving candidates forward that later fail the unchanged Earnings floor, record the following for every **VALIDATED SUPERIOR INFLECTION** candidate:

**Inflection Calibration Flag: QUALIFIED / EARNINGS BELOW 7 / OTHER QUALIFICATION FAILURE / REJECTION FLOOR / N/A**

**Stage 2 Validated Current Earnings: Strong / Adequate**

**Stage 2 Validated Forward Growth: Strong / Adequate**

**Stage 3 Earnings Score: /10**

**Earnings >=7 Requirement: PASS / FAIL**

**Other Full-Qualification Requirements Failed, excluding Earnings >=7: NONE / [LIST]**

**Primary Score Thresholds Failed: NONE / Company Quality <70 / Superperformance Potential <75 / BOTH**

This monitor is descriptive framework-calibration metadata only. It must not change any Supporting Score, Primary Score, qualification floor, or final decision. Do not lower the Earnings >=7 requirement based on an individual case. Reassess the framework only after a sufficiently broad set of point-in-time and/or live cases demonstrates a repeated systematic pattern.

---

##### BORDERLINE-MONITOR

Use BORDERLINE-MONITOR when:

1. no rejection floor fails;
2. the company remains fundamentally credible;
3. one or more full qualification requirements are not met.

Typical examples:

- Company Quality = 65
- Superperformance Potential = 65 or 70
- Earnings = 7, Competitive Position = 7, Growth Drivers = 7, but none reaches 8
- one core score falls below 7 but remains above the rejection floor
- Institutional Sponsorship <5 without a thesis-breaking sponsorship problem
- Overall Evidence Confidence = Low
- another qualification requirement narrowly fails while the thesis remains intact

BORDERLINE-MONITOR does not enter Stage 4.

State:

**Evidence / Score Improvement Required:**

The required improvement must be concrete and observable.

---

##### REJECT

Use REJECT when:

- a rejection floor fails;
- standardized scoring demonstrates materially inadequate quality;
- the validated thesis no longer supports superior-growth qualification;
- a thesis-breaking contradiction emerges;
- Stage 3 reveals structural weakness incompatible with the investment process.

Prior research effort is irrelevant.

---

#### 10. SP Upper Constraints

To prevent inflated Superperformance Potential scores:

##### SP >80 requires ALL:

- Growth Drivers >=8
- Earnings >=7
- Competitive Position >=7
- valid confirmed or strengthened Primary Superperformance Driver
- Exceptionality Validation = CONFIRMED
- no thesis-breaking structural weakness

##### SP >90 requires ALL:

- Growth Drivers >=9
- at least one of Earnings or Competitive Position >=8
- the other of Earnings or Competitive Position >=7
- unusually strong verified evidence that the opportunity is exceptional rather than merely very good
- Evidence Confidence = High or strongly supported Moderate
- no material unresolved contradiction

These are upper constraints, not qualification requirements.

For VALIDATED SUPERIOR INFLECTION candidates, SP >80 or SP >90 still requires the same thresholds above. Inflection validation alone cannot justify an upper-band SP score.

---

#### 11. Confidence

Assign:

**Company Quality Confidence: High / Moderate / Low**

**Investment Attractiveness Confidence: High / Moderate / Low**

**Superperformance Potential Confidence: High / Moderate / Low**

**Overall Evidence Confidence: High / Moderate / Low / Insufficient**

Confidence reflects:

- source quality
- source completeness
- recency
- internal consistency
- forecast uncertainty
- scoring sensitivity
- unresolved evidence limitations

Low confidence does not automatically reduce a score.

However:

- Primary Score above 85 with Low confidence requires explicit justification.
- Overall Evidence Confidence = Insufficient requires REJECT or return to Stage 2 if the deficiency is correctable.

---

#### 12. Final Qualification

Assign exactly one:

**QUALIFIED**

All qualification requirements are satisfied.

The company enters the active Stage 4 ranking universe.

**BORDERLINE-MONITOR**

No rejection floor fails, but the full qualification standard is not met.

The company does not enter the active Stage 4 ranking universe.

**REJECT**

A rejection floor fails, standardized scoring demonstrates inadequate quality, or the thesis is no longer valid.

---

#### 13. Required Output

##### Validated EPS Evidence

| Metric | Stage 2 Validated Result |
|---|---|
| EPS Growth Q-2 (YoY) | |
| EPS Growth Q-1 (YoY) | |
| EPS Growth Latest Quarter (YoY) | |
| Validated EPS Growth Trend | Accelerating / Strong and Stable / Mixed / Decelerating / Distorted / Unclear |
| EPS Basis Used for Trend | GAAP / Adjusted / Both / N/A |
| EPS Distortion Note | |
| Next Quarter Expected EPS Growth (YoY) | |
| Following Quarter Expected EPS Growth (YoY) | |
| Validated Forward EPS Momentum | Accelerating / Strong and Stable / Mixed / Decelerating / Unclear |
| Estimate Trend | |

##### Stage 2 Advancement Path

Stage 2 Advancement Path: ESTABLISHED SUPERIOR GROWTH / VALIDATED SUPERIOR INFLECTION

If VALIDATED SUPERIOR INFLECTION:

| Metric | Stage 2 Validated Result |
|---|---|
| Validated Fundamental Inflection | CONFIRMED / NOT CONFIRMED |
| Realized Operating Inflection Validation | CONFIRMED / NOT CONFIRMED / UNRESOLVED |
| Economic Corroboration Validation | CONFIRMED / NOT CONFIRMED / UNRESOLVED |
| Independent Continuation Evidence | CONFIRMED / WEAKENED / CONTRADICTED / UNRESOLVED |
| Evidence Independence Check | PASS / FAIL |
| Historical EPS / Consensus Lag Explanation | VALIDATED / NOT VALIDATED / UNRESOLVED |
| Inflection Durability & Scalability | CONFIRMED / PARTIALLY CONFIRMED / NOT CONFIRMED / UNRESOLVED |
| Validated Loss-Making Economics Test | SATISFIED / NOT SATISFIED / N/A |

##### Supporting Scorecard

| Category | Score | Confidence | Main Evidence | Main Limitation |
|---|---:|---|---|---|
| Earnings | /10 | | | |
| Earnings Quality | /10 | | | |
| Financial Strength | /10 | | | |
| Valuation | /10 | | | |
| Institutional Sponsorship | /10 | | | |
| Competitive Position | /10 | | | |
| Growth Drivers | /10 | | | |
| Management & Governance | /10 | | | |

##### Short Interest

| Metric | Result |
|---|---|
| Short Float | |
| Days to Cover | |
| 3-Month Trend | |
| Short Thesis Strength | /10 |
| Squeeze Potential | /10 |
| Overall Short Interest Position | /10 |

##### Primary Score Calculation

**Company Quality**

Base:  
Final: /100

**Investment Attractiveness Today**

Base:  
Final: /100

**Superperformance Potential**

Base:  
Final: /100

No discretionary adjustment or driver modifier is permitted.

---

##### Inflection Pathway Calibration Monitor

For Stage 2 Advancement Path = VALIDATED SUPERIOR INFLECTION report:

Inflection Calibration Flag: QUALIFIED / EARNINGS BELOW 7 / OTHER QUALIFICATION FAILURE / REJECTION FLOOR / N/A  
Stage 2 Validated Current Earnings: Strong / Adequate / N/A  
Stage 2 Validated Forward Growth: Strong / Adequate / N/A  
Stage 3 Earnings Score: /10  
Earnings >=7 Requirement: PASS / FAIL / N/A  
Other Full-Qualification Requirements Failed, excluding Earnings >=7: NONE / [LIST] / N/A  
Primary Score Thresholds Failed: NONE / Company Quality <70 / Superperformance Potential <75 / BOTH / N/A  

This block is monitoring metadata only and must not affect scoring or qualification.

##### Qualification Check

| Requirement | Result |
|---|---|
| Input Validation Passed | PASS / FAIL |
| Stage 2 Advancement Path Valid | PASS / FAIL |
| Applicable Pathway Validation Passed | PASS / FAIL |
| Earnings >=5 rejection floor | PASS / FAIL |
| Earnings Quality >=5 rejection floor | PASS / FAIL |
| Financial Strength >=4 rejection floor | PASS / FAIL |
| Competitive Position >=5 rejection floor | PASS / FAIL |
| Growth Drivers >=5 rejection floor | PASS / FAIL |
| Management & Governance >=5 rejection floor | PASS / FAIL |
| Company Quality >=60 rejection floor | PASS / FAIL |
| Superperformance Potential >=60 rejection floor | PASS / FAIL |
| Company Quality >=70 | PASS / FAIL |
| Superperformance Potential >=75 | PASS / FAIL |
| Earnings >=7 | PASS / FAIL |
| Competitive Position >=7 | PASS / FAIL |
| Growth Drivers >=7 | PASS / FAIL |
| At least one core score >=8 | PASS / FAIL |
| Earnings Quality >=6 | PASS / FAIL |
| Financial Strength >=5 | PASS / FAIL |
| Management & Governance >=6 | PASS / FAIL |
| Institutional Sponsorship >=5 | PASS / FAIL |
| Driver Verdict CONFIRMED/STRENGTHENED | PASS / FAIL |
| Exceptionality Validation CONFIRMED | PASS / FAIL |
| Distinctness Check PASS | PASS / FAIL |
| Market Contradiction N/A or RESOLVED | PASS / FAIL |
| Stage 2 Evidence Contradiction Status RESOLVED/NONE | PASS / FAIL |
| Overall Evidence Confidence Moderate/High | PASS / FAIL |
| No Thesis-Breaking Contradiction | PASS / FAIL |

---

#### 14. Mandatory Stage 3 Handoff

Every Stage 3 review must end with this block.

This is the **authoritative Stage 3 input for Stage 4**.

**STAGE 3 HANDOFF**

Methodology Version: VC 2.5  
Company:  
Ticker:  
Analysis Date:  
Analysis Mode: LIVE / POINT-IN-TIME  
Evidence Cutoff Date: N/A for LIVE / [DATE] for POINT-IN-TIME  

Stage 2 Advancement Path: ESTABLISHED SUPERIOR GROWTH / VALIDATED SUPERIOR INFLECTION  
Stage 2 Evidence Contradiction Status: RESOLVED / NONE  

Final Qualification: QUALIFIED / BORDERLINE-MONITOR / REJECT  

Inflection Calibration Flag: QUALIFIED / EARNINGS BELOW 7 / OTHER QUALIFICATION FAILURE / REJECTION FLOOR / N/A  
Inflection Earnings Floor Passed: YES / NO / N/A  
Other Full-Qualification Requirements Failed, excluding Earnings >=7: NONE / [LIST] / N/A  
Primary Score Thresholds Failed: NONE / Company Quality <70 / Superperformance Potential <75 / BOTH / N/A  

Overall Evidence Confidence:  

Company Quality: /100  
Investment Attractiveness Today: /100  
Superperformance Potential: /100  

Earnings: /10  
Earnings Quality: /10  

EPS Growth Q-2 (YoY):  
EPS Growth Q-1 (YoY):  
EPS Growth Latest Quarter (YoY):  
Validated EPS Growth Trend: Accelerating / Strong and Stable / Mixed / Decelerating / Distorted / Unclear  
EPS Basis Used for Trend: GAAP / Adjusted / Both / N/A  
EPS Distortion Note:  
Next Quarter Expected EPS Growth (YoY):  
Following Quarter Expected EPS Growth (YoY):  
Validated Forward EPS Momentum: Accelerating / Strong and Stable / Mixed / Decelerating / Unclear  
Estimate Trend:  
Validated Loss-Making Economics Test: SATISFIED / NOT SATISFIED / N/A  

If Stage 2 Advancement Path = VALIDATED SUPERIOR INFLECTION:

Validated Fundamental Inflection: CONFIRMED / NOT CONFIRMED  
Realized Operating Inflection Validation: CONFIRMED / NOT CONFIRMED / UNRESOLVED  
Economic Corroboration Validation: CONFIRMED / NOT CONFIRMED / UNRESOLVED  
Independent Continuation Evidence: CONFIRMED / WEAKENED / CONTRADICTED / UNRESOLVED  
Evidence Independence Check: PASS / FAIL  
Historical EPS / Consensus Lag Explanation: VALIDATED / NOT VALIDATED / UNRESOLVED  
Inflection Durability & Scalability: CONFIRMED / PARTIALLY CONFIRMED / NOT CONFIRMED / UNRESOLVED  

Financial Strength: /10  
Valuation: /10  
Institutional Sponsorship: /10  
Institutional Flow:  
Competitive Position: /10  
Growth Drivers: /10  
Management & Governance: /10  

Primary Superperformance Driver:  
Driver Verdict:  
Overall Growth Driver Strength:  
Driver Dependency:  

Exceptionality Validation:  
Distinctness Check:  
Superior Evidence Signal 1:  
Superior Evidence Signal 2:  

Short Float %:  
Days to Cover:  
Short Thesis Strength: /10  
Squeeze Potential: /10  
Overall Short Interest Position: /10  

Market Contradiction Resolution:  

Principal Risk:  
Primary Thesis Invalidation Condition:  

Company Quality Confidence:  
Investment Attractiveness Confidence:  
Superperformance Potential Confidence:  

If BORDERLINE-MONITOR:

**Evidence / Score Improvement Required:**  

If REJECT:

**Decisive Rejection Reason:**  

---

#### 15. Scope Boundary

Stage 3 ends with standardized scoring, final fundamental qualification, and the Stage 3 handoff.

Do not perform:

- new thesis research except factual-error correction
- thesis replacement
- technical entry analysis
- overhead-supply analysis
- support or resistance scoring
- stop-loss analysis
- position sizing
- portfolio allocation
- cross-company ranking
- Stage 4 tie-breaking

These belong to Stage 2, Stage 4, or the separate technical process.

##### Methodology Consistency Rule

Apply the same Stage 3 scoring formulas, weights, rejection floors, and qualification floors regardless of Stage 2 Advancement Path.

Do not create a company-specific scoring adjustment, inflection bonus, pathway discount, or qualification exemption.

If a score exposes a material inconsistency in the Stage 2 handoff, return the company to Stage 2 rather than repairing it in Stage 3.

---

#### Final Rule

Stage 3 asks:

**Do the validated characteristics independently justify qualification under a standardized and selective scoring framework?**

Surviving Stage 1 and Stage 2 is not enough.

This applies equally to:

- ESTABLISHED SUPERIOR GROWTH
- VALIDATED SUPERIOR INFLECTION

The inflection pathway permits validated operating evidence to reach Stage 3 before conventional EPS or consensus metrics fully mature. It does not lower the qualification standard.

The standardized scores must independently demonstrate genuine strength.

A company dominated by merely adequate or good characteristics must not qualify simply because the weighted average is acceptable.

If an inflection candidate cannot independently earn the existing Earnings, Competitive Position, Growth Drivers, Company Quality, and Superperformance Potential floors:

**Do not classify the company as QUALIFIED.**

If the standardized evidence does not independently justify superior-growth qualification:

**Do not classify the company as QUALIFIED.**

## S4 audited Stage 4
### Stage 4 - Multi-Company Ranking

**Revision: audited final VC 2.5 Stage 4 architecture, aligned with the final Stage 3 handoff, pathway-neutral ranking, point-in-time controls, and unchanged ranking formulas and tie-break order.**

#### 1. Purpose

Stage 4 compares companies that have successfully qualified through Stage 3.

It asks:

**Among the qualified companies, which opportunities are superior to the alternatives?**

Stage 4 is a relative-ranking stage.

It does not:

- determine whether a company is fundamentally qualified;
- rebuild the thesis;
- create new Supporting Scores or Primary Scores;
- reinterpret a Stage 2 advancement pathway;
- perform new fundamental research.

Stage 3 has already established qualification and standardized scores.

Stage 4 maintains three separate rankings:

1. **Superperformance Potential Ranking** - the master fundamental ranking.
2. **Company Quality Ranking** - ranks the underlying businesses.
3. **Investment Attractiveness Today Ranking** - ranks current fundamental expected-return attractiveness.

Only companies classified **QUALIFIED** in Stage 3 may enter the active ranking universe.

The route by which a company reached Stage 3 does not create a separate ranking universe.

---

#### 2. Authoritative Input

Use the **Mandatory Stage 3 Handoff** for each company as the authoritative Stage 4 input.

Do not reinterpret the full Stage 1 or Stage 2 research unless a Stage 3 handoff contains an identifiable factual or mechanical inconsistency.

Required Stage 3 inputs:

- Methodology Version
- Company
- Ticker
- Analysis Date
- Analysis Mode
- Evidence Cutoff Date
- Stage 2 Advancement Path:
  - ESTABLISHED SUPERIOR GROWTH
  - VALIDATED SUPERIOR INFLECTION
- Final Qualification
- Overall Evidence Confidence
- Company Quality
- Investment Attractiveness Today
- Superperformance Potential
- Earnings
- Earnings Quality
- Financial Strength
- Valuation
- Institutional Sponsorship
- Institutional Flow
- Competitive Position
- Growth Drivers
- Management & Governance
- Primary Superperformance Driver
- Driver Verdict
- Overall Growth Driver Strength
- Driver Dependency
- Exceptionality Validation
- Distinctness Check
- Superior Evidence Signal 1
- Superior Evidence Signal 2
- Short Thesis Strength
- Squeeze Potential
- Overall Short Interest Position
- Market Contradiction Resolution
- Principal Risk
- Primary Thesis Invalidation Condition
- Company Quality Confidence
- Investment Attractiveness Confidence
- Superperformance Potential Confidence

If Stage 2 Advancement Path = **VALIDATED SUPERIOR INFLECTION**, the Stage 3 handoff may additionally contain:

- Validated Fundamental Inflection
- Realized Operating Inflection Validation
- Economic Corroboration Validation
- Independent Continuation Evidence
- Evidence Independence Check
- Historical EPS / Consensus Lag Explanation
- Inflection Durability & Scalability
- Validated Loss-Making Economics Test

These inflection-specific fields are contextual evidence only.

They must not create a separate ranking formula, bonus, penalty, tie-break, or qualitative preference.

Apply the **Stocks - VC 2.5 Project Instructions** and this Stage 4 methodology.

---

#### 3. Ranking-Universe Validation

Before ranking, validate every company.

A company is eligible only when ALL are true:

1. Stage 3 Final Qualification = **QUALIFIED**.
2. Stage 3 Methodology Version = **VC 2.5** or an explicitly approved compatible version.
3. Company Quality, Investment Attractiveness Today, and Superperformance Potential are present.
4. Required Supporting Scores are present.
5. Market Contradiction Resolution = **N/A or RESOLVED**.
6. Stage 2 Advancement Path is present and valid.
7. No known thesis-breaking update has occurred after the Stage 3 analysis without a subsequent Stage 3 refresh.

Both advancement paths are fully eligible:

- **ESTABLISHED SUPERIOR GROWTH**
- **VALIDATED SUPERIOR INFLECTION**

Do not include **BORDERLINE-MONITOR** or **REJECT** companies in the active ranking.

If a mechanical Stage 3 error is obvious, correct only the mechanical error and document it.

If the issue requires new research, thesis reinterpretation, pathway reinterpretation, or rescoring judgment, do not repair it in Stage 4.

Mark:

**NEEDS STAGE 3 REFRESH**

and temporarily exclude the company from the active ranking.

Do not exclude a company merely because its Stage 3 analysis is older.

Staleness requires a known material new event or evidence change.

##### Time-Slice Integrity Rule

For **LIVE** ranking, use the latest valid Stage 3 handoffs and apply the existing refresh rule when a known material event has occurred.

For **POINT-IN-TIME** ranking:

- all compared companies must use the same Evidence Cutoff Date;
- no post-cutoff information may influence rank or tie-breaking;
- a later outcome may not be used to justify an earlier ranking.

If cutoff dates are not comparable:

**DO NOT RANK TOGETHER**

until the handoffs are aligned to a common point-in-time date.

---

#### 4. Ranking Rules

Stage 4 ranks existing standardized evidence.

It does not generate new investment evidence.

Do not:

- rescore a company merely to create differentiation;
- combine the three Primary Scores into one composite score;
- create decimal scores to break ties;
- reward a company because its report is newer or more detailed;
- penalize a company because another company has more available narrative evidence;
- use chart setup, entry proximity, overhead supply, stop distance, breakout status, recent price momentum, or short-term technical actionability in the fundamental rankings;
- allow qualitative preference to override a materially different Stage 3 score;
- reward or penalize a company because of its Stage 2 Advancement Path;
- add an inflection bonus;
- add an established-growth preference;
- reward a company because an inflection was identified earlier;
- penalize a company because conventional EPS confirmation arrived later;
- treat VALIDATED SUPERIOR INFLECTION as inherently higher-upside or higher-risk than ESTABLISHED SUPERIOR GROWTH.

The same company does not need to rank first in all three rankings.

Ties are permitted when the written tie-break rules do not justify differentiation.

##### Pathway-Neutral Ranking Rule

**Stage 2 Advancement Path is contextual metadata only.**

It must not directly affect:

- Superperformance Potential rank;
- Company Quality rank;
- Investment Attractiveness Today rank;
- tie-breaking;
- qualitative preference;
- Watchlist Priority;
- relative-ranking explanation.

A VALIDATED SUPERIOR INFLECTION company and an ESTABLISHED SUPERIOR GROWTH company are ranked on the same Stage 3 standardized outputs.

If Company A has a higher Stage 3 Superperformance Potential score than Company B, Company A ranks higher regardless of pathway unless the written tie-break rules apply because the scores are equal.

The purpose of the advancement-path field is transparency and auditability, not ranking adjustment.

---

#### 5. Superperformance Potential Ranking

This is the **master fundamental ranking**.

Rank all eligible companies from highest to lowest:

**Stage 3 Superperformance Potential Score**

This ranking represents relative potential for material fundamental outperformance among already-qualified companies.

Technical actionability is excluded.

##### Tie-Breaking Sequence

If two or more companies have the same Superperformance Potential score, apply the following sequence strictly:

1. Higher **Growth Drivers** score
2. Higher **Earnings** score
3. Higher **Competitive Position** score
4. Higher **Institutional Sponsorship** score
5. Higher **Company Quality** score
6. Higher **Overall Evidence Confidence**
7. Stronger verified Primary Superperformance Driver, comparing only:
   - magnitude;
   - durability;
   - company specificity;
   - economic transmission;
   - evidence strength.

If still indistinguishable:

**TIE**

Do not manufacture precision.

##### Driver Tie-Break Rule

Qualitative driver comparison may break a true score tie only.

It may not override a higher Superperformance Potential score unless a Stage 3 inconsistency is identified and sent back for correction.

##### Advancement-Path Exclusion From Tie-Breaking

Do not use any of the following as an additional tie-break:

- ESTABLISHED SUPERIOR GROWTH status;
- VALIDATED SUPERIOR INFLECTION status;
- presence of a Validated Fundamental Inflection;
- earlier identification of the opportunity;
- degree of conventional EPS lag;
- the fact that one company required the inflection pathway and another did not.

Any economic merit contained in those facts must already be reflected in Stage 3 Earnings, Growth Drivers, Competitive Position, Company Quality, Superperformance Potential, or confidence.

---

#### 6. Company Quality Ranking

Rank all eligible companies independently from highest to lowest:

**Stage 3 Company Quality Score**

This ranking asks:

**Which qualified company is the strongest underlying business?**

Ignore valuation and technical actionability except where already legitimately reflected in Stage 3 Company Quality inputs.

##### Tie-Breaking Sequence

1. Higher **Competitive Position**
2. Higher **Earnings**
3. Higher **Earnings Quality**
4. Higher **Management & Governance**
5. Higher **Financial Strength**
6. Higher **Growth Drivers**
7. Higher **Company Quality Confidence**

If still indistinguishable:

**TIE**

Stage 2 Advancement Path is not a Company Quality tie-break.

---

#### 7. Investment Attractiveness Today Ranking

Rank all eligible companies independently from highest to lowest:

**Stage 3 Investment Attractiveness Today Score**

This ranking asks:

**Which qualified company currently offers the strongest fundamental expected-return proposition?**

It includes valuation and embedded expectations only to the extent already incorporated into Stage 3.

It excludes technical entry quality.

##### Tie-Breaking Sequence

1. Higher **Valuation** score
2. Higher **Growth Drivers** score
3. Higher **Earnings** score
4. Higher **Competitive Position** score
5. Higher **Financial Strength** score
6. Higher **Investment Attractiveness Confidence**

If still indistinguishable:

**TIE**

Stage 2 Advancement Path is not an Investment Attractiveness tie-break.

---

#### 8. Standardized Comparison Table

Sort the main comparison table by Superperformance Potential rank.

| Rank | Company | Path | SP | CQ | IA | Earnings | EQ | Financial | Valuation | Institutional | Flow | Competitive | Growth | Management | Confidence |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---|---:|---:|---:|---|
| | | | | | | | | | | | | | | | |

Path:

- **EST** = ESTABLISHED SUPERIOR GROWTH
- **VSI** = VALIDATED SUPERIOR INFLECTION

The Path column is for transparency only.

Do not calculate an overall average or additional composite score.

The three Primary Scores represent different concepts and must remain separate.

Do not sort or rank based on Path.

---

#### 9. Relative Ranking Explanation

For each company in the Superperformance Potential Ranking identify:

**Primary Relative Strength** - the existing Stage 3 factor that most supports its position relative to the qualified universe.

**Primary Relative Weakness** - the existing Stage 3 factor that most limits its position relative to the qualified universe.

Do not create new investment arguments.

For every company except the last-ranked company, answer:

**Why Above Next Company:** [one concise, evidence-based reason]

The reason should normally refer to the decisive existing score or validated driver difference.

Do not use advancement pathway as the reason.

Examples of invalid explanations:

- "Ranks higher because it is a validated inflection."
- "Ranks lower because it needed the inflection pathway."
- "Ranks higher because it is already an established grower."

If no defensible distinction exists:

**TIE**

---

#### 10. Risk Visibility

Stage 4 does not create a new risk score or modify ranking scores for qualitative risk impressions.

For each company display:

- Principal Risk
- Short Thesis Strength
- Overall Short Interest Position
- Overall Evidence Confidence
- Primary Thesis Invalidation Condition

For transparency, also display:

- Stage 2 Advancement Path

For a VALIDATED SUPERIOR INFLECTION company, Stage 4 may additionally display:

- Validated Fundamental Inflection

but only as descriptive context.

A high-ranked company may still have greater fundamental risk than a lower-ranked company.

That risk remains visible but does not alter the ranking unless it has already changed the Stage 3 scores or qualification.

If Stage 4 identifies an apparent thesis-breaking contradiction not reflected in Stage 3, do not independently downgrade the company.

Mark:

**NEEDS STAGE 3 REFRESH**

and temporarily exclude it until the inconsistency is resolved.

##### Pathway-Contradiction Rule

If Stage 4 notices an apparent inconsistency between:

- a company's Stage 2 Advancement Path;
- its Stage 3 scores;
- its Final Qualification;
- or its inflection-validation fields;

do not reinterpret the thesis.

Return the company to Stage 3 for consistency review.

---

#### 11. Opportunity-Cost Check

After ranking, test adjacent positions in the Superperformance Potential Ranking.

For each adjacent pair ask:

**If only one of these two companies could occupy the higher fundamental-priority position, what verified Stage 3 evidence justifies the difference?**

Acceptable reasons include:

- stronger Growth Drivers;
- stronger Earnings;
- stronger Competitive Position;
- more constructive Institutional Sponsorship;
- stronger Company Quality;
- higher Evidence Confidence;
- stronger Primary Superperformance Driver when permitted by the tie-break rules.

Unacceptable reasons include:

- advancement pathway;
- earlier inflection identification;
- perceived optionality not represented in Stage 3 scores;
- qualitative preference for mature versus early-stage growth;
- technical setup.

Do not use generic language such as "better overall opportunity."

This check validates the ranking.

It does not create a new score.

---

#### 12. Ranking Updates

Recalculate the complete active ranking when:

- a new company becomes QUALIFIED;
- a qualified company is removed;
- a Stage 3 Primary Score changes;
- a Stage 3 Supporting Score changes in a way that affects a tie;
- a Stage 3 qualification changes;
- a company receives a refreshed Stage 3 handoff after a material thesis update.

A change in Stage 2 Advancement Path alone does not alter ranking unless Stage 3 is subsequently refreshed and the standardized outputs change.

Previous rank is historical information only.

Do not anchor a company to its prior position.

When updating an existing ranking report:

**Previous Rank / New Rank / Change / Reason**

Rank changes must result from changed Stage 3 inputs or changed composition of the qualified universe, not from a desire to create movement.

---

#### 13. Technical Actionability Separation

Stage 4 fundamental ranking must remain independent of technical actionability.

Do not use:

- current chart structure;
- distance from highs;
- overhead supply;
- entry proximity;
- setup maturity;
- breakout status;
- stop distance;
- risk-reward;
- volume confirmation;
- current market timing;
- short-term momentum.

These belong to the separate technical/actionability process.

If the user requests Watchlist Priority and valid technical inputs are available, perform that as a **separate technical prioritization output**.

Do not modify the Stage 4 fundamental rankings.

If technical inputs are unavailable:

**Watchlist Priority: NOT ASSESSED - TECHNICAL INPUT REQUIRED**

---

#### 14. Required Output

##### A. Master Superperformance Potential Ranking

| Rank | Company | Path | SP | CQ | IA | Confidence | Primary Driver | Principal Risk |
|---:|---|---|---:|---:|---:|---|---|---|
| | | | | | | | | |

Path is transparency metadata only.

##### B. Company Quality Ranking

| Rank | Company | CQ |
|---:|---|---:|
| | | |

##### C. Investment Attractiveness Today Ranking

| Rank | Company | IA |
|---:|---|---:|
| | | |

##### D. Supporting Comparison

| Company | Earnings | EQ | Financial | Valuation | Institutional | Flow | Competitive | Growth | Management |
|---|---:|---:|---:|---:|---:|---|---:|---:|---:|
| | | | | | | | | | |

##### E. Risk and Pathway Visibility

| Company | Path | Principal Risk | Short Thesis | Overall Short Interest Position | Evidence Confidence |
|---|---|---|---|---|---|
| | | | | | |

If Path = VSI, optionally add:

**Validated Fundamental Inflection:** CONFIRMED

Do not create a separate VSI ranking.

##### F. Relative Ranking Explanation

For every company:

**Rank:**  
**Primary Relative Strength:**  
**Primary Relative Weakness:**  
**Why Above Next Company:**  

For the final company use:

**Why Above Next Company: N/A**

##### G. Ranking Changes

If this is an update rather than the first ranking:

| Company | Previous Rank | New Rank | Change | Reason |
|---|---:|---:|---:|---|
| | | | | |

##### H. Technical Priority

**Watchlist Priority: NOT ASSESSED - TECHNICAL INPUT REQUIRED**

unless a separate technical prioritization has been explicitly requested and valid technical inputs are available.

---

#### 15. Final Ranking Challenge

Before finalizing verify:

1. Is the #1 Superperformance company actually the highest according to the defined score and tie-break rules rather than narrative preference?
2. Have Superperformance Potential, Company Quality, and Investment Attractiveness Today remained separate?
3. Has any company been rescored or requalified inside Stage 4?
4. Has technical actionability influenced a fundamental ranking?
5. Can every non-tied adjacent SP ranking difference be explained by existing Stage 3 evidence?
6. Has any material inconsistency been sent back to Stage 3 rather than silently repaired here?
7. Has Stage 2 Advancement Path remained contextual metadata rather than a ranking factor?
8. Has any VALIDATED SUPERIOR INFLECTION company received an explicit or implicit bonus?
9. Has any VALIDATED SUPERIOR INFLECTION company been penalized merely because conventional EPS confirmation lagged?
10. Has any ESTABLISHED SUPERIOR GROWTH company been favored merely because its earnings evidence matured earlier?

If two companies cannot reliably be distinguished under the rules:

**Allow a tie.**

---

#### 16. Scope Boundary

Stage 4 performs comparative ranking only.

Do not:

- repeat Stage 1 research;
- repeat Stage 2 research;
- rebuild the investment thesis;
- reinterpret the Stage 2 Advancement Path;
- revalidate the Fundamental Inflection;
- rescore Stage 3 judgments except for an obvious mechanical correction;
- alter qualification because a company ranks poorly;
- create a new overall composite score;
- create a separate ranking for inflection candidates;
- perform technical entry analysis;
- perform position sizing or portfolio allocation.

##### Methodology Consistency Rule

Apply the same Stage 4 ranking rules to all QUALIFIED companies regardless of Stage 2 Advancement Path.

Do not create:

- an inflection bonus;
- a mature-growth premium;
- a pathway-specific tie-break;
- a pathway-specific ranking;
- an analyst override based on how the company qualified.

If a pathway-related inconsistency appears material, return the company to Stage 3.

---

#### Final Rule

**Stage 4 ranks the standardized outputs of qualified companies. It does not rewrite them.**

The master fundamental ranking is **Superperformance Potential**.

Company Quality and Investment Attractiveness Today remain separate rankings.

**ESTABLISHED SUPERIOR GROWTH and VALIDATED SUPERIOR INFLECTION are treated identically once Stage 3 has classified the company as QUALIFIED.**

Advancement path is transparent metadata only.

It does not affect ranking.

Technical actionability remains separate from all three fundamental rankings.
