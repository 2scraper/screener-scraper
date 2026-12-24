# Changelog

All notable changes to this project. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/) as closely as a command-line
toolkit can: a patch release means fixes, not that every flag and default is
frozen, and a patch that changes behaviour for an existing user leads its
notes with a warning saying so.

## [Unreleased]

## [0.4.0] — 2026-12-24

> **Update if you run this on a schedule.** screener.in changed its table
> markup between 2026-11-23 and 2026-11-30. Since then every earlier version
> has returned the companies with an empty price, currency and all other
> metrics, and still reported `complete`, exit 0. **Exit codes change:** rows
> without figures and an unreachable `--cdp-endpoint` are now exit 5.

### Fixed

- **Price, currency and the eight other metric columns are filled again.** The
  header's unit is read in both the old and the new layout.
- **Percent cells** ("2.59%") are read. They were lost altogether, from
  `extra_metrics` too. The keys there are the same as before the change, e.g.
  `Return on invested capital (%)`.
- **A run whose rows carry no readable figures** is exit 5 and writes nothing,
  so it cannot replace a good file. It used to be `complete`, exit 0.
- **`--fingerprint` applies the language and the time zone.** The API returns
  them under `intl`, where the client did not look.
- **An unreachable `--cdp-endpoint`** is exit 5 with the reason, in all three
  browser engines. It was a traceback and exit 1.
- **Selenium with a proxy that needs a password** reports the exit as the cause
  (`proxy_failed`, exit 5) instead of a block by the site (exit 3).
- **The offline suite stays offline** when the user has a cached fingerprint.
- Documentation: the pyppeteer command in TROUBLESHOOTING works as written, and
  the exit code of a dead proxy is stated the same way everywhere.

### Added

- Parser fixtures of the current markup; the canary also fails when any metric
  column is empty on every row.

### Security

- **certifi 2026.7.22 → 2026.10.23** in every lock (`requirements.lock` and the Playwright, Selenium and pyppeteer locks), clearing PYSEC-2026-4320. The CI tooling lock also moves filelock 4.0.5 → 4.2.9 (Python ≥ 3.11) and msgpack 1.2.2 → 1.2.4 for their advisories. Only these packages were upgraded; every other pin is unchanged. On Python 3.9 and 3.10 the CI lock keeps filelock 3.19.1 and 4.1.0, the newest releases installable there; the audit job runs on 3.12.

- **soupsieve 2.10 → 4.1.4** on Python ≥ 3.11.5 in every lock, clearing CVE-2026-126190, -126191 and -126193 (fixed in 3.0.2 and 4.0.0, which require Python ≥ 3.11.5; on 3.9 and 3.10–3.11.4 the locks keep 2.8.4 and 2.10, as no fixed release installs there). The CI tooling lock also moves filelock 4.2.9 → 4.5.0 (Python ≥ 3.11) for its advisories. No other pin moved.

### Changed

- CI only: the offline-checks job runs on `ubuntu-24.04` instead of `ubuntu-latest`, which moved to Ubuntu 26.04, where `actions/setup-python` has no Python 3.9 build. 3.9 stays the supported floor.
- Docker: the image installs `libatomic1` before Playwright. Recent Playwright releases' Node driver needs it to run `playwright install` at all, and the slim base image does not ship it, so the image build failed.
- CI only: the canary now runs weekly (Mondays 06:23 UTC) and on a manual dispatch, with its optional secret `SCREENER_PROXY` passed on every run; the daily schedule is removed.

## [0.3.0] — 2026-10-16

> **Output file modes change.** JSON, CSV and `.meta.json` files used to be
> written 0600 (owner-only) whatever the umask, and a rewrite narrowed an
> existing 0664 file to 0600. A new file now gets `0o666` under the umask
> (0644 under the usual 022, 0664 under 002) and an existing file keeps its
> mode. **The canary now fails on a block (exit 3)** from a bare GitHub
> runner instead of reporting a notice.

