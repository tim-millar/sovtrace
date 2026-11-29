# ADS installation

[SOVTrace #16](https://github.com/tim-millar/sovtrace/issues/16) installs a minimal
Agentic Developer Setup (ADS) integration following the
[merged assessment](ads-adoption-assessment.md). Both source checkouts were
clean and matched the GitHub default branches at the start of the transaction.

| Source | Revision |
| --- | --- |
| ADS 0.1.0 | `4e60a3e97622194d8218eba72763588507cc9f24` |
| SOVTrace | `902bec839d108e42ddec380a513abab5c9de8343` |

The owner authorised adapting `baseline/AGENTS.md` and `baseline/REVIEW.md` for
MIT distribution in SOVTrace and reviewed the exact specialised contents and
adapter selection. The selected baselines contained no identified third-party
material that restricted that reuse.

## Adoption

ADS applied the reviewed `adopt_adapters` v2 plan
`sha256:ea0d62b0109ba4df75cc20b89215a2f7a03d59cc3bdde5ac333bff9e19dd56bb`
with `--accept-plan-id`. Planning, applicability checks and dry-runs passed.
Preview failed with the encoding error below. The owner accepted the
independently reviewed complete file diffs and three verified content hashes,
together with the successful check and dry-run, as equivalent review evidence.

The result was `applied_unvalidated`. ADS inspection found valid
[canonical v2 metadata](../../.agent-framework/adoption.yml), the explicit
`ecosystem/python` 1.0.0 selection at repository scope and both reviewed files
in sync. [AGENTS.md](../../AGENTS.md) (`agent_instructions`) and
[REVIEW.md](../../REVIEW.md) (`review_policy`) are specialised and retain
their baseline provenance. All three installed files matched the approved
bytes and modes. The plan installed zero command bindings, and ADS executable
validation was left unused.

SOVTrace retains ownership of its contribution and architecture guides, locked
`uv` workflow, checks, CI, security workflows and release settings.

## Verification

The [offline workflow](../../.github/workflows/offline.yml) commands passed on
macOS arm64 with Python 3.12.10 and uv 0.12.7. The check environment used
`UV_OFFLINE=1`, removed provider credentials and loaded the workflow's Python
network guard.

- `uv run --locked` passed for `ruff check .`, `ruff format --check .`, `pyright`
  and `pytest -q` (1,445 passed, 18 skipped, 68 subtests passed).
- Both CLI smoke checks, both `scripts/demo.py` formats and
  `scripts/case_study_demo.py` passed. `scripts/verify_synthetic.py --offline`
  passed all 14 fixtures and 80 question outcomes with zero live provider calls.
- The [security workflow](../../.github/workflows/security.yml) checks passed
  locally. Checksum-verified Gitleaks 8.30.1 found no leaks in the full fetched
  history plus the installation changes. All 14 scanner and 17 isolated
  dependency-audit control tests passed, including the integrations skipped
  by offline pytest. The hash-pinned pip-audit 2.10.1 workflow checked all 29
  applicable locked registry packages with no vulnerability or adverse status.
  `pyproject.toml` and `uv.lock` matched the starting revision.

## ADS finding

At the pinned ADS revision, preview can fail with
`Encoding::CompatibilityError` when a reviewed UTF-8 component contains
a non-ASCII character. The approved `AGENTS.md` contains a curly apostrophe.
[Preview rendering](https://github.com/tim-millar/agentic-developer-setup/blob/4e60a3e97622194d8218eba72763588507cc9f24/lib/agentic_developer_setup/adoption/preview.rb#L74)
joins a raw-byte diff with UTF-8 preview text. The expected result is a
complete readable diff that preserves the reviewed text. The pinned ADS
source and approved plan remained unchanged.
