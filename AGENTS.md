# Agent Working Agreement

## Read before making changes

Treat the assigned issue or task brief and direct owner instructions as
authoritative for scope, acceptance criteria and non-goals. Read applicable
path-specific instructions and the relevant repository-owned guidance on
[usage](README.md), [development and contributions](CONTRIBUTING.md),
[architecture](docs/ARCHITECTURE.md) and [security](SECURITY.md).

## Scope and implementation

- Use one issue branch and one pull request for issue-led work. Make the
  smallest complete change that meets the task. Keep unrelated refactoring and
  speculative infrastructure out of the change.
- Preserve Python 3.12, the locked `uv` workflow and the repository’s test and
  contribution conventions. Use the existing commands and checks in the
  [contribution guide](CONTRIBUTING.md).
- Preserve fail-closed validation of model-supplied SQL, restricted read-only
  SQLite execution, workbook and query resource bounds, exact micro-USD
  arithmetic, and complete source-cell evidence reconciliation in the same
  read snapshot. Follow the [architecture contracts](docs/ARCHITECTURE.md).

## Verification and permissions

- Use synthetic data for tests and demonstrations. Preserve the
  [offline CI controls](.github/workflows/offline.yml), including removal of
  provider credentials and the Python network guard. Keep live model calls
  outside offline verification.
- Obtain explicit owner authorisation for GitHub writes, publication, live model
  use and other consequential operations. Verify the authorised GitHub account
  before remote writes. Keep credentials and private data out of commits,
  verification evidence and public reports. Follow the private reporting
  process in [SECURITY.md](SECURITY.md).
- Report the checks actually run, their outcomes and any limitations. Follow the
  independent review and owner acceptance expectations in [REVIEW.md](REVIEW.md).
