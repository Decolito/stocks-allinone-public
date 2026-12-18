# Stocks-Journ./Quali. | RR, profit protection and trade review

Use this file for reward-to-risk, position sizing, profit protection and post-trade metrics. Follow [AGENTS.md](AGENTS.md) for an authorized journal update. Give the requested numerical line first. Preserve supplied price precision and calculate at full precision. Display calculated ratios, percentages and cash amounts to two decimals and whole-share sizes as integers.

## Inputs and conventions

| Input | Meaning |
|---|---|
| `RR E S T` | Entry, stop and target. Default direction is long. For initial RR, the stop is the original stop `S0`. |
| `RR E S0 T Low High` | Initial RR with actual holding-period low and high. |
| `PP E S T [shares]` | Profit protection for an existing long. `S` is the protective stop and supplied shares are the actual remaining shares. |
| `PP E S T [shares] current P` | Profit protection with current price `P` for giveback, remaining upside and forward RR. |
| `MAE` or `MFE` with a Trade Key or other unique trade reference | Review the requested holding-period excursion using the actual initial fill, original stop and verified price path. Accept actual lows/highs and original risk inputs when supplied directly. |
| `Supply distance from <entry> to <supply>` or `Support distance from <entry> to <support>` | Calculate the percentage distance to one or both specified chart levels. |

In a trade-calculation request, three bare prices are valid. For a long, `S < E` routes to initial RR, `S = E` to breakeven-stop management and `S > E` to profit protection. With the established protective-stop shorthand the fourth bare value is actual remaining shares. With an initial stop below entry, five bare numbers mean `E S0 T Low High`. Require labels for other or ambiguous extra inputs. Use short formulas only for a confirmed short. Require positive prices and put the target on the correct side of entry and, for long PP, above the protective stop. Flag invalid levels.

The historical shorthand model uses reference capital of `500,000`, a gross position-value cap of `7,500`, a modeled risk budget of `900`, and a single `3.00` total fee allowance per completed scenario. These values are in the price currency. The `900` ceiling applies to aggregate portfolio risk. For live sizing, use confirmed limits, actual fees when supplied, and a documented currency conversion where required. State the fee convention when actual fees are used. When open positions exist, size to the remaining portfolio risk capacity using documented open-position risk and any explicit trade allocation. Assert portfolio-level compliance only with the requisite position and risk evidence. When required live sizing inputs are missing, return price-based results and `n/a` for affected size or cash values, identifying the missing input.

## Initial RR and size

1. For a long, require `S0 < E < T`. Risk per share is `E − S0` and reward per share is `T − E`. For a short, require `T < E < S0`. Risk per share is `S0 − E` and reward per share is `E − T`.
2. Gross `RR = reward per share / risk per share`. Stop distance and target distance are `100 × risk per share / E` and `100 × reward per share / E`.
3. `MP = floor(position cap / E)`. At that capital-based size, `TR = MP × risk per share + applicable fees` and `R = MP × reward per share − applicable fees`. If the cap permits zero shares, both cash outcomes are zero. For a specified actual share count, use it for the requested actual-size estimate. `TR` is modeled currency at risk and the output field `R` is estimated cash profit at target. The journal’s `Result (R)` is measured in original risk units.
4. Show the full modeled `TR`. If it exceeds the budget, give a second line with the budget and the largest whole-share size that fits both limits. With fixed fees use `max(0, min(MP, floor((budget − fees) / risk per share)))`. With variable fees evaluate the applicable fee at each candidate share count and find the largest eligible size. Use that capped size for an explicitly risk-budgeted trade scenario. State when zero shares fit. For historical shorthand without a trade allocation or open-risk evidence, show the capital-based estimate with its full modeled risk and identify the budget as modeled.
5. For setup assessment, the preferred initial stop distance is at most `4%`, the maximum is `7%`, and minimum initial RR is `2.00`. Use chart-derived invalidation for the stop and a technically justified target. Evaluate the supplied prices as entered and report which constraints fail. Keep the original inputs and state any sized alternative explicitly.

For an RR-only request, return this single line with no currency symbols. Add a second line only for an exception requiring explanation.

