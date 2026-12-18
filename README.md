# Stocks-Journ./Quali.
Personal stock research, trade planning and journal system for classification, risk management, position sizing and post-trade review.

Stocks-Journ./Quali. is a personal stock research and trading methodology for classifying setups, planning risk and reviewing executed trades. This public reference implementation provides a versioned methodology for ChatGPT and Codex. A user may configure their own private journal and broker evidence separately. No live journal link, account data or actual trade records are provided.

## Repository layout

| Path | Role |
| --- | --- |
| `AGENTS.md` | Routes requests and governs journal authorization, reconciliation and validation. |
| `CLASSIFICATION.md` | Defines historical classification and the S0 through S4 research workflow. |
| `TRADING.md` | Defines risk/reward, sizing, stops, PP, entry preparation and post-trade review, including MAE and MFE. |
| `research/` | Holds research notes suitable for publication. |
| `archive/SC-2.5/` | Holds explicitly retired reference material. Exclude this directory when loading active instructions. |
| `data/`, `journal/` | Reserved for local working data. Git ignores their contents by default. |

The three root Markdown files define the commands, formulas and decision rules. [EVIDENCE.md](EVIDENCE.md) governs the authorized private research evidence store; [ROADMAP.md](ROADMAP.md) tracks deployment and testing.

## Use from Codex and ChatGPT

Use a pinned revision of this repository as a versioned methodology reference. Resolve and record the commit; read the relevant files from that same revision. Project attachments are fallback snapshots, never independent authorities. In Codex, open the repository to maintain the files. In a ChatGPT chat with GitHub enabled, ask it to read the root README and the relevant methodology files from the same revision. Ask it to identify any missing file before applying the workflow.

## Using the methodology

Start each request with the ticker, market, relevant date and intended task. For historical work, specify the information cutoff and timezone. Example requests:

- “Classify NVDA as of the US close on 10 November 2026 using only information available by that close.”
- “Calculate planned risk/reward and position size using this entry, initial stop, target, risk budget and account currency.”
- “Reconcile these IBKR executions against your configured private Google Sheets journal and list discrepancies for review.”

For reproducibility, record the methodology commit, analysis date, source and data timestamp alongside the result. Consult the active files for FX conversion, actual fees and gap-through-stop handling. Flag an undefined treatment before calculating a result that depends on it.

## Repository data boundaries

Commit methodology and deliberately anonymized or synthetic examples only. Keep persistent research evidence in a private local store outside this repository. The public release includes a local validation engine and synthetic regression tests only; it does not include remote ingestion or publication tooling. Do not commit restricted vendor data. Keep live holdings, watchlists, trades, broker exports, credentials and account identifiers outside tracked content. Review staged changes before committing. Git ignore rules apply to untracked files; they cannot remove data from earlier commits.

## Migration check

Before retiring an older project, compare its commands, inputs, decision rules and output formats against the three active files. Test a historical classification, a risk calculation and a journal reconciliation. If retiring SC 2.5, also verify each research stage and the six-line quick check independently. Archive individual resources only after their replacement has been verified.
