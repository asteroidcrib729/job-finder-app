# Contribution and maintenance workflow

This document describes the conventions followed by contributors and the repository maintainer. [AGENTS.md](AGENTS.md) records the project history, current operating rules, validation evidence and unresolved work. [README.md](README.md) presents the project in Faraz Hussain's first-person voice; this guide uses third-person language.

## Project structure and local files

Application code belongs in `src/job_finder/`, with `job_finder.*` imports and package modules or console entry points. Tests belong in `tests/`; runtime settings live in `config/config.yaml` and the candidate profile in `config/profiles/candidate-profile.yaml`; production delivery and discovery state remain in `data/`. Configuration secrets and generated state do not belong inside the installed package.

Modules are grouped by responsibility: `application`, `configuration`, `automation`, `diagnostics`, `evaluation`, `filtering`, `scrapers`, `notifiers` and `storage`. Only package entry files remain at the package root. The `job_finder` underscore is retained for valid Python imports. Relative `profile_path` values resolve against the configuration directory, including values supplied by external override files. After pulling a layout change, contributors run `uv sync --locked` to refresh the editable installation and console entry points.

Contributors keep personal documents, caches, reports and build output in Git-ignored `.local/`. The owner's resume is `.local/Resume - Faraz Hussain.pdf`. uv and Ruff cache paths are configured there. The root `.venv` remains the standard environment for uv and IDE discovery; relocating an existing environment requires recreating its launchers. Neither Git commits nor artifact uploads include the entire `.local` directory. Legacy root ignore patterns remain as protection against accidentally generated files.

Tool configuration stays in `pyproject.toml`, including `[tool.pyrefly]`, uv and Ruff settings. Workflow YAML contains action configuration and single tool/script invocations. Dedicated modules in `src/job_finder` contain executable logic, including diagnostics; offline tests cover changes to that logic. Embedded Python, JavaScript, shell programs, heredocs and interpreter code snippets are excluded from workflow YAML.

## Environment and verification

Contributors use **uv 0.13.16** and **Python 3.14.7**. `.python-version`, `pyproject.toml` and `uv.lock` define the supported environment. Project dependencies are installed into `.venv`, rather than global Python.

The following commands establish the environment and run the available checks:

```powershell
uv python install
uv sync --locked
uv pip check
uv run --locked ruff check src tests
uv run --locked pyrefly check
uv run --locked python -m compileall -q src tests
uv run --locked python -m unittest discover -s tests -v
uv run --locked python -m job_finder.evaluation.benchmark tests/fixtures/matching.json
uv build --no-cache --out-dir .local/dist
uv audit --locked
```

`uv sync` creates the dedicated environment. `uv run --locked` keeps commands aligned with the lockfile. uv's configured cache is `.local/cache/uv`; an explicit `uv --cache-dir .local/cache/uv sync --locked` command provides the same location when needed. Fresh builds produce a wheel and source archive in ignored `.local/dist/`.

Shared VS Code settings recommend Python, Pyrefly and Ruff extensions, enable unittest discovery and provide a dry-run debugger. The default build task runs the offline quality checks. Contributors whose editor remembers another interpreter select `.venv/Scripts/python.exe` on Windows or `.venv/bin/python` on Linux/macOS through **Python: Select Interpreter**.

Verification follows the scope of the change. Behavior and configuration changes require the relevant regressions and quality checks. Runtime or dependency changes also require locked synchronization, dependency consistency checks, an advisory audit and hosted Linux evidence. Package/layout changes require a fresh build and inspection of its contents. Documentation-only changes require review of wording, commands, local links and the staged diff; historical test results remain labeled as historical rather than being presented as newly executed tests.

## Dependency maintenance

Runtime dependencies belong in `[project.dependencies]`; development tools belong in `[dependency-groups].dev`. Contributors manage them with `uv add`, `uv add --dev` and `uv remove`, inspect the resulting lockfile, run the relevant checks, and commit manifest and lockfile changes together.

An exact dependency pin changes through `uv add NAME==VERSION`. `uv lock --upgrade-package NAME` updates a package only within its declared constraints. A Python-version change requires matching updates to `.python-version` and `requires-python`, compatible package resolution, and Linux CI verification.

Dependabot opens weekly uv and GitHub Actions update pull requests. The maintainer reviews manifest/lock diffs and check results before merging; automatic merging is disabled. Dependency review blocks high/critical vulnerabilities introduced by pull requests. The separate security workflow performs advisory auditing and CodeQL analysis on code changes and weekly. Findings require investigation; blanket advisory ignores do not substitute for remediation or a documented exception.