```text
RR <E> <S0> <T> = <RR> <stop%> <target%> MP <shares> TR <cash loss> R <net cash reward>
RR 5.60 5.38 6.00 = 1.82 3.93% 7.14% MP 1339 TR 297.58 R 532.60
RR 25.00 23.96 29.00 = 3.85 4.16% 16.00% MP 300 TR 315.00 R 1197.00
```

With the model settings, `RR 18.70 1.85 21.50` has `MP 401` and `TR 6759.85`. A budget of `900` permits 53 shares under those assumptions.

## Profit protection and breakeven

Use `PP E S T [shares]` for an existing long with `E < S < T`. Use actual remaining shares when supplied, or `MP` from the position cap as the modeled size. `LockedGain = 100 × (S − E) / E` and `MaxUpside = 100 × (T − E) / E`. `LockedProfit = (S − E) × shares − fees` and `R = (T − E) × shares − fees`. Use `n/a` for affected cash outcomes if the required size or fees are unavailable. These scenarios assume execution at the supplied prices. Gaps, slippage and execution costs can change realized results.

```text
PP <E> <S> <T> = LockedGain <gain%> MaxUpside <upside%> MP <shares> LockedProfit <cash profit> R <net cash reward>
PP 23.46 24.13 26.00 200 = LockedGain 2.86% MaxUpside 10.83% Shares 200 LockedProfit 131.00 R 505.00
```

Use `Shares` and include the input share count when actual remaining shares are provided. With explicit `current P`, give `P − S` as giveback and `T − P` as remaining upside, both per share and as percentages of `P`. `Forward RR = (T − P) / (P − S)` only when `S < P < T`. Flag `P ≤ S` or `P ≥ T` and use `n/a` for forward RR. Use the technically justified protective stop for this analysis.

When `S = E`, the gross stop-price gain is zero before fees and slippage. The modeled net outcome at that stop is `−fee`. Report conventional RR against the current stop as `n/a` and retain the historical Initial RR from `S0`.

Keep `S0` immutable. Record `S1`, `S2`, subsequent revisions and the latest protective stop `SP` as separate management events with the effective date and time when available. Use `S0` for historical Initial RR, MAE/MFE and realized R. Use `SP` for locked profit and, with `P`, for forward RR. Record calculated trade scenarios as estimates and realized outcomes only from execution evidence.

## Holding-period MAE and MFE

Use actual observed prices from the holding window. For the shorthand, require positive holding-period prices and `Low ≤ High` when both are supplied. Apply the original initial entry and require positive original risk per share for R multiples.

| Direction | Signed adverse move | Signed favorable move | Initial risk per share |
|---|---|---|---|
| Long | `min(0, Low − E)` | `max(0, High − E)` | `E − S0` |
| Short | `min(0, E − High)` | `max(0, E − Low)` | `S0 − E` |

For percent, divide the move by `E` and multiply by 100. For R, divide by original risk per share. MAE is zero or negative and MFE is zero or positive in the standard output and journal. The unsigned adverse magnitude in older reports is `abs(MAE)`. Use zero only when the observed series supports no excursion in that direction. For an excursion request with a missing low or high, mark the corresponding result `N/A (price data not supplied)`. Use the observed side when it is independently supported. Label open-trade values provisional (to date) and verified closed-trade values final. Stop revisions leave the original entry and initial risk as the basis.

Append ` | MAE <signed%> (<signed R>) MFE <signed%> (<signed R>)` to the RR line. The example uses observed low `2.82` and high `3.14`.

```text
RR 2.935 2.76 3.25 = 1.80 5.96% 10.73% MP 2555 TR 450.13 R 801.83 | MAE -3.92% (-0.66R) MFE +6.98% (+1.17R)
```

## Journal handoff

