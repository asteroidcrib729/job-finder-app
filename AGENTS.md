# Project history and agent memory

Last updated: **2026-12-16**. This file is the repository-local handoff record and conventions guide for Job Finder App. Detailed dated history is archived in [development-plans/CHRONOLOGY.md](development-plans/CHRONOLOGY.md) and individual milestone records in `development-plans/`.

## Reading this archive

The current conventions below govern new work. At the start of repository work, check the working tree, current configuration, and relevant history before relying on this record. After a meaningful change, record the date, purpose, implementation, validation evidence, and remaining limits here and in `development-plans/`. Secrets, resume contents, raw personal reports, and webhook URLs never belong in this archive. A successful push, a successful hosted check, and demonstrated production behavior remain separate facts.

## Current project and operating conventions

- **Owner and purpose:** Faraz Hussain; graduate/junior software opportunities aligned with his qualifications and internships. Local searches target Karachi; remote searches consider Pakistan eligibility and prefer USD compensation. The structured profile separates demonstrated internship evidence from listed skills.
- **Architecture:** Python JobSpy/custom adapters, GitHub Actions, persistent repository JSON, and Discord. Preserve this architecture while improving retrieval, matching, and delivery reliability.
- **Runtime:** exact Python **3.14.7**, uv **0.13.16**, root `.venv`. `.python-version`, `pyproject.toml`, and `uv.lock` are authoritative. Project packages never use global pip. Runtime and development dependencies remain separate; uv manages manifest/lock changes together.
- **Source:** installed package `src/job_finder`, imports under `job_finder.*`, tests in `tests/`. Commands use `uv run --locked python -m job_finder` or installed console scripts. Settings live in `config/config.yaml`, the profile in `config/profiles/candidate-profile.yaml`, detailed docs in `docs/`, and tracked delivery/discovery/quota state in `data/`.
- **Tool configuration:** uv, Ruff (`0.17.7`), and `[tool.pyrefly]` (`1.5.3`) live in `pyproject.toml`. No separate `pyrefly.toml` is maintained.
- **Local material:** `.local/` holds personal files, reports, caches, and builds (resume at `.local/Resume - Faraz Hussain.pdf`), excluded from Git and distributions. Only `.local/output/latest/` is uploaded as a workflow artifact.
- **Workflow convention:** workflows orchestrate actions and invoke single tool/script commands (no embedded Python/JavaScript/shell programs, heredocs, or `-c` snippets in YAML). Custom logic belongs in `src/job_finder` with offline regression coverage.
- **Source resilience:** LinkedIn cards enter a persistent validated enrichment queue independent of listing cadence (`500` cards/`72` hours/`4` attempts, adaptive `4-36` requests, `2-10s` pacing, `180s` budget). Exact Greenhouse/Lever application links share that budget. Google uses SerpApi (`1` attempt/run, `6h` spacing, `120` attempts/31 days, `100`-credit live Account API reserve, append-only `data/serpapi_usage.json` reservations). Recruiter queries share `12` attempts fairly across Yahoo/Brave/DuckDuckGo. Remotive/WWR retain `6h` attempt cadence.
- **Delivery policy:** scheduled and normal manual runs send qualified jobs first, then labeled review digests of up to 5 jobs under a shared 20-job cap. Deferred jobs stay pending and refresh evidence before reevaluation; rejections remain excluded.
- **Evidence and safety:** never reset production history for experiments, commit reports/secrets, or make live source/Discord calls in offline tests.
- **Git attribution:** automated state commits use author `Faraz Hussain <132701966+asteroidcrib729@users.noreply.github.com>` and committer `github-actions[bot] <41898282+github-actions[bot]@users.noreply.github.com>`. Manual commits use the owner's repository identity; pushes are ordinary fast-forwards preserving concurrent remote state commits.
- **License:** Apache-2.0 (`LICENSE`, `NOTICE`) covers the owner's original source and documentation.

## Repository and evidence map

