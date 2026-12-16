# Configuration and Source Reference

This document holds the detailed configuration, source-resilience, and matching policies for Job Finder App. For a quick overview and setup commands, see [README.md](../README.md).

## Matching tiers and policy

I keep my Next.js/React/TypeScript/Node and Python/Django/Flask internship evidence separate from listed skills in [candidate-profile.yaml](../config/profiles/candidate-profile.yaml). I update that profile as my experience changes and keep my resume PDF local and Git-ignored. Matcher 2.1 classifies each result into one of three tiers:

- **Qualified:** compatible role, experience and location, adequate description/date evidence, and sufficient fit.
- **Review:** plausible but incomplete or a stretch: unknown remote eligibility/pay, one-year requirements, incomplete descriptions, or recruiter announcements.
- **Rejected:** explicit incompatibility, such as a senior role, unsupported mandatory stack, non-Karachi local work, restricted-country remote work, or stale/closed listing.

I use scores to order candidates, not to estimate hiring probabilities, and include reasons and gaps with every decision. Scheduled and ordinary manual runs deliver both qualified matches and labeled review candidates (`notifications.send_review: true`). Review digests group up to five candidates per message under a shared 20-job run limit, with qualified jobs ranked first; deferred candidates remain queued and are reevaluated before delivery. I can switch to qualified-only alerts with `notifications.send_review: false`, or individual review cards with `notifications.review_digest: false`.

I search for local Karachi and remote roles independently. A remote label alone does not establish Pakistan eligibility or USD pay. The default `prefer_usd` policy routes remote jobs with unknown or non-USD pay into review, while Karachi jobs have no USD requirement. Disclosed salary currency is not treated as verification of contractual payment arrangements.

## Sources searched

| Source | Implementation |
| --- | --- |
| LinkedIn / Indeed / Google | JobSpy with source-specific parameters and isolated query timeouts. LinkedIn listing searches collect cards without inline detail requests, then enrich afterward via a paced, cached queue shared across tracks. Google Jobs uses SerpApi with durable quota controls and rotating local/remote queries. Indeed remote queries omit the incompatible date parameter; age is checked locally. |
| Rozee.pk | Public embedded JSON (`apResp`), with JSON-LD/card fallbacks. Karachi city ID `1184` was verified on 2026-09-07. Actual location, creation date, description, and experience are extracted; loading placeholders are ignored; bounded pagination follows source offsets. |
| LinkedIn recruiter posts | Bounded DDGS backend fallback (Yahoo, Brave, DuckDuckGo), simpler query fallback, separate provider outcomes, and accessible post content. Explicit role sections become separate review leads with original-post provenance. |
| Remotive / We Work Remotely | Enabled public-feed adapters with a six-hour minimum interval between attempts (including failures), preserving source attribution and original listing links. |
| Greenhouse / Lever fallback | Public GET endpoints used only when a card includes an exact supported application URL and returned posting ID, title, and published URL match. Shares the detail request budget. |

Blocked, timed-out, partial, and parse-failed queries are tracked separately from valid empty searches. Unavailable descriptions keep incomplete jobs in review rather than marking them qualified.

## Operational defaults (`config/config.yaml`)

I define operational defaults in [config/config.yaml](../config/config.yaml). `profile_path: profiles/candidate-profile.yaml` resolves relative to the configuration directory (`JOB_FINDER_HOME/config` when overridden); absolute profile paths are also supported. Passing `--config path/to/override.yaml` recursively merges overrides (replacing lists wholesale) and validates types and keys at startup.