- **Locations and plan.** Calculate long supply distance as `100 × (supply − entry) / entry` and support distance as `100 × (entry − support) / entry`. Use meaningful support or invalidation and the first meaningful overhead supply, including daily and 1-hour structure. Flag levels on the unexpected side of entry. Keep these distances distinct from stop and target distances. On request to log a plan, use `Prepared trades` for planned entry, stop, target, setup, entry type, thesis and `RR Detail`. Retain the plan in force at entry and link dated analysis when available.
- **Actual entry.** Match the parent by immutable `Trade Key` and corroborate any fallback match with unique ticker, fill time and broker evidence. Use the actual initial entry and shares. Use quantity-weighted initial fills that complete the same initial order when supported by broker evidence. Track later adds separately. Record the original stop and target when documented and calculate `Initial RR` from those inputs and the actual entry. Preserve the planned `RR Detail` and dated analysis in the parent notes. If the original stop or target conflicts with planning evidence, verify the discrepancy and document any correction. Journal labels come from [CLASSIFICATION.md](CLASSIFICATION.md) and entry-date evidence. Additional classifications from a separate analysis belong in source notes. The verified execution workflow uses long-trade actions. Short execution accounting requires explicit support for shorts in the applicable journal workflow.
- **Final exit.** Confirm the reconciled position is flat and count one trade per parent. Record exit date, exit reason, MAE, MFE, Result (R) and review notes when supported. Exit Reason values are `Stop`, `Target`, `Technical`, `VPA`, `Time`, `Protective`, `Discretionary`. Use `Technical` for a level or structure violation that invalidates the trade. Use `VPA` for an exit driven by volume-price behavior while structure remains technically valid. Rule Violation values are `None`, `Entry`, `Stop`, `Position Size`, `Exit`, `Setup`, `Market`, `Add`.
- **Realized R.** For a simple fully closed trade, divide realized P/L by original cash risk, `actual initial shares × initial risk per share`. Use the journal’s fee convention and state the P/L basis when it affects comparability. Include all reconciled partial exit fills. For later adds preserve the parent `Result (R)` unless the risk and stop at each add are documented and the journal’s combined-risk method is established. For a complete, flat execution chain, `Effective Return %` uses `(total sell value − total buy value) / total buy value`. Flag incomplete chains and keep the established parent return summary. Preserve existing verified values, and leave a new field blank with the evidence gap documented when the stop, fills, risk or price path is insufficient.

### Verify MAE and MFE on newly closed trades

1. From reconciled executions, establish the first entry and final exit timestamps, instrument and exchange. Normalize timestamps to a common timezone. Confirm actual initial entry and `S0` from the parent and dated evidence.
2. Prefer IBKR historical highs/lows for the holding window. Use a timestamped bar or trade export to fill a gap. Match the instrument, sessions and split basis to the fills. Include extended-hours data when the holding window covers those sessions and data are available.
3. Use execution prices and observed prices while the position was open, from first fill through final exit. Check both boundary bars for observations outside the holding window and use finer data for portions straddling a fill. With daily-only, ambiguous boundary bars or incomplete session coverage, record the estimate and limitation in `Notes` and leave the affected metric blank until verified. For trades with adds document that excursions use the original entry basis.
4. Write verified MAE and MFE as signed numeric R values in the parent row’s existing fields. In `Notes` include the low, high, first and last fill times, data source and resolution. Preserve verified existing values on repeat runs. Read back the saved Trade Key, signs and values, and report reviewed trades and missing evidence.

## Weekly entry preparation

Prepare one proposed trade per ticker using the weekly chart for Weinstein Stage and larger structure and the 1-hour chart for levels, trigger and confirmation. Use the supplied regime or verify it at the appropriate cutoff. Treat proposed entry, stop, target and sizing inputs as proposals. Mark fields pending when a required chart or input is missing. Evaluate a range setup independently of Weinstein Stage. A valid Stage 1 range-support setup can qualify as tactical, and a rising range needs evidence of a sustained advance for Stage 2.

Return one journal-ready row in this order. Ticker, Market Regime, Stage, Stock State, Structural Health, Qualification, Setup Family, Entry Type, Initial RR, Entry Price, Supply Distance %, Support Distance %, Support Level, Supply Level, Confirmation, Stop, Target, Position Size. Include supplemental risk and sizing calculations below the row, using the journal’s fee convention. Show gross values separately when useful. For example, `563 / 539 / 620` gives RR `2.375` (`2.38` displayed), stop `4.26%`, target `10.12%`, and at 13 shares gross risk `312` and gross reward `741`.

State the exact confirmation sought and whether it has occurred. End with **ENTER** when the setup meets the project’s criteria and required confirmation is observed, **WAIT** when evidence or confirmation is pending, or **REJECT** when the setup fails the criteria. Record the proposal in `Prepared trades` on explicit request. Record an executed trade after an actual fill is confirmed under [AGENTS.md](AGENTS.md).
