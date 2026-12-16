# Recorded Project Chronology

This archive preserves the full dated milestone log moved out of [AGENTS.md](../AGENTS.md) on 2026-12-16 to keep the root directory concise. For current operating conventions and the latest milestone, see [AGENTS.md](../AGENTS.md).

### October 28, 2026 - Open-source license and original-author attribution

At the owner's request, added the official unchanged Apache License 2.0 text and a NOTICE identifying Faraz Hussain and the original project/source repository. README explains redistribution attribution and modified-file notices without claiming that every application must display a credit banner. `pyproject.toml` declares `Apache-2.0` and includes LICENSE/NOTICE in distributions. Third-party dependencies and scraped content retain their own terms. Build/metadata verification and publication accompany this change; application behavior, quota controls and production state are unchanged.

Validation: the locked dependency resolution remained valid with no lockfile changes; wheel and source distribution builds passed. Archive inspection confirmed exact LICENSE/NOTICE contents in both distributions and wheel metadata `License-Expression: Apache-2.0` with both `License-File` entries. No new runtime tests or live source/Discord calls were needed for this metadata/documentation change.

### October 28, 2026 - SerpApi activation and persistent credit limits

After the owner supplied the Actions secret, Google Jobs was switched to SerpApi with rotating due local/remote queries and explicit geography. Added rolling credit reservations, six-hour spacing, a per-run cap, preflight Account API balance/hour checks, a 100-credit reserve, local exclusive locking and concurrent Git reconciliation without refunds. Dry-run persistence now saves quota only; discovery/delivery history remains unchanged. Matching rules, architecture and production job history are retained. Validation and exact hosted evidence are recorded in [SerpApi activation](SERPAPI-ACTIVATION-2026-10-28.md).

Implementation `6aa69a3` passed 152 offline tests, 54/54 synthetic decisions and hosted quality/security checks; CodeQL reported zero findings. Production run `40568583326` made one successful SerpApi search and normalized two full-description jobs; one new Google review candidate and four LinkedIn review candidates were delivered in one independently retrieved digest. The follow-up dry-run refresh `40568590162` made zero further SerpApi searches under the six-hour guard; quota remained at one reservation and job history was unchanged. State commit `ea79bed` preserved owner-author/bot-committer attribution. The saved enrichment backlog fell from 45 to 21 in the live run; dry-run-only completions were not persisted. Rozee blocking and intermittent recruiter-provider availability remain separate limitations.

### October 27, 2026 - Persistent enrichment and adaptive coverage

The owner requested implementation of feasible remaining source-coverage improvements. Unfinished LinkedIn cards now persist across runs independently of listing cadence, with validated/reconciled bounded state, prioritization, track fairness, retry exhaustion and adaptive request budgets/pacing. Exact Greenhouse/Lever application links permit identity-checked public API fallback under the same budget. Recruiter queries share and rotate attempts rather than starving later queries. Updated evidence refreshes pending delivery payloads before reevaluation. An explicitly selected SerpApi Google Jobs adapter and bounded manual `refresh_searches` option were added; provider credentials/accounts remain owner-supplied.

Local checks passed: 136 offline tests, 54/54 synthetic decisions, Ruff, Pyrefly (zero errors, 16 suppressions), compilation, dependency consistency, Actionlint, wheel/sdist builds and archive inspection. No matcher threshold or dependency changes were made. Hosted acceptance is recorded separately in [persistent enrichment evidence](PERSISTENT-ENRICHMENT-2026-10-27.md); optional provider implementation is not evidence of live access.

Published implementation `603b4ea` passed hosted quality CI and security scanning, with zero CodeQL findings. Production runs `40563530692` and `40564183004` succeeded: 16 then 20 fresh LinkedIn descriptions, adaptive budgets 16 -> 20 -> 24, pending cards 65 -> 45, and 20 jobs restored from saved work in the follow-up. Four distinct new review jobs were delivered in two digests, without delivery errors or resends. State commits `0962de1` and `3469f07` retained the required owner-author/bot-committer identities. Rozee HTTP 403 and unverified search-provider results remain external limits; Google/feeds were not due, and optional employer/SerpApi paths were not exercised live. Exact runs, receipt verification and caveats are in the linked evidence record.

### October 27, 2026 - Source resilience and public-feed activation

