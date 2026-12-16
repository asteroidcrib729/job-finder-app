# Operations, State Recovery, and GitHub Actions

This document covers Discord delivery, persistent state recovery, local relevance feedback, and GitHub Actions automation. For setup and overview, see [README.md](../README.md).

## Discord delivery and persistent state

I store `DISCORD_WEBHOOK_URL` and `SERPAPI_API_KEY` in repository Actions secrets (or local environment variables).

```powershell
# Explicitly send one test message.
uv run --locked python -m job_finder --test-notify

# Normal discovery, delivery, and state persistence.
uv run --locked python -m job_finder
```

Delivery requests Discord confirmation (`wait=true`) and records per-job outcomes. Server/rate-limit retries are bounded; network timeouts are recorded as `uncertain` because Discord may have accepted the message.

- **`data/seen_jobs.json`:** Versioned journal storing seen IDs, legacy aliases, pending payloads, and message receipt IDs/timestamps. Atomic writes protect against interrupted saves; corrupt state halts dispatch rather than duplicating alerts.
- **`data/discovery_state.json`:** Stores successful query watermarks, retry/probe attempt timestamps, bounded 200-entry detail caches, and the unfinished LinkedIn enrichment queue. Failed attempts never advance successful-search watermarks.
- **`data/serpapi_usage.json`:** Append-only UTC reservation ledger enforced under an exclusive lock, including during live `--dry-run` runs.

### Backup recovery

Each state save retains the previous valid JSON in a sibling `.bak` file. Corruption stops dispatch without overwriting the backup. Export recovery candidates separately for inspection before replacing live state:

```powershell
uv run --locked python -m job_finder.storage.recover --backup data/seen_jobs.json.bak --output .local/output/recovered-delivery.json
uv run --locked python -m job_finder.storage.recover --kind discovery --backup data/discovery_state.json.bak --output .local/output/recovered-discovery.json
```

Compare recovery candidates against recent Discord receipts and Git history first so acknowledged alerts are not duplicated.

## Offline evaluation and relevance feedback

```powershell
# Fixed-date synthetic regression benchmark (54 cases).
uv run --locked python -m job_finder.evaluation.benchmark tests/fixtures/matching.json

# Offline replay against saved evidence (no scraping, no Discord, no quota writes).
uv run --locked python -m job_finder --replay .local/output/latest/run.json --report-dir .local/output/replay

# Live scrape and evaluation report without Discord sends or job-history writes.
uv run --locked python -m job_finder --dry-run
```

Reports write to Git-ignored `.local/output/latest/run.json` and `summary.md` (with emails and webhook URLs redacted). I record relevance judgments locally by copying a job ID from a card or report:

```powershell
uv run --locked python -m job_finder.evaluation.feedback label --job-id "ID_FROM_REPORT" --label relevant --note "Junior React role in Karachi"
uv run --locked python -m job_finder.evaluation.feedback export
uv run --locked python -m job_finder.evaluation.benchmark .local/output/user-benchmark.json --output .local/output/user-evaluation.json
```

Labels are `relevant`, `not_relevant`, or `uncertain`. Feedback defaults to `.local/output/feedback.json` and never alters delivery history.

## GitHub Actions and exit codes

All workflows in `.github/workflows/` invoke single CLI/module commands with no embedded scripts:

- **[job_finder.yml](../.github/workflows/job_finder.yml):** Runs on `17 */3 * * *` UTC and `workflow_dispatch` under the shared `job-finder-production` concurrency group (`cancel-in-progress: false`). Commits state changes only on the default branch using a temporary index for 3-way reconciliation (author: Faraz Hussain, committer: `github-actions[bot]`), retrying branch races up to three times and retaining recovery artifacts for 7 days on persistent failure. Uploads `.local/output/latest/` for 14 days.
- **[tests.yml](../.github/workflows/tests.yml):** Read-only CI running `uv sync --locked`, `uv pip check`, `ruff`, `pyrefly`, `compileall`, `unittest`, and `uv build --no-cache`.
- **[security.yml](../.github/workflows/security.yml):** Read-only weekly/push/PR scans running `uv audit --locked` and CodeQL (`security-extended`).
- **[dependency-review.yml](../.github/workflows/dependency-review.yml):** Blocks PRs introducing high/critical dependency vulnerabilities.
- **[discord_diagnostic.yml](../.github/workflows/discord_diagnostic.yml):** Read-only GET-only webhook/receipt verification (`src/job_finder/diagnostics/discord.py`).

CLI exit codes: `0` healthy/valid-empty/idle, `1` fatal configuration/state/persistence/delivery failure, `2` degraded source or partial-coverage outcome. In manual runs, `dry_run: true` skips Discord and job-state writes while preserving SerpApi quota accounting; `verification_sample: true` caps refresh/delivery to at most 3 jobs; `refresh_searches: true` bypasses listing intervals within configured request budgets.

## Dependency maintenance & environment details

- Python **3.14.7** (`.python-version`) and **uv 0.13.16** (`pyproject.toml`, `uv.lock`).
- Manage packages with `uv add`, `uv add --dev`, `uv remove`, or `uv lock --upgrade-package PACKAGE`.
- Export a requirements file if needed with `uv export --locked --no-dev --format requirements-txt --output-file .local/output/requirements.txt`.
- Standalone wheels resolve `config/` and `data/` via `JOB_FINDER_HOME`; personal files, caches, and builds stay in Git-ignored `.local/`.