### Fixed

- **Output modes**, as above. The atomic write itself is unchanged: a temp
  file in the target's directory, fsync, then rename.
- **CSV formula guard:** a cell starting with a line feed is now escaped like
  one starting with a tab or a carriage return. The sidecar records
  `csv_cells_escaped`, the number of CSV cells that got a leading apostrophe
  (null when no CSV was written), so the cells where the CSV and the JSON
  differ are declared.
- **Credential scan outside a git checkout:** in a tree git cannot list (an
  unpacked source archive) the scan read 0 files and printed "ok". It now
  walks the files on disk, and a scan that read nothing fails.
- **Weekly dependency audit:** two newer urllib3 advisories (PYSEC-2026-4175,
  PYSEC-2026-4177) are fixed only in urllib3 2.8.0, which pyppeteer's
  `urllib3<2` pin rules out. They join the pyppeteer lock's ignore list by
  ID, and the README now counts seven. Every other lock is still audited in
  full.
- **Canary:** green only when it parsed real rows. Exit 3, 4, 5 and 6 fail
  it, with or without the proxy secret.
- Comments and one released changelog line no longer point at private
  maintainer notes; a suite check keeps it that way.

## [0.2.1] — 2026-09-29

### Fixed

Found by a family-wide pass against the template on 2026-09-29, measured on
a fresh clone of every repo in the organisation.

- **`--fingerprint` never patched anything.** The init script it installs
  was syntactically broken JavaScript (`( => {` — the parameter list and the
  IIFE call were missing), and a browser drops a broken init script
  silently. Fixed; the suite now runs `node --check` on it.
- **pyppeteer could not authenticate a proxy on current Chrome.**
  `page.authenticate()` uses `Network.setRequestInterception`, which current
  Chrome no longer has ("wasn't found", exit 5 before the first request —
  measured 2026-09-29 in rosreestr-scraper, which shares this engine code).
  Proxy 407s are now answered through the CDP Fetch domain.
- **A failing suite could turn the engine CI job green.** The step piped
  `smoke_test.py` into `tee` under GitHub's default shell, which has no
  pipefail. It now runs with `shell: bash`, imports the engine by name
  first, installs the browser the engine drives, and the suite fails if any
  piped step lacks pipefail.
- **`env_config.py --help` read `.env`.** A help screen now opens no
  credentials file.

### Changed

- **Connecting to the Scraping Browser API** follows one policy in every
  engine: three attempts 3 s apart for a locked
  profile or an outage, none for an expired login (401), and a message
  naming the cause — including the service's own `profile_locked`.
  pyppeteer's per-attempt timeout is 10 s, and the orphaned-task traceback
  after a refused handshake is filtered.
- README and TROUBLESHOOTING state what the 2026-09-28 live runs measured:
  the Scraping Browser API, the Scraper API and a 2Captcha proxy each served
  page 1 in full; captcha solving was verified on 2Captcha's reCAPTCHA v2
  demo page; the Fingerprint API answers 403 without its own subscription,
  and such a run stops with exit 5.

## [0.2.0] — 2026-09-28

A plain-HTTP engine, a pinned supply chain, and follow-ups to 0.1.1.
Playwright stays the default engine. Nothing is removed or renamed.

> **Behaviour changes for an existing user:**
>
> - `--fingerprint` against a Fingerprint API that refuses the key now
>   exits **5** (remote API error) with the reason. It used to crash with
>   a traceback and exit 1.
> - The Scraper API client's `.meta.json` now reports the last page it
>   fetched as `final_url`, not the start URL.
> - CI, the canary and the Docker image install from hashed lock files. A
>   plain `pip install -r requirements.txt` is unchanged.

### Added