The owner authorized implementing the proposed coverage fixes. LinkedIn listing discovery is separated from a paced, bounded detail queue with fresh-description caching and persistent cooldowns. Unsupported JobSpy options no longer trip source pauses; LinkedIn remote intent uses search keywords, while work mode requires listing evidence. Google defaults to one daily recovery probe after normal searches. Recruiter discovery records sanitized per-backend outcomes, tries simpler/date-relaxed fallback within a global budget, and distinguishes ambiguous empty results from provider errors. Successful-query cadence and retry attempts remain distinct. Concurrent discovery reconciliation understands attempt timestamps.

Remotive and WWR were enabled after a local live check returned 10 and 25 jobs respectively, all with descriptions; failed feed attempts also respect six-hour cadence. A public LinkedIn detail request returned 5,553 description characters. Live DDGS checks still returned ambiguous empty results; these were kept unverified. Reports now distinguish source search throughput, detail requests, probes and full-description coverage. Implementation `0eb490a` and parser follow-ups `0c00696`/`f4ec50a` passed hosted quality/security checks, with 106 regressions and zero CodeQL findings. Live run `40555934616` returned 478 rows / 251 unique jobs, exercised 24 usable LinkedIn searches and 12 successful detail requests, obtained 34 full-description feed jobs and delivered 18 new jobs (1 matcher-qualified, 17 review) without failures. All five Discord messages were independently retrieved. State commit `03e43d0` persisted receipts with the required identities. Bounded dry run `40557017888` retrieved six recruiter posts through Yahoo fallback, rejected their seven stale role leads, exercised Indeed/Rozee/LinkedIn and respected feed/probe cadence without sending or writing state. Google remains unavailable, one Rozee query was blocked, recruiter fallback was not universally successful, and detail caps leave incomplete evidence. Detailed validation is tracked in [source coverage record](SOURCE-COVERAGE-2026-10-27.md).

### October 27, 2026 - Live verification after module reorganization

At the owner's explicit request, manual production run [40503191316](https://github.com/asteroidcrib729/job-finder-app/actions/runs/40503191316) ran with normal search budgets and Discord delivery enabled. All 91 local and runner regressions passed. It collected 246 rows / 170 unique jobs (4 qualified, 3 review, 163 rejected), suppressed six previously notified eligible jobs and delivered one new qualified Indeed job with no failed/uncertain deliveries. Read-only diagnostic [40503571503](https://github.com/asteroidcrib729/job-finder-app/actions/runs/40503571503) confirmed the new message exists in the expected Discord server/channel. An earlier diagnostic used an incorrect operator-supplied message ID and failed; the corrected check passed, and the production run itself succeeded.

