# Quick Start

> **Humble redesigned its site in November 2026.** The library moved to `/home/library` and the old keys page and order API are gone. You need **v0.7.0 or later** (`uv tool upgrade humble-bundle-keys` or `pip install -U humble-bundle-keys`). If `https://www.humblebundle.com/home/keys` sends you to `/home/library`, follow the **redesigned site** steps below. See [[Redesigned Site]] for details.

## First run — interactive login

The very first time you run the tool, it opens a real Chromium browser window for you to log into Humble Bundle. This supports 2FA, CAPTCHAs, and any other challenge Humble throws at you, because it's a real browser.

```bash
# Recommended: start with a dry-run to see what the tool finds without changing anything.
humble-bundle-keys --dry-run -v
```

1. A Chromium window opens at humblebundle.com's login page
2. Log in normally (email + password, 2FA if enabled). On the redesigned site this happens on `auth.humblebundle.com`
3. Once you're signed in, the tool spots the session cookie, confirms it in a second tab, saves it and closes the window. You have 5 minutes
4. The tool reads your library and reports what it finds

Your session is saved to `~/.humble-bundle-keys/storage_state.json`. Later runs reuse it silently, with no browser window, until the session expires (typically 1–4 weeks). See [[Authentication]].

## Second run — extract everything

Once you've confirmed the dry-run looks right:

```bash
humble-bundle-keys -v
```

This produces `./humble-bundle-keys.csv` with one row per key. What the plain run does depends on which site you see:

- **Redesigned site**: reads every key in `/home/library` in one request. It's read-only: keys you haven't revealed on Humble are listed with an empty `key` and `key_status` = `unrevealed`.
- **Old site**: walks your orders through Humble's JSON API and reveals pre-allocated keys as it goes.

After the run, the tool lists unrevealed keys whose reveal deadline is within 30 days, soonest first. Reveal those first, because an expired key can't be revealed any more.

## Reveal or claim Choice games

### Redesigned site

Reveal every unrevealed key you have (v0.13.0+):

```bash
# See the list first; this reveals nothing
humble-bundle-keys --reveal-all --dry-run

# Then reveal them, soonest deadline first
humble-bundle-keys --reveal-all
```

- The tool says how many keys it found and asks you to type `yes`; `-y` skips that
- Each key is merged into the CSV as soon as it's revealed, so Ctrl-C loses nothing
- It stops after 100 keys; raise that with `--max-claims`

Or reveal one month at a time:

```bash
# Reveal every unrevealed, unexpired key from May 2025, then merge into your CSV
humble-bundle-keys --browser-claim --membership-only may-2025 --merge -v
```

- `--membership-only` is required on the redesigned site. Use `<month>-<year>`, e.g. `may-2025` or `october-2017`
- The tool asks you to type `yes` before revealing anything; `-y` skips that
- `--max-claims` (default 100) caps Reveal clicks per run
- `--merge` keeps the rest of your CSV and fills in the newly revealed keys

### Old site

Claim Choice games across every month in one go:

```bash
# API reveal + browser-driven Choice claim
humble-bundle-keys --browser-claim --max-claims 200 --merge -v
```

- `--browser-claim` drives the membership pages to claim Choice games
- `--max-claims 200` allows up to 200 claims (default is 100)
- `--merge` keeps keys from a previous CSV that this run might miss
- `-v` shows progress in the terminal

## What you get

After the run:

- **CSV**: `./humble-bundle-keys.csv`: one row per key, ready to sort, filter and paste. The `key_status` column says `revealed`, `unrevealed`, `expired`, `unavailable` or `keyless`. See [[Output Format]]
- **Log**: `~/.humble-bundle-keys/runs/run-<timestamp>.log`: full DEBUG-level log for troubleshooting

## Next steps

- Read [[Redesigned Site]] for what changed in November 2026
- Read [[Extraction Modes]] to understand each mode and when to use it
- Read [[CLI Reference]] for all available flags
- Read [[What's Claimable]] to understand the summary output
- If something goes wrong, check [[Troubleshooting]]
