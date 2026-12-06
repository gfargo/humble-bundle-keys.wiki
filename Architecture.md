# Architecture

`humble-bundle-keys` has several extraction paths. They share auth, share the CSV output, and can run in the same invocation. Which ones apply depends on which version of Humble's site your account sees: in November 2026 Humble replaced `/home/keys` and the JSON order API with a Next.js library at `/home/library` (see [[Redesigned Site]]).

---

## System overview

```
                     ┌─ ApiScraper (old site) ────────────┐
--scraper api ───────┤  GET /api/v1/user/order            │
                     │    (404 since the redesign)        │── rows ──┐
                     │  fetch each order's tpkd_dict      │          │
                     │  POST /humbler/redeemkey           │          │
                     └────────────────────────────────────┘          │
                               │ ApiError (e.g. 404)                 │
                               ▼                                     │
                     ┌─ Library scan (new site) ──────────┐          │
--scraper library ───┤  open /home/library                │── rows ──┤
                     │  repeat filterUserLibrary with     │          │
                     │    an empty query, page size 2000  │          │
                     │  read-only: never reveals          │          │
                     └────────────────────────────────────┘          │
                               │ LibraryUnavailable                  │
                               ▼                                     │
                     ┌─ KeysScraper (DOM, old site) ──────┐          │
--scraper dom ───────┤  read the /home/keys table         │── rows ──┤
                     │  stops early if redirected to      │          │
                     │    /home/library                   │          │
                     └────────────────────────────────────┘          │
                                                                     │
                     ┌─ ChoiceClaimer (old site) ─────────┐          │
--claim-choice ──────┤  POST /humbler/choosecontent       │── rows ──┤
                     │  POST /humbler/redeemkey           │          │
                     │  (needs ApiScraper.orders)         │          │
                     └────────────────────────────────────┘          │
                                                                     │
                     ┌─ --browser-claim ──────────────────┐          │
--browser-claim ─────┤  old site: BrowserChoiceClaimer    │── rows ──┤
                     │    /membership/<slug> card grid    │          │
                     │  new site (no order list, month    │          │
                     │    given): claim_month()           │          │
                     │    search month → click Reveal     │          │
                     └────────────────────────────────────┘          │
                                                                     ▼
                                  drop_repeats → merge_with_existing → write_csv
                                                                     │
                                                                     ▼
                                                   expiry report (--expiring-within)
```

---

## Scraper selection (`--scraper`)

`--scraper auto` (the default) tries each path in turn, top to bottom in the diagram:

1. **API.** `ApiScraper` calls `GET /api/v1/user/order`. Any HTTP status of 400 or above raises `ApiError`; on the redesigned site this is a 404.
2. **Library.** `nextjs_choice.scrape_library` reads every key from `/home/library`. If the search request can't be captured or repeated it raises `LibraryUnavailable`.
3. **DOM.** `KeysScraper` loads `/home/keys`. On the new site that URL redirects to `/home/library`; the scraper sees the redirect and returns no rows within seconds, with a log message pointing to `--scraper library`.

`--scraper api`, `--scraper library` and `--scraper dom` run one path and fail loudly if it fails.

---

## Path details

### ApiScraper (old site)

**Module**: `humble_bundle_keys/api.py`

Calls Humble's private JSON API:

| Endpoint | Purpose |
| --- | --- |
| `GET /api/v1/user/order` | List all your gamekeys (returns 404 since the November 2026 redesign) |
| `GET /api/v1/order/<gamekey>?all_tpkds=true` | Full tpkd_dict per order |
| `POST /humbler/redeemkey` | Reveal a single key |

Each `tpkd_dict.all_tpks[]` entry is one game. Pre-allocated keys live in `redeemed_key_val`; unrevealed entries have `redeemed_key_val: null` and need a POST to unmask.

### Library scan (new site, `--scraper library`)

**Module**: `humble_bundle_keys/nextjs_choice.py` (`list_library_items`, `scrape_library`)

The redesigned library lists items through a Next.js server action, `filterUserLibrary`, five per page. A small script installed before the page loads records the last request the page sends. The tool types into **Search by name** so the page sends one, then repeats it with an empty query and a page size of 2000 (up to 50 pages). One request covers a whole library: 1,521 entries in about 10 seconds on a real account.

- Revealed keys come straight from the response (`redemptionData.keyFormatted`).
- Entries without a key (download-only items) are dropped.
- If the results don't add up to Humble's reported total, a warning is logged.
- Nothing is revealed. Unrevealed keys are written with an empty `key`.

### KeysScraper (DOM, old site)

**Module**: `humble_bundle_keys/scraper.py`

Reads the old `/home/keys` table. Kept for accounts that still see the old site. After loading `/home/keys` it checks the final URL; if it landed on `/home/library` instead, it stops with a pointer to `--scraper library` rather than waiting about 20 seconds for table selectors that no longer exist.

### ChoiceClaimer (`--claim-choice`, old site)

**Module**: `humble_bundle_keys/choice.py`

For Choice content where the key hasn't been allocated yet. Two-step POST:

1. `POST /humbler/choosecontent` registers the user's choice
2. `POST /humbler/redeemkey` reveals the now-allocated key

Re-uses the orders ApiScraper already fetched. Without the API (the redesigned site) it prints an error and does nothing.

### BrowserChoiceClaimer (`--browser-claim`, old site)

**Module**: `humble_bundle_keys/browser_choice.py`

For cases where the API can't even *see* the games: legacy "pick N of M" Choice months where unselected games only exist in the membership page's rendered DOM. Drives Chromium through the full claim UI on `/membership/<slug>`, using the order list to find the month slugs.

