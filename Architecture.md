# Architecture

`humble-bundle-keys` combines three orthogonal extraction mechanisms — pick whichever matches what you're trying to claim. They share auth, share the CSV output, and can run in the same invocation.

---

## System overview

```
                        ┌─ ApiScraper ─────────────────────┐
GET /api/v1/user/order ─┤  list every gamekey              │
                        │  fetch each order's tpkd_dict     │── rows ──┐
(default)               │  POST /humbler/redeemkey for      │          │
                        │    each unrevealed tpk            │          │
                        └───────────────────────────────────┘          │
                                                                       │
                        ┌─ ChoiceClaimer ──────────────────┐           │
(--claim-choice)        │  POST /humbler/choosecontent     │           │
                        │  POST /humbler/redeemkey         │── rows ───┤
                        │  (re-uses ApiScraper.orders)     │           │
                        └───────────────────────────────────┘          │
                                                                       │
                        ┌─ BrowserChoiceClaimer ───────────┐           │
                        │  goto /membership/<slug>          │           │
(--browser-claim)       │  click each unclaimed card        │           │
                        │  click "Get Game on Steam"        │── rows ───┤
                        │  wait for keyfield .redeemed      │           │
                        │  extract XXXXX-XXXXX-XXXXX        │           │
                        └───────────────────────────────────┘          │
                                                                       ▼
                                                  merge_with_existing → write_csv
```

---

## Mode details

### ApiScraper (default, always runs)

**Module**: `humble_bundle_keys/api.py`

Hits Humble's private JSON API:

| Endpoint | Purpose |
| --- | --- |
| `GET /api/v1/user/order` | List all your gamekeys |
| `GET /api/v1/order/<gamekey>?all_tpkds=true` | Full tpkd_dict per order |
| `POST /humbler/redeemkey` | Reveal a single key |

Each `tpkd_dict.all_tpks[]` entry is one game. Pre-allocated keys live in `redeemed_key_val`; unrevealed entries have `redeemed_key_val: null` and require a POST to unmask.

### ChoiceClaimer (`--claim-choice`)

**Module**: `humble_bundle_keys/choice.py`

For Choice content where the key hasn't been allocated yet. Two-step POST:

1. `POST /humbler/choosecontent` — registers the user's choice
2. `POST /humbler/redeemkey` — reveals the now-allocated key

Re-uses orders fetched by ApiScraper (no second list-walk).

### BrowserChoiceClaimer (`--browser-claim`)

**Module**: `humble_bundle_keys/browser_choice.py`

Fallback for cases where the API can't even *see* the games — legacy "pick N of M" Choice months where unselected games only exist in the membership page's rendered DOM.

Drives Chromium directly through the full claim UI flow.

---

## Shared concerns

### Cloudflare bypass

See [[Cloudflare Bypass]] for the full explanation. In short: all state-changing POSTs must go through a real headed browser because Cloudflare fingerprints TLS handshakes and rejects Playwright's bare `APIRequestContext` as bot traffic.

Individual transient 403s are automatically retried up to 3 times with exponential backoff (1s, 2s delays). This handles the observed pattern where Cloudflare occasionally challenges a single request in an otherwise-successful run.

### Pre-skip for structural keytypes

Before attempting a reveal POST, the tool checks each tpk's `machine_name` against known structurally-unrecoverable categories (`softwarebundle`, `voucher`, `keyless`, `freegame`). Entries in these categories are pre-skipped, saving ~1s per entry that would otherwise result in a wasted round-trip with no key returned.

### Order cache

**Module**: `humble_bundle_keys/_orders_cache.py`

Per-gamekey JSON cache at `~/.humble-bundle-keys/orders-cache/<gamekey>.json` with 6h TTL. Drastically cuts subsequent run time for large libraries. Auto-invalidates when a successful reveal mutates an order.

### CSV merge identity

**Module**: `humble_bundle_keys/exporter.py`

Uses `(humble_url, game_title, platform)` as the row identity — never `bundle_name`, because earlier versions extracted it from the wrong API field. Using `humble_url` (which carries the stable order gamekey) means old rows collapse cleanly with freshly-extracted rows.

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
├── cli.py                argparse + subcommand dispatch + summary table
├── auth.py               Persisted-session login, env-var fallback
├── api.py                ApiScraper — JSON API path
├── choice.py             ChoiceClaimer — two-step Choice claim via API
├── browser_choice.py     BrowserChoiceClaimer — DOM-driven Choice claim
├── scraper.py            DOM scraper (legacy, mostly replaced by ApiScraper)
├── diagnose.py           Sanitized debug-capture subcommand
├── exporter.py           CSV writer + merge-with-existing
├── models.py             GameKey, ExtractStats, CSV_HEADERS
├── _browser_fetch.py     post_form_in_browser() — Cloudflare-friendly POSTs
└── _orders_cache.py      Per-gamekey JSON cache
```

Tests mirror the module structure 1:1 in `tests/`.

---

## Why three separate modes?

The three flows have genuinely different cost/risk/coverage profiles. Collapsing them into one mode would force a bad tradeoff:

| Aspect | API reveal | Choice claim API | Browser claim |
| --- | --- | --- | --- |
| Speed | Fast (~1s each) | Fast (2 POSTs) | Slow (5–15s, full DOM) |
| Visibility | Background | Background | Visible browser window |
| Coverage | Most of library | Modern Choice only | Everything API can't see |
| Failure mode | Silent no-key | Server rejection | Modal/timing issues |

Users can mix them freely. A typical full-coverage run is `humble-bundle-keys --browser-claim --merge -v`, which runs all three sequentially.