| Setting | Purpose |
| --- | --- |
| `search_keywords` | Focused JobSpy role/technology queries. |
| `search_tracks` | Karachi, Pakistan-remote, and global-remote locations/countries/source lists. |
| `jobspy.results_wanted` / `max_pages` / `max_queries` / `max_seconds` / `query_timeout` | Retrieval depth, request count, total JobSpy time, and per-query wall-clock budget. |
| `jobspy.hours_old` | Discovery lookback; successful-query timestamps permit bounded recovery after gaps. |
| `jobspy.linkedin_fetch_description` | Enable the separate LinkedIn description queue; searches always collect cards first. |
| `jobspy.linkedin_max_details` / `linkedin_detail_timeout` / `linkedin_detail_delay` / `linkedin_detail_max_seconds` | Shared LinkedIn/employer detail request ceiling (`36`), timeout (`8` seconds), base pacing (`2` seconds), and queue time budget (`180` seconds). |
| `jobspy.linkedin_detail_initial_requests` / `linkedin_detail_min_requests` / `linkedin_detail_max_delay` | Starts at `16` requests, grows by `4` after a fully successful budget-sized cycle with backlog, and halves on blocking/timeouts/repeated failures down to `4`. Pacing backs off up to `10` seconds. |
| `jobspy.linkedin_queue_limit` / `linkedin_queue_retention_hours` / `linkedin_queue_max_attempts` | Retains up to `500` unfinished cards for `72` hours, with at most `4` attempts per job. Saved work continues even when listing searches are not due. |
| `jobspy.employer_fallback_enabled` | Tries the public Greenhouse or Lever API when an exact supported application URL is present and identity/title agree. |
| `jobspy.linkedin_detail_cache_hours` / `linkedin_detail_retry_hours` | Caches parsed descriptions for `6` hours; cools down blocked detail service for `3` hours while listing searches continue. |
| `jobspy.google_mode` / `google_probe_interval_hours` | `enabled` (default), `disabled`, or `probe` (`24`-hour single-query probe). |
| `jobspy.google_provider` / `google_api_max_queries` | Uses `serpapi` with `SERPAPI_API_KEY` and at most `1` search attempt per run. |
| `jobspy.google_api_monthly_budget` / `google_api_min_interval_hours` / `google_api_credit_reserve` | Caps at `120` search attempts per rolling 31 days, `6` hours apart, stopping when SerpApi reports `100` credits remaining. |
| `jobspy.interval_hours` / `low_yield_interval_hours` | Minimum query interval (`3` / `12` hours); zero-yield queries use the longer interval. |
| `local_scrapers` | Rozee enable flag, keywords, `max_queries`, `max_pages` (`2`), `max_details`, timeout, `interval_hours` (`3`), `detail_cache_hours` (`6`). |
| `linkedin_posts` | Six focused queries, Yahoo/Brave/DuckDuckGo fallback, `12` backend attempts/run, `3`-hour cooldown, `6`-hour query interval/cache. |
| `remote_feeds` | Enabled Remotive/WWR adapters, `6`-hour attempt cadence, and `100`-job cap per feed. |
| `matching.max_age_hours` / `min_score` | Publication-age (`168` hours) and fit thresholds (`60`). Unknown dates go to review. |
| `matching.allow_*` | Hybrid, internship, contract, and one-year stretch handling. |
| `matching.remote_salary_policy` | `prefer_usd` (default), `require_usd`, or `any`. |
| `matching.preferred_neighborhoods` | Optional small ordering preference after Karachi compatibility; empty by default. |
| `notifications.max_per_run` / `send_review` / `review_digest` | Send cap (`20`), review toggle, and 5-job digest grouping. |
| `state.retention_days` / `pending_days` | Acknowledged-history retention (`30` days) and queued-candidate expiry (`7` days). |

## Detail caches, enrichment queue, and SerpApi quota guard

- **Detail caches:** LinkedIn, Rozee, and recruiter detail caches hold at most `200` normalized entries per source in `data/discovery_state.json`. Expired or future-dated entries are discarded, failures never fall back to stale content, and current Rozee listing facts override cached descriptions.
- **Persistent enrichment queue:** Unfinished LinkedIn cards live separately in `data/discovery_state.json`. Clear seniority, occupation, closure, or freshness failures skip description requests; new evidence refreshes jobs waiting for delivery so newly closed or rejected listings cannot be sent from stale payloads.
- **Manual refresh:** `--refresh-searches` (or `refresh_searches` in Actions) bypasses listing-query intervals while preserving request caps, cooldowns, feed cadence, SerpApi limits, and delivery suppression.
- **SerpApi quota guard:** Before each search, the app checks the free SerpApi Account API (storing only numeric counters), locks and durably reserves the attempt in `data/serpapi_usage.json` using UTC timestamps over a rolling 31-day window, and blocks on missing credentials, unavailable balance checks, corrupt/locked state, exhausted budgets, or credits at/below the `100`-credit reserve. Errors and timeouts are never refunded locally. Keys, account emails, and raw responses never enter state or reports.
- **Unsettled preferences:** Minimum salary floor and acceptable time-zone ranges remain unset; adding new canonical skill names requires matching aliases in the matcher.