| Location | Responsibility |
| --- | --- |
| `src/job_finder/configuration/`, `config/` | Validated settings and structured candidate evidence. |
| `src/job_finder/filtering/` | Role, skill, experience, geography, freshness, compensation, and ranking decisions. |
| `src/job_finder/scrapers/` | JobSpy workers, SerpApi quota guard, Rozee, recruiter posts, remote feeds, enrichment queue. |
| `src/job_finder/notifiers/` | Bounded Discord cards/digests, checked retries, and per-job receipts. |
| `src/job_finder/storage/`, `data/` | Atomic JSON journals, `.bak` backups, recovery, and 3-way Git reconciliation. |
| `src/job_finder/application/`, `automation/`, `diagnostics/`, `evaluation/` | Orchestration, replay, health, runner/failure handling, diagnostics, benchmark, and feedback. |
| `docs/`, `.github/`, `.vscode/` | Configuration/operations guides, CI/security/production workflows, Dependabot, editor settings. |
| `development-plans/` | [MEMORY.md](development-plans/MEMORY.md), [ISSUES.md](development-plans/ISSUES.md), [SOLUTIONS.md](development-plans/SOLUTIONS.md), [CHRONOLOGY.md](development-plans/CHRONOLOGY.md), and dated validation records. |

## Latest milestone

### December 16, 2026 - Security fix, dependency upgrades, and repository audit cleanup

Diagnosed failing `Security scans` runs (`uv audit --locked` failing on transitive `soupsieve==3.0.4`, `GHSA-mmhr-3c5m-f64f` / `CVE-2026-126190`). Upgraded `uv`/`uv_build` to `0.13.16`, updated all direct/dev dependencies in `pyproject.toml` and `uv.lock` (advancing `soupsieve` to `4.1.5`, `python-jobspy` to `1.5.0`, `ddgs` to `9.16.1`, `pandas` to `3.1.2`, `pyyaml` to `6.0.5`, `pyrefly` to `1.5.3`, `ruff` to `0.17.7`), fixed an `[unbound-name]` diagnostic in `src/job_finder/scrapers/common.py`, updated all GitHub Actions in `.github/workflows/` (`checkout@v7`, `upload-artifact@v7`, `setup-uv@v10.4.2`, `dependency-review-action@v5.0.1`, `codeql-action@v4`), enabled GitHub secret scanning, push protection, and Dependabot security updates, and resolved Dependabot PRs `#1`, `#2`, `#3`, and `#6`.

Per the independent repository audit, redesigned `README.md` with CI/security/pipeline/license badges, a Mermaid architecture diagram, a redacted Discord digest preview (`docs/assets/discord-digest-preview.png`), and condensed summary metrics; moved granular configuration/operations tables into `docs/CONFIGURATION.md` and `docs/OPERATIONS.md`; and archived older chronology from `AGENTS.md` into `development-plans/CHRONOLOGY.md`. Details: [SECURITY-AND-DEPS-2026-12-16.md](development-plans/SECURITY-AND-DEPS-2026-12-16.md).

## Remaining limits and open decisions

- Real production precision/recall on held-out manually found jobs, minimum salary floor, and acceptable time-zone overlap remain unmeasured/owner decisions.
- External source limits (LinkedIn detail blocking, Rozee HTTP 403, DDGS provider throttling) remain operational constraints handled by health degradation and retries.
- Updating `faraz-hussain-portfolio.vercel.app` (outside this repository) remains an external action.

## Verification commands

```powershell
uv sync --locked
uv pip check
uv audit --locked
uv run --locked ruff check src tests
uv run --locked pyrefly check
uv run --locked python -m compileall -q src tests
uv run --locked python -m unittest discover -s tests -v
uv run --locked python -m job_finder.evaluation.benchmark tests/fixtures/matching.json
```

Package/layout changes also require `uv build --no-cache --out-dir .local/dist` and archive inspection. Before publishing, inspect `git status` and the staged diff, preserve concurrent remote state commits, and verify the remote SHA and hosted CI/security runs.