GitHub's dependency graph and Dependabot alerts must be enabled for dependency review. These settings were enabled and verified during the October 27, 2026 rollout; forks and new repositories may require equivalent configuration. The [layout validation record](development-plans/SOURCE-LAYOUT-2026-10-27.md) contains the original hosted evidence.

## Behavior, evidence and state protection

Contributors preserve the Python adapters, GitHub Actions, JSON state and Discord architecture. Experiments use temporary state paths. Offline tests do not contact job boards or send Discord messages. The live scraping command `uv run --locked python -m job_finder --dry-run` contacts sources but does not send notifications or persist delivery/discovery history. Notification tests and live runs have external side effects.

The maintainer records meaningful operational changes and evidence in `development-plans` and adds a dated summary to `AGENTS.md`. Completed code changes, hosted execution and real-world matching accuracy are separate claims. The 54-case synthetic benchmark does not establish production precision or recall.

## Source coverage verification

Contributors distinguish search, detail, discovery-backend, recovery-probe and cooldown outcomes. Unsupported options do not count as failed searches. LinkedIn details use a separately paced/cached queue; detail failures must preserve listing search results and their successful watermarks. Google uses SerpApi under durable credit controls; daily probe mode remains optional. Remote feed retries respect the six-hour attempt cadence even on failure. Recruiter fallback has a global request budget; ambiguous empty provider responses remain unverified.

Source changes include offline regressions for partial rows, cache expiry, retries/cooldowns and state reconciliation. Authorized live validation checks per-source coverage and full-description counts without resetting delivery history. Raw responses, reports and credentials remain local/ignored. Source availability and production matching accuracy require separate evidence.

The LinkedIn enrichment queue is persistent discovery state, independent of search cadence. Contributors preserve its validated schema, bounded size/age/attempts, track fairness and adaptive request limits. Three-way reconciliation preserves concurrent additions, completions and deletions. Tests cover restarting with no due searches, blocking/backoff, exhaustion, exact employer identity, delivery refresh and dry-run job-state immutability. Current evidence must refresh existing delivery payloads before reevaluation.

The manual `refresh_searches` option bypasses listing-query intervals while retaining request caps, provider/detail cooldowns, feed cadence, SerpApi quota controls and delivery suppression. Contributors use isolated job state or dry run for experiments. SerpApi requires the owner-provided secret and is selected in the current configuration. Live dry runs still reserve API quota; hosted persistence uses the quota-only scope, preserving delivery/discovery files. The quota journal uses append-only reservations, concurrent union without refunds, a rolling 31-day cap, six-hour spacing and an account-balance reserve. Account API failures and invalid quota state block searches. No raw account response, account email or key belongs in artifacts/state. Employer fallbacks use only exact supported application URLs and fixed public API hosts, with identity and title checks.

## Commit and publication conventions

Contributors inspect `git diff --check` and the staged diff before committing. Commit messages use descriptive prefixes such as `fix:`, `feat:`, `build:` or `docs:`. Reports, environments, secrets and unrelated live state are excluded from code/documentation commits. Concurrent remote state changes are preserved; publication uses ordinary fast-forward pushes rather than rewritten history.

For maintenance performed on behalf of the repository owner, the owner's manual Git identity is configured locally:

```powershell
git config --local user.name "Faraz Hussain"
git config --local user.email "132701966+asteroidcrib729@users.noreply.github.com"
```

Independent contributors retain their own authorship. Automated production state commits follow a separate identity contract:

| Role | Name | Email |
| --- | --- | --- |
| Author | Faraz Hussain | `132701966+asteroidcrib729@users.noreply.github.com` |
| Committer | github-actions[bot] | `41898282+github-actions[bot]@users.noreply.github.com` |

The persistence step supplies all four `GIT_AUTHOR_*` and `GIT_COMMITTER_*` values, and writer defaults match them. The triggering actor does not replace those identities. Attribution changes do not amend historical commits or justify force pushes. State commits record real changes; empty commits are not created for contribution-graph activity.

Quality and diagnostic workflows have read-only repository contents permissions. The production workflow alone has contents-write permission and serializes runs before reconciling/pushing state. CodeQL has the separate security-events write permission required to publish analysis. Production tests run before notifications; CI does not rewrite the dependency lock.