### Next.js month claim (`--browser-claim --membership-only <month>`, new site)

**Module**: `humble_bundle_keys/nextjs_choice.py` (`claim_month`)

Used when the order list is unavailable and a month is named. It turns the slug into the month's subtitle (matching "Humble Choice", "Humble Monthly" and plain "Monthly" eras), types it into **Search by name**, and repeats that search with a page size large enough for the month, since Humble's 5-per-page pagination can skip items. If the repeated request fails it pages through the results, after resetting saved Sort & Filter choices.

For each unrevealed, unexpired item it opens `/home/library/content/<id>`, clicks **Reveal**, and reads the key from the page's React Server Components payload. `--max-claims` caps Reveal clicks; `--no-reveal` and `--dry-run` skip them. See [[Choice Claim Flow]].

---

## Shared concerns

### Cloudflare bypass

See [[Cloudflare Bypass]] for the full explanation. In short: all state-changing POSTs must go through a real headed browser because Cloudflare fingerprints TLS handshakes and rejects Playwright's bare `APIRequestContext` as bot traffic.

Individual transient 403s are automatically retried up to 3 times with exponential backoff (1s, 2s delays). This handles the observed pattern where Cloudflare occasionally challenges a single request in an otherwise-successful run.

### Pre-skip for structural keytypes

Before attempting a reveal POST, the API path checks each tpk's `machine_name` against known structurally-unrecoverable categories (`softwarebundle`, `voucher`, `keyless`, `freegame`). Entries in these categories are pre-skipped, saving ~1s per entry that would otherwise result in a wasted round-trip with no key returned.

### Order cache

**Module**: `humble_bundle_keys/_orders_cache.py`

Per-gamekey JSON cache at `~/.humble-bundle-keys/orders-cache/<gamekey>.json` with 6h TTL, used by the API path. Cuts repeat run time a lot for large libraries. Auto-invalidates when a successful reveal changes an order. The library scan doesn't use it.

### CSV merge identity

**Module**: `humble_bundle_keys/exporter.py`

Rows are identified by `(humble_url, game_title, platform)`, never `bundle_name`, because earlier versions extracted it from the wrong API field.

The redesign changed every link (`/downloads?key=...` became `/home/library/content/<id>`), so that identity alone would list every key twice when merging a new run into an older CSV. When the URL-based identity doesn't match, a new row is paired with an old one:

- on the key itself, when the title also matches; or
- for unrevealed keys, on title + platform + bundle, only when exactly one older row fits.

The new link wins and older details such as OS support are kept. See [[Output Format]].

### Key status and expiry

**Module**: `humble_bundle_keys/expiry.py`

Computes `key_status` (`revealed`, `unrevealed`, `expired`) for every row on each write, and builds the post-run list of keys whose reveal deadline is within `--expiring-within` days. It reads deadlines in every form the scrapers produce: ISO timestamps from the new library, "Must be redeemed by January 6th, 2027" from the old site, and "Expired" from the old API.

### Diagnose sanitizer

**Module**: `humble_bundle_keys/diagnose.py`

The `diagnose` subcommand captures debug artifacts and sanitizes them:
- Steam-shaped keys → `REDACTED-KEY`
- Email addresses → `REDACTED@example.com`
- `?gamekey=` URL parameters → `REDACTED-GAMEKEY`
- Sensitive HTTP headers → stripped entirely

---

## Module map

```
humble_bundle_keys/
├── __init__.py           Package version
├── __main__.py           python -m humble_bundle_keys
├── cli.py                argparse + subcommand dispatch + summary + expiry report
├── flows.py              Scan, claim and export flows shared by the CLI and the app (progress and confirm callbacks)
├── gui/                  Desktop app: pywebview window (app.py), its page (index.html), table rows (rows.py)
├── auth.py               Persisted-session login (Ory cookie detection), env-var fallback, browser channel choice
├── api.py                ApiScraper — JSON API path (old site)
├── nextjs_choice.py      Library scan + Choice month reveals on the Next.js site
├── choice.py             ChoiceClaimer — two-step Choice claim via API (old site)
├── browser_choice.py     BrowserChoiceClaimer — /membership/<slug> claim (old site)
├── scraper.py            DOM scraper for /home/keys (old site; detects the redirect)
├── expiry.py             key_status and reveal-deadline parsing
├── diagnose.py           Sanitized debug-capture subcommand
├── exporter.py           CSV writer + merge-with-existing
├── models.py             GameKey, ExtractStats, CSV_HEADERS
├── _browser_fetch.py     post_form_in_browser() — Cloudflare-friendly POSTs
└── _orders_cache.py      Per-gamekey JSON cache
```

Tests mirror the module structure in `tests/`.

---

## Why separate modes?

The flows have different cost/risk/coverage profiles. Collapsing them into one mode would force a bad tradeoff:

| Aspect | API reveal (old) | Library scan (new) | Choice claim API (old) | Browser claim |
| --- | --- | --- | --- | --- |
| Speed | Fast (~1s per reveal) | One request for the library | Fast (2 POSTs) | Slow (seconds per key, full page) |
| Visibility | Background | Background | Background | Visible browser window |
| Changes Humble state | Yes (reveals) | No | Yes | Yes |
| Coverage | Most of library | Whole library, revealed or not | Modern Choice only | One month (new site) or everything the API can't see (old site) |

On the old site a typical full run is `humble-bundle-keys --browser-claim --merge -v`. On the redesigned site, run `humble-bundle-keys --merge` for the whole library, then `--browser-claim --membership-only <month>` for each month whose keys you want revealed.
