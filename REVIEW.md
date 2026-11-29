# Repository Review Policy

## Objective and scope

Prioritise high-confidence, actionable correctness, security and contract
violations introduced by, exposed by or materially interacting with the
requested change. Use the issue and owner instructions for scope and the
applicable [agent instructions](AGENTS.md),
[architecture](docs/ARCHITECTURE.md) and [security policy](SECURITY.md) for
repository contracts. Omit unrelated hardening, refactoring and speculative
findings.

## SOVTrace contracts

When the change touches these areas, check that:

- Workbook admission enforces resource bounds before eager parsing, inference
  or database publication. Unsupported structure and conflicting records fail
  closed.
- SQL proposals undergo local validation before restricted, read-only SQLite
  execution. Query and evidence budgets and fail-closed outcomes still hold.
- Counts and listings use logical assets. Verified duplicate records retain
  their physical provenance. Valuations and thresholds use exact micro-USD
  arithmetic and preserve the distinction between missing data and zero.
- A verified answer reconciles complete, original source-cell evidence in the
  same read snapshot. Missing, inconsistent or over-budget evidence causes
  explicit failure.
- Provider access respects the documented data boundaries and offline
  verification uses synthetic data with credential and network guard controls.

## Findings and acceptance

Mark material defects **Important** and give the location, violated contract,
credible failure and a bounded direction for a fix. Distinguish observed
behaviour from inference, uncertainty and suggestions. Use **Nit** sparingly for
optional low-impact observations. Report any material limits on the review.

Implementation requires independent technical review. The owner explicitly
accepts the change before merge.
