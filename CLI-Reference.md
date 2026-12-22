# CLI Reference

## Main command

```bash
humble-bundle-keys [OPTIONS]
```

## Core flags

| Flag | Description |
| --- | --- |
| `--dry-run` | Read-only mode. Walk everything, don't click Redeem, don't claim Choice games. Use this first. |
| `--no-reveal` | Extract metadata only — don't click Redeem (or Reveal, on the redesigned site) on hidden keys. Already-revealed keys are still extracted. |
| `--scraper MODE` | `auto` (default), `api` or `library`. See [Scraper selection](#scraper-selection). |
| `--expiring-within DAYS` | After the run, list unrevealed keys whose reveal deadline is within DAYS days, soonest first, and count keys that already expired unrevealed. Default: 30. `0` turns the list off. |
| `-v` / `-vv` | Bump console verbosity. The on-disk log always captures DEBUG regardless. |
| `-y` / `--yes` | Skip confirmation prompts (for CI/scheduled use). |

## Reveal and claim flags

| Flag | Description |
| --- | --- |
| `--reveal-all` | v0.13.0+. Reveal every unrevealed key in the library, soonest deadline first, in a visible browser window. Asks first unless `-y`. Always merges into `--output`, after every key. `--dry-run` lists the keys instead. Can't be combined with `--claim-choice`, `--browser-claim`, `--membership-only`, `--no-reveal` or `--scraper api`. Exit code: 1 if the run ended early (window closed, signed out, repeated errors) or the CSV can't be written, 130 on Ctrl-C. |
| `--claim-choice` | Run the API-based two-step Choice claim flow. |
| `--browser-claim` | Old site: drive `/membership/<slug>` pages in the browser to claim games. Redesigned site: needs `--membership-only`, and reveals that month's keys on `/home/library`. |
| `--membership-only SLUG` | With `--browser-claim`, restrict to one month (e.g. `may-2025`). Required on the redesigned site. A value that isn't `<month>-<year>` is rejected before the browser starts (exit code 2). |
| `--max-claims N` | Hard cap on reveals and claims per run, `--reveal-all` included. Default: 100. It caps attempts, not rows. |
| `--claim-delay-s N` | Polite delay between claims. Default: 3.0 seconds. |

## Output flags

| Flag | Description |
| --- | --- |
| `-o PATH` / `--output PATH` | Custom CSV path. Default: `./humble-bundle-keys.csv` |
| `--merge` | Merge with existing CSV at `--output` instead of overwriting. Rows written before Humble's redesign are matched to the new library's rows, and older CSVs gain the `key_status` column. See [[Output Format]]. |

## Scraper selection

`--scraper` picks how the library is read:

| Value | Behaviour |
| --- | --- |
| `auto` (default) | Try the JSON API; if it fails (it returns 404 on the redesigned site), read the redesigned library pages. If those can't be read either, the run stops with advice to run `diagnose` (exit code 1). |
| `api` | JSON API only (old site). Fails loudly on error. |
| `library` | Read every key on the redesigned `/home/library` pages in one request. Read-only: never reveals keys. Use `--browser-claim --membership-only <month>` to reveal. |

See [[Redesigned Site]] for what changed in November 2026.

`--scraper dom`, which read the old `/home/keys` table, was removed in v0.10.6 along with that scraper. It now stops before opening a browser and points to `--scraper library`.

## Cache flags

These apply to the API path only.

| Flag | Description |
| --- | --- |
| `--no-cache` | Disable the order-detail JSON cache entirely. |
| `--cache-ttl-h N` | Set cache TTL in hours. Default: 6. |
| `--clear-cache` | Delete all cached order data before running. |

## Logging flags

| Flag | Description |
| --- | --- |
| `--log-file PATH` | Override the auto run-log path. |
| `--no-log-file` | Disable the auto run-log entirely. |

## Auth flags

| Flag | Description |
| --- | --- |
| `--force-login` | Discard the saved session and log in fresh. |
| `--no-interactive` | Don't open a browser window for login. Needs `HUMBLE_SESSION_COOKIE` or a valid saved session; fails otherwise. |
| `--storage-state PATH` | Where the saved session lives. Default: `~/.humble-bundle-keys/storage_state.json`. |

## Other flags

| Flag | Description |
| --- | --- |
| `--headless` / `--no-headless` | Run the scraping browser headless (default). First-time login is always headed. |
| `--polite-delay-ms N` | Delay between key reveals on the API path, in ms. Default: 800. |
| `--version` | Print the version and exit. |

`--expand-bundles`, `--max-pages` and `--debug-dir` drove the old keys page. Since v0.10.6 they are hidden from `--help`, do nothing, and print a note saying so; a later version will remove them. For debug captures, use [[Diagnose Command]].

## Subcommands

### `diagnose`

Capture a sanitized debug bundle for filing selector bugs.

```bash
humble-bundle-keys diagnose [OPTIONS]
```

| Flag | Description |
| --- | --- |
| `-o PATH` / `--output-dir PATH` | Where to write `diagnose-<timestamp>/`. Default: `./humble-diagnose` |
| `-p N` / `--pages N` | Pages of the keys table (or the redesigned library list) to capture. Default: 2. |
| `--headless` / `--no-headless` | Default headless; forced off with `--membership-page`. |
| `--membership-page SLUG` | Also capture a specific membership page (e.g. `march-2026`) in a headed browser. |
| `--library-item ID` | v0.7.1+ (v0.7.2 recommended). Redesigned site: also save `/home/library/content/<ID>`, the page with the item's Reveal button. Takes the id or the full link. Read-only. |
| `--membership-wait-s N` | How long to keep the membership browser open. Default: 600. |
| `-v` | Verbose output during capture. |

> On the redesigned site `/home/keys` redirects to `/home/library`; `diagnose` follows the redirect and captures the library instead (v0.7.1 and later; v0.7.2 fixes the saved list data for pages after the first). See [[Diagnose Command]].

Produces a `humble-diagnose/diagnose-<timestamp>/` directory with:
- `raw/` — contains real keys, for local debugging only
- `safe-to-share/` — sanitized version safe to attach to GitHub issues
- `safe-to-share.zip` — convenience zip

### `logout`

Delete the saved session.

```bash
humble-bundle-keys logout
```

### `gui`

v0.8.0+. Open the desktop app. Needs the `[gui]` extra (`pip install 'humble-bundle-keys[gui]'`).

```bash
humble-bundle-keys gui
```

| Flag | Description |
| --- | --- |
| `--debug` | Enable the web inspector. |

See [[Desktop App]].

## Environment variables

| Variable | Description |
| --- | --- |
| `HUMBLE_SESSION_COOKIE` | Your `_simpleauth_sess` cookie value. Takes precedence over saved session. See [[Authentication]] for the redesigned site's Ory login. |
| `HUMBLE_BROWSER` | v0.8.0+. Which browser to drive: `chrome`, `msedge`, `chromium` (Playwright's own), or another Playwright channel such as `chrome-beta`. Default: Chrome, then Edge, then Playwright's Chromium. |

## Examples

```bash
# First-time safe preview
humble-bundle-keys --dry-run -v

# Standard extraction. Old site: reveals pre-allocated keys.
# Redesigned site: reads every key in /home/library, reveals nothing.
humble-bundle-keys -v

# Redesigned site: whole library, merged into an older CSV
humble-bundle-keys --scraper library --merge

# Reveal every unrevealed key, up to 200
humble-bundle-keys --reveal-all --max-claims 200

# Reveal one month's keys (works on both sites)
humble-bundle-keys --browser-claim --membership-only may-2025 -v

# Warn about keys whose reveal deadline is within 60 days
humble-bundle-keys --expiring-within 60

# Old site, full coverage: all three modes
humble-bundle-keys --browser-claim --max-claims 200 --merge -v

# CI/scheduled run with no prompts
HUMBLE_SESSION_COOKIE='...' humble-bundle-keys --browser-claim --membership-only may-2025 -y --max-claims 50

# Clear cache and do a fresh run
humble-bundle-keys --clear-cache -v

# Capture debug bundle for a bug report
humble-bundle-keys diagnose --membership-page march-2026 -v
```

## Full help

For the complete, up-to-date flag list:

```bash
humble-bundle-keys --help
```