State commit `728a17a` persisted the receipt with Faraz Hussain as author and the GitHub Actions bot as committer. A replay reproduced all 170 decisions, confirmed suppression after delivery and preserved production hashes. Fresh security run [40503441885](https://github.com/asteroidcrib729/job-finder-app/actions/runs/40503441885) passed with zero CodeQL findings. Local static/packaging/dependency checks and all 54 synthetic expected tiers passed. Indeed and Rozee worked live; LinkedIn description blocking, Google upstream errors and unavailable recruiter search providers reduced coverage. Optional remote feeds remain disabled. Full source coverage and production precision/recall are not established by this result. Detailed evidence: [live verification](LIVE-VERIFICATION-2026-10-27.md).

### October 27, 2026 - Configuration and functional module organization

Implementation commit `37fbe15` followed documentation commit `228a912`. The owner requested a dedicated configuration directory and grouped source modules, then clarified that the Python package must remain at `src/job_finder`. Settings moved to `config/config.yaml` and the unchanged profile to `config/profiles/candidate-profile.yaml`. Application, configuration, automation, diagnostics and evaluation subpackages now contain the former package-root scripts. Only package entry files remain at that root. Shared paths account for the additional module nesting; relative profile references resolve within `config/`. Imports, workflows, console targets, regression patches and documentation links follow the new paths. The lockfile, dependencies and production state were retained.

Local checks passed: 91 offline tests, 54/54 synthetic cases, Ruff, Pyrefly (zero errors, 17 suppressions), compilation, dependency consistency, Actionlint and fresh builds. An independently installed wheel loaded configuration and ran CLI help outside the checkout. [Linux quality CI](https://github.com/asteroidcrib729/job-finder-app/actions/runs/40502319378) and [security scans](https://github.com/asteroidcrib729/job-finder-app/actions/runs/40502319421) passed for `37fbe15`; CodeQL reported zero findings. Details: [structure record](PROJECT-STRUCTURE-2026-10-27.md).

### October 27, 2026 - Documentation voice and historical handoff

At the owner's request, README was rewritten in his first-person voice, CONTRIBUTING was rewritten in third person, and AGENTS.md was expanded into the project archive. Current rules, dated evidence and unresolved work are separated to prevent old instructions from being reused accidentally.

### October 27, 2026 - Consolidated configuration and local cleanup

Commit `6c03bb1` moved Pyrefly settings into `pyproject.toml`, removed `pyrefly.toml`, extracted the standard-library Discord diagnostic and production failure helper, and converted every workflow run step into a tool/script invocation. Regressions enforce the no-inline-code rule and exercise diagnostic validation, GET-only transport, redirect refusal, safe output and failures.

The resume, caches, reports, distributions and obsolete root bytecode moved into ignored `.local`; the resume SHA-256 remained unchanged. Only empty `scratch` was removed. `.venv` and source/test bytecode remained in their conventional locations. Application, evaluation, feedback and workflow report paths now use `.local/output`; artifact uploads select only `.local/output/latest` and explicitly allow hidden paths. Source distributions exclude `.local/**`. Fresh build commands use `--no-cache`.

[Linux quality CI](https://github.com/asteroidcrib729/job-finder-app/actions/runs/40495710302) passed all 90 tests, Ruff, consolidated Pyrefly, compilation and fresh builds. [Security scans](https://github.com/asteroidcrib729/job-finder-app/actions/runs/40495710190) passed with zero CodeQL findings. Commit `f3426e8` recorded these results. Details: [cleanup record](LOCAL-CLEANUP-2026-10-27.md).

### October 27, 2026 - Source package, editor, quality and security workflows

Commit `125a1e8` moved production modules into installed `src/job_finder`, added `uv_build` and console entry points, updated imports/mock targets/worker and workflow invocations, and kept configuration/state external through shared path resolution. Ruff, Pyrefly, interpreter compilation, package builds, VS Code settings, Dependabot, PR dependency review, advisory auditing and CodeQL scans were added.

[Linux quality CI](https://github.com/asteroidcrib729/job-finder-app/actions/runs/40487599330) passed 83 tests and the quality/build gates. [Security scans](https://github.com/asteroidcrib729/job-finder-app/actions/runs/40487599510) passed the 41-package advisory audit and CodeQL's 50-rule analysis with zero findings. Commit `c1316b9` recorded the hosted evidence. Details: [source layout record](SOURCE-LAYOUT-2026-10-27.md).

### October 27, 2026 - uv, Python 3.14.7 and explicit commit identities

Commit `e9bed47` introduced uv project/dependency management, `.venv`, Python 3.14.7, `uv.lock`, separate runtime/development groups and locked Actions environments. JobSpy was upgraded to 1.4.1 with pandas 3.1.0 and NumPy 2.5.4. The state writer/workflow distinguish Faraz Hussain as author from `github-actions[bot]` as committer. Validation: 80 offline tests, 54/54 synthetic tiers, dependency checks, Pyrefly with zero diagnostics and 17 suppressions, and a 40-package audit. Detailed record: [uv migration](UV-MIGRATION-2026-10-27.md).

### September 17, 2026 - Owner attribution restored

Commit `d127c36` restored account-linked author attribution for automated state commits without rewriting history.

### September 8-9, 2026 - Discord verification and review visibility

Commit `9237aff` added the bounded manual verification sample. Commit `550f356` added the read-only Discord destination/message diagnostic ([run 34365201374](https://github.com/asteroidcrib729/job-finder-app/actions/runs/34365201374)). Commit `ddb9db8` enabled scheduled review digests in `notifications.send_review`. [Filtering and review assessment](FILTERING-REVIEW-2026-09-09.md).

### September 8, 2026 - Failed manual and scheduled runs

Initial production runs `34193004929` and `34220455004` failed their final step due to escalation of degraded exit 2 into exit 1. Commit `68fdf80` separated partial-coverage warnings from fatal outcomes and added `dry_run`. [Production incident](PRODUCTION-INCIDENT-2026-09-08.md).

### September 7-8, 2026 - Audit and core corrective implementation

Commit `d404142` implemented corrections for all 24 audit issues ([IMPLEMENTATION.md](IMPLEMENTATION.md)).

### August 17, 2026 - Recruiter discovery expansion

Commits `334b80f` and `beec22c` added DDGS LinkedIn recruiter-post discovery and freshness/live-URL checks (later superseded by the September 7-8 audit fixes).

### July 27, 2026 - Early profile filtering and notification scope

Commits `7df224a` and `7518fc3` added early resume filtering and removed Telegram in favor of Discord.

### July 23, 2026 - Initial application and stable baseline

Commits `45c7470`, `ac4d156` and `321fa4a` introduced Job Finder App (`v1.0-stable` / `backup-v1.0` historical references).