- **`http_scraper.py`, a plain-HTTP engine.** It needs no browser and no key.
  The table is in the served HTML, so a GET is enough.
  - Measured on 2026-09-28, page 1: 1.2 s and 47 MB RSS, against 2.9 s and
    150 MB for Playwright (plus Chromium's own processes). The 25 rows are
    identical to Playwright's.
  - How it fetches:
    - one session, with separate connect and read timeouts;
    - bounded retries of a connection error, a 429 or a 5xx, with a
      jittered exponential backoff and `Retry-After` honoured (capped);
    - a refusal is never retried from the same address;
    - an honest User-Agent;
    - `--proxy` / `--proxy-file`;
    - sequential only.
  - It is optional: Playwright stays the default.
- **`listing_run.py`: the page loop the two browserless engines share.** The
  Scraper API client now runs on it too, so the HTTP engine is not a fourth
  copy of that loop. A transport is `fetch(args, url) -> (html, status,
  final_url)` and does its own transient-fault retries. The Scraper API
  client now reports the last page it fetched as `final_url`, not the start
  URL.

### Changed

- GitHub Actions moved to checkout v7.0.1, setup-python v7.0.0 and
  upload-artifact v7.0.1 (Dependabot, #5). The canary was run on them and
  uploaded its artefact.
- **Every download CI and the image make is pinned.**
  - Actions are pinned by commit SHA, with the release in a comment;
    Dependabot proposes updates.
  - CI, the canary and the Docker image install only the hashed
    `requirements*.lock` files, with `--require-hashes`. The `.txt` files stay
    as the loose spec.
  - `audit.yml` runs `pip-audit` over every lock on each change and weekly.
    The pyppeteer lock's five urllib3 1.x advisories (pyppeteer needs
    `urllib3<2`) are ignored by ID and explained in the README.
  - Workflows run with a read-only token.
  - Ported from lg-scraper 0.2.1; the locks resolve to the same pins.

### Fixed

- **A refused Fingerprint API crashed the run with a traceback and exit 1.**
  It now exits 5, the remote-API code, with the reason and no traceback.
  The case is real: on 2026-09-28 a key with a working captcha-solving
  balance got 403 from `/fingerprint/random`, because fingerprints are a
  separate subscription.
- The real-page captcha check added in 0.1.1 reported a script error as a
  skip ("no browser"). An error from the script itself is now a failure.

## [0.1.1] — 2026-09-28

Fixes from a second pass over a third-party audit of 0.1.0.

> **Behaviour changes for an existing user:** the daily canary now fetches
> page 1 only, and every engine WARNS when a run requests `?page=` URLs,
> which screener.in's robots.txt disallows. `.meta.json` gains fields
> (`schema_version`, `run_id`, `engine`, `files`); none was removed or
> renamed. `diff_runs.py` now refuses a JSON that does not match its own
> sidecar's digest.

### Security

- **The CI secret scan judged the LINE, not the credential.** A line was
  exempt as soon as it contained `***` or `user:pass` anywhere, so a real
  `…user:password…@` login or a real URL next to a masked one passed. The
  allowlist is now matched exactly against each URL's userinfo, and the scan
  also catches token-only `wss://TOKEN@` endpoints, upper-case 32-hex keys,
  written-out bearer tokens, and no longer exempts a hex key on a line that
  merely says "shares" or "shape".
- **`python3 env_config.py` printed a CDP endpoint or proxy in clear** when
  its value had no `@` — a token in the query string. Credential variables
  are now hidden by name, whatever their value looks like.
- **Raw driver exceptions reached warning logs** (a retry, a failed
  screenshot, a content read). Every CLI now installs a log filter that
  redacts each record's final message and traceback.
- **A JSON-escaped URL (`ws:\/\/login:secret@…`) was not masked.**
- **The canary uploaded unscrubbed page dumps**, with the anonymous session's
  csrf token, as public artefacts. They are scrubbed first now.

### Changed

- The canary requests page 1 only; see the warning above.
- The Scraper API client retries a connection error (no task ran, nothing
  billed) and reads the policy table's `retry` rather than hard-coding
  "blocked"; `PagePolicy.retry` had no reader at all. The suite now asserts
  every policy field has one.
- The concurrent Playwright path applies the same data-based stop as the
  sequential one: a page adding no new row ends the listing there.
- README: Quick start fetches page 1; the Scraper API client's different
  `--retries`/`--retry-delay` meanings are documented.

### Fixed

- **Runtime captcha detection never ran, in any engine.** The discovery
  script began ` => {` with no parameter list, a SyntaxError swallowed at
  debug level; Selenium additionally returned the function instead of calling
  it. Both fixed, the failure is now a warning, and the suite parses every
  shipped script with `node --check` and runs discovery in a real page.
- **An explicitly rendered reCAPTCHA v2 widget was classified as v3** by the
  HTML detector, and a v2 task sent as v3 is `ERROR_CAPTCHA_UNSOLVABLE`.
  Found by the first live solve (2026-09-28, 2Captcha's reCAPTCHA v2 demo
  page); after the fix both the v2 and v1 APIs solved it and the page's own
  server-side check answered `"success": true`.
- The offline suite really slept 20 of its 22 seconds (two blocked scenarios
  waiting out the default `--retry-delay`). It now runs in about a second,
  and fails if any check sleeps a second or more.

## [0.1.0] — 2026-09-25

First release on the 2scraper family core, replacing an unpublished first
version of this scraper.

> **For anyone who used that first version:** it concluded that every
> `/screens/` URL is gated behind registration. That was measured only
> through the Scraping Browser API and the Scraper API. From an ordinary
> residential connection on 2026-09-25, plain HTTP was served three screens
> in full. The registration wall is now classified as blocked (exit 3) with
> advice, and never read as an empty screen.

### Added

- Result tables of any stock screen (`/screens/{id}/{slug}/`) and any sector
  or industry listing (`/market/IN.../`), to JSON and CSV, through four
  engines sharing one parser, one page classifier and one exit-code mapping:
  Playwright (primary), pyppeteer, Selenium and the 2Captcha Scraper API.
- A fixed row schema — the family prefix, then `rank`, `ticker`,
  `consolidated`, nine typed metric columns — plus `extra_metrics` for any
  column a screen adds, keyed by the site's own metric name and unit.
  Columns are read by name and unit, never by position.
- Pagination planned against the site's own "Showing page X of Y", and an
  out-of-range page detected from the page number the site says it served
  (`?page=8` of 7 is answered with page 7's real rows).
- A `<out>.meta.json` sidecar with `status`, `coverage` (exhaustive /
  tail / window — `tail` for a run that reached the end from a later
  `?page=`), `start_page`, the site's `total_results` and `pages_available`,
  and `rank_gaps` computed from the site's own global row numbers.
- Exit 5 for every run that never obtained its content — a timeout, a dead
  proxy (`proxy_failed`), a 404 or 5xx, a start page past the end — and a
  blocked or failed run never writes output, `--allow-empty` included.
- Page states for the registration/login wall, the site's own 404, and
  Chromium's own network-error page.
- `diff_runs.py`, which refuses to compare different listings or sort orders
  and annotates window runs.
- An offline suite over real, scrubbed captures (`fixtures_generated.json`,
  built by `make_fixtures.py`), including one fetched through the Scraping
  Browser with its 16 injected extension scripts.

### Not in this release, said so rather than implied

- The Scraper API engine, `--fingerprint` and the captcha solver were not run
  against the live 2Captcha APIs: no key was available when this was written.
  They are exercised offline against stubbed responses.
- This repo does not implement `RecaptchaV2EnterpriseTaskProxyless` or the
  Cloudflare Challenge-page form of `TurnstileTaskProxyless`. No captcha is
  configured anywhere on screener.in as measured, so neither was needed.
- No listing reporting "0 results found" was found to capture; that state is
  tested on a synthetic page only.
