# Quick Start

## First run — interactive login

The very first time you run the tool, it opens a real Chromium browser window for you to log into Humble Bundle. This supports 2FA, CAPTCHAs, and any other challenge Humble throws at you — because it's a real browser.

```bash
# Recommended: start with a dry-run to see what the tool finds without changing anything.
humble-bundle-keys --dry-run -v
```

1. A Chromium window opens and navigates to humblebundle.com
2. Log in normally (email + password, 2FA if enabled)
3. Once logged in, the tool detects the session and saves it
4. The browser walks your library and reports what it finds

Your session is saved to `~/.humble-bundle-keys/storage_state.json`. Subsequent runs reuse it silently — no browser window needed until the session expires (typically 1–4 weeks).

## Second run — extract everything

Once you've confirmed the dry-run looks right:

```bash
# Default: walk library + reveal pre-allocated keys
humble-bundle-keys -v
```

This produces `./humble-bundle-keys.csv` with every key the tool could extract.

## Full coverage run

To also claim Humble Choice subscription games:

```bash
# API reveal + browser-driven Choice claim, all in one go
humble-bundle-keys --browser-claim --max-claims 200 --merge -v
```

- `--browser-claim` drives the membership pages to claim Choice games
- `--max-claims 200` allows up to 200 claims (default is 25)
- `--merge` preserves keys from a previous CSV that this run might miss
- `-v` shows progress in the terminal

## What you get

After the run:

- **CSV**: `./humble-bundle-keys.csv` — one row per key, ready to sort/filter/paste
- **Log**: `~/.humble-bundle-keys/runs/run-<timestamp>.log` — full DEBUG-level log for troubleshooting

## Next steps

- Read [[Extraction Modes]] to understand the three modes and when to use each
- Read [[CLI Reference]] for all available flags
- Read [[What's Claimable]] to understand the summary output
- If something goes wrong, check [[Troubleshooting]]
