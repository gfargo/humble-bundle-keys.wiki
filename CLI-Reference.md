# CLI Reference

## Main command

```bash
humble-bundle-keys [OPTIONS]
```

## Core flags

| Flag | Description |
| --- | --- |
| `--dry-run` | Read-only mode. Walk everything, don't click Redeem, don't claim Choice games. Use this first. |
| `--no-reveal` | Extract metadata only — don't click Redeem on hidden keys. |
| `-v` / `-vv` | Bump console verbosity. The on-disk log always captures DEBUG regardless. |
| `-y` / `--yes` | Skip confirmation prompts (for CI/scheduled use). |

## Choice claim flags

| Flag | Description |
| --- | --- |
| `--claim-choice` | Run the API-based two-step Choice claim flow. |
| `--browser-claim` | Drive `/membership/<slug>` pages in the browser to claim games. |
| `--membership-only SLUG` | With `--browser-claim`, restrict to one month (e.g. `december-2025`). Useful for testing. |
| `--max-claims N` | Hard cap on Choice claims per run. Default: 25. |
| `--claim-delay-s N` | Polite delay between claims. Default: 3.0 seconds. |

## Output flags

| Flag | Description |
| --- | --- |
| `-o PATH` / `--output PATH` | Custom CSV path. Default: `./humble-bundle-keys.csv` |
| `--merge` | Merge with existing CSV at `--output` instead of overwriting. |

## Cache flags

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
| `--no-interactive` | Don't open a browser window for login (requires `HUMBLE_SESSION_COOKIE`). |

## Subcommands

### `diagnose`

Capture a sanitized debug bundle for filing selector bugs.

```bash
humble-bundle-keys diagnose [OPTIONS]
```

| Flag | Description |
| --- | --- |
| `--membership-page SLUG` | Also capture a specific membership page (e.g. `march-2026`). |
| `-v` | Verbose output during capture. |

Produces a `humble-diagnose/diagnose-<timestamp>/` directory with:
- `raw/` — contains real keys, for local debugging only
- `safe-to-share/` — sanitized version safe to attach to GitHub issues
- `safe-to-share.zip` — convenience zip

### `logout`

Delete the saved session.

```bash
humble-bundle-keys logout
```

## Environment variables

| Variable | Description |
| --- | --- |
| `HUMBLE_SESSION_COOKIE` | Your `_simpleauth_sess` cookie value. Takes precedence over saved session. |

## Examples

```bash
# First-time safe preview
humble-bundle-keys --dry-run -v

# Standard extraction (reveals pre-allocated keys)
humble-bundle-keys -v

# Full coverage: all three modes
humble-bundle-keys --browser-claim --max-claims 200 --merge -v

# Claim only one specific month
humble-bundle-keys --browser-claim --membership-only march-2026 -v

# CI/scheduled run with no prompts
HUMBLE_SESSION_COOKIE='...' humble-bundle-keys --browser-claim -y --max-claims 50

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
