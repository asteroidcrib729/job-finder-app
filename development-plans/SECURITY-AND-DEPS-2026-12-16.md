# Security Remediation, Dependency Upgrades, and Audit Cleanup - 2026-12-16

## Failed CI diagnosis and security fixes

Recent `Security scans` workflow runs (`49397844279`, `49211211953`, `49211191781`, `47863120305`) failed in the `dependency-audit` job (`uv audit --locked`) due to a transitive high-severity advisory:

- **Package:** `soupsieve` `3.0.4` (runtime dependency of `beautifulsoup4`)
- **Advisory:** `GHSA-mmhr-3c5m-f64f` / `CVE-2026-126190` (polynomial-time ReDoS/DoS in the descendant combinator, CVSS 7.5, fixed in `4.0.0`)
- **GitHub Dependabot Alert #1:** Open high-severity alert on `uv.lock`

Resolution:

- Upgraded `uv` and `uv_build` from `0.12.9` to `0.13.16`.
- Updated direct dependencies in `pyproject.toml` to latest stable releases: `ddgs==9.16.1`, `python-jobspy==1.5.0`, `pyyaml==6.0.5`, `pyrefly==1.5.3`, `ruff==0.17.7`, `types-pyyaml>=6.0.12.20261216` (`beautifulsoup4==4.15.0` and `requests==2.34.2` were already current).
- Regenerated `uv.lock` (`uv lock --upgrade`), advancing `soupsieve` to `4.1.5`, `pandas` to `3.1.2`, `numpy` to `2.5.5`, `curl-cffi` to `0.17.1`, `lxml` to `6.2.1`, `urllib3` to `2.8.1`, `certifi` to `2026.11.20`, and pruning unused transitives (`29` audited packages down from `41`).
- Fixed an `[unbound-name]` type check surfaced by Pyrefly `1.5.3` in `src/job_finder/scrapers/common.py` (`get_public`) by initializing `response = None` and checking `if response is None` before status handling.
- Enabled GitHub repository `secret_scanning`, `secret_scanning_push_protection`, and `dependabot_security_updates` alongside existing `vulnerability-alerts` and CodeQL (`security-extended`). Verified zero open secret-scanning or CodeQL alerts.

## GitHub Actions & open Pull Requests

Updated all five workflow files in `.github/workflows/` to current releases (`actions/checkout@v7`, `actions/upload-artifact@v7`, `astral-sh/setup-uv@v10.4.2` pinned to `uv 0.13.16`, `actions/dependency-review-action@v5.0.1`, and `github/codeql-action` `v4` at `536ab0cf61cdc964bbc218ac93b5274e7c297b2c`), eliminating the Node.js 20 deprecation warnings on `actions/checkout@v4` and resolving open Dependabot PRs `#1`, `#2`, `#3`, and `#6`.

## Independent repository audit remediation

- Redesigned the top of `README.md` with `tests.yml`, `security.yml`, `job_finder.yml`, and Apache-2.0 badges, a Mermaid architecture pipeline diagram, a redacted Discord card/review-digest preview (`docs/assets/discord-digest-preview.png`), and verified summary metrics.
- Condensed `README.md` by moving detailed configuration and operations tables into `docs/CONFIGURATION.md` and `docs/OPERATIONS.md`.
- Condensed `AGENTS.md` at the root by archiving older dated chronology entries into `development-plans/CHRONOLOGY.md`.
- Confirmed `job-finder-app` is already pinned on the owner's GitHub profile (`asteroidcrib729`); external portfolio updates on `faraz-hussain-portfolio.vercel.app` remain outside this workspace.
