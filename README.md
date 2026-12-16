# Job Finder App

[![Offline Regression Checks](https://github.com/asteroidcrib729/job-finder-app/actions/workflows/tests.yml/badge.svg)](https://github.com/asteroidcrib729/job-finder-app/actions/workflows/tests.yml)
[![Security Scans](https://github.com/asteroidcrib729/job-finder-app/actions/workflows/security.yml/badge.svg)](https://github.com/asteroidcrib729/job-finder-app/actions/workflows/security.yml)
[![Automated Pipeline](https://github.com/asteroidcrib729/job-finder-app/actions/workflows/job_finder.yml/badge.svg)](https://github.com/asteroidcrib729/job-finder-app/actions/workflows/job_finder.yml)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)

I built Job Finder App to discover graduate and junior software engineering opportunities in Karachi and Pakistan-eligible remote roles, evaluate each listing against my structured résumé profile, and deliver explained alerts to Discord every three hours via GitHub Actions.

```mermaid
flowchart LR
    S["Sources<br/>JobSpy · SerpApi · Rozee<br/>Recruiter Posts · Remote Feeds"] --> N["Normalizer &<br/>Deduplicator"]
    N --> E["Adaptive LinkedIn &<br/>Employer Enrichment Queue"]
    E --> M["Profile Matcher 2.1<br/>Qualified · Review · Rejected"]
    M --> J["Persistent JSON State<br/>data/seen_jobs · discovery · quota"]
    J --> D["Discord Webhook<br/>Cards & 5-Job Digests"]
```

![Redacted Discord job alert and review digest preview](docs/assets/discord-digest-preview.png)

## At a Glance

| Area | Verified Capabilities |
| --- | --- |
| **Sources** | LinkedIn, Indeed, Google Jobs (SerpApi), Rozee.pk, LinkedIn recruiter posts (DDGS Yahoo/Brave/DuckDuckGo), Remotive, We Work Remotely, plus Greenhouse/Lever exact-URL fallback |
| **Matching** | Deterministic Matcher 2.1 separating 5 months of internship evidence (`Next.js`/`React`/`TypeScript`/`Node.js`, `Python`/`Django`/`Flask`) from listed skills and `0` professional months |
| **Classification** | `Qualified` (individual blue cards), `Review` (5-job amber digests for missing pay/date/eligibility or 1-year stretch), `Rejected` (seniority, incompatible location, unsupported stack, stale/closed) |
| **Deduplication & State** | Canonical URL + native source ID merging, 3-way Git state reconciliation, atomic `.bak` backups, `wait=true` Discord receipts, and rolling 31-day SerpApi credit guard |
| **Quality & Security** | Python 3.14.7 + `uv 0.13.16`, **152** offline unit tests, **54/54** synthetic benchmark cases, Ruff, Pyrefly, `uv audit`, CodeQL (`security-extended`), and dependency review |

## Quick Start & Verification

Requires [Astral uv](https://docs.astral.sh/uv/getting-started/installation/) **0.13.16** and Python **3.14.7** (pinned in `.python-version` and [pyproject.toml](pyproject.toml)):

```powershell
uv python install
uv sync --locked
uv pip check
uv run --locked ruff check src tests
uv run --locked pyrefly check
uv run --locked python -m compileall -q src tests
uv run --locked python -m unittest discover -s tests -v
uv run --locked python -m job_finder.evaluation.benchmark tests/fixtures/matching.json
```

Run offline evaluation or live scraping without modifying job history or sending Discord messages:

```powershell
# Offline replay of saved run evidence (no network calls, no state writes)
uv run --locked python -m job_finder --replay .local/output/latest/run.json --report-dir .local/output/replay

# Live scrape and report without Discord sends or job-state writes
uv run --locked python -m job_finder --dry-run

# Production run (requires DISCORD_WEBHOOK_URL; SERPAPI_API_KEY optional/configured for Google Jobs)
uv run --locked python -m job_finder
```

## Repository Structure

```text
config/                  Operational defaults (config.yaml) & candidate-profile.yaml
src/job_finder/          Importable Python package (uv_build)
  application/           Pipeline orchestration and run-health classification
  configuration/         Validated YAML loader and instance-root path resolution
  scrapers/              JobSpy workers, SerpApi quota guard, Rozee, feeds & enrichment queue
  filtering/             Matcher 2.1 constraints, experience/salary/geo parsing & ranking
  notifiers/             Discord cards/digests with bounded retries and receipts
  storage/               Atomic JSON state, backups, recovery & 3-way Git reconciliation
  automation/            Actions runner and explicit failure signaling
  diagnostics/           Read-only Discord receipt lookup and search probes
  evaluation/            Synthetic/user benchmark runner and local feedback CLI
tests/                   Offline regression suite and sanitized HTML/JSON fixtures
data/                    Tracked delivery, discovery, and SerpApi quota state + .bak files
docs/                    Detailed configuration, operations reference, and visual assets
.github/                 Automated pipeline, CI, security scans, and Dependabot
development-plans/       Historical audit, implementation records, and incident reports
```

## Documentation & Records

- **[Configuration & Source Reference](docs/CONFIGURATION.md)** — Full `config/config.yaml` table, matching rules, enrichment queue, and SerpApi credit limits.
- **[Operations, Recovery & GitHub Actions](docs/OPERATIONS.md)** — Discord delivery, `.bak` backup recovery, relevance feedback CLI, workflow modes, and exit codes.
- **[CONTRIBUTING.md](CONTRIBUTING.md)** — Contributor workflow, dependency management, and Git identity conventions.
- **[Development Records](development-plans/MEMORY.md)** — Audit register ([ISSUES.md](development-plans/ISSUES.md)), solutions ([SOLUTIONS.md](development-plans/SOLUTIONS.md)), and live verification evidence.

## License

Original source code and documentation are licensed under the [Apache License 2.0](LICENSE). See [NOTICE](NOTICE) for attribution details; third-party dependencies and externally sourced job listings retain their own terms.
