# Implementation roadmap

## Infrastructure
- [ ] Configure a private journal and private local evidence store independently.
- [ ] Pin methodology revisions and verify stage handoffs.
- [ ] Run deterministic evidence regression tests.
- [ ] Verify storage permissions, replay behavior and source/cutoff eligibility before any write.

## Quality assurance
- [ ] Freeze 30–50 historical cases and source snapshots with appropriate permissions.
- [ ] Check stage decisions, handoffs, gates, citations, token usage and tool calls.
- [ ] Require zero cutoff violations and unsupported material facts; verify mechanical formulas and output formats.

## Efficiency
- [ ] Collect eligible dated observations in the separately authorized private evidence store.
- [ ] Implement deterministic RR, sizing, indicators, market regime, S3 weights and S4 sorting.
- [ ] Compact handoffs without dropping required fields; validate schemas.
- [ ] Implement incremental reassessment and invalidation.

## Journal automation
- [ ] Verify relevant broker accounts using real execution-level evidence in private storage.
- [ ] Pass native Sheets validation and duplicate replay.
- [ ] Obtain explicit authorization before enabling unattended writes.

## Calibration and performance
- [ ] Calibrate seven-field classification and S3 supporting scores.
- [ ] Link research and private journal outcomes without changing entry rules.
- [ ] Measure expectancy, MAE/MFE, drawdown and out-of-sample performance.
