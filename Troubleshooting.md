# Troubleshooting

## Common errors and fixes

### "0 keys revealed this run, N errors"

**Check the summary's first 5 errors.** If they show `<!DOCTYPE html>... no-js ie6 oldie`, that's Cloudflare blocking the request.

**Fix**: Re-run without `--headless`. Since v0.2.5, the tool auto-flips to headed mode when state will mutate, but if you've overridden somewhere, use `--no-headless` explicitly.

**Note**: Individual transient 403s are now automatically retried (up to 3 attempts with exponential backoff). A single 403 in a large run is normal and usually resolves on retry without user intervention. Worry only if the same game fails consistently across multiple runs.

---

### "Timed out waiting for login" / every run asks you to log in again

**On v0.6.0 or older**: upgrade to v0.7.0. Humble's November 2026 redesign sends `/home/keys` to `/home/library`, and older versions treat that as signed out. See [[Redesigned Site]].

**On v0.7.0**: the error ends with `Last page: …`. If it's `auth.humblebundle.com`, finish the login (including any 2FA email) within 5 minutes. Otherwise Humble may be showing a region/age gate:

1. Open `https://www.humblebundle.com/home/library` in your normal browser
2. Click through whatever gate it shows
3. Then: `humble-bundle-keys logout && humble-bundle-keys`

More in [[Authentication]].

---

### "0 rows" or "Couldn't read your library" on the redesigned site

Humble's library moved to `/home/library` in November 2026 and the old order API returns 404. Upgrade to v0.7.0 and run without `--scraper` (or with `--scraper library`). `--scraper api` only works on the old site. 

**"Oops, something went wrong!"** (or, before v0.12.0, "Timeout 30000ms exceeded" during an export) means Humble's own library page failed after it loaded. From v0.12.1 the tool loads it once more, then tries again in a visible browser window; leave that window open. With `--no-interactive` it never opens a window, so add `--no-headless` there if you have a display.

If it still says "Couldn't read your library", attach the run log to an issue: it records what the page showed and the HTTP status Humble answered with. On the command line, also run `humble-bundle-keys diagnose -v` and attach `safe-to-share.zip` to an issue. See [[Redesigned Site]].

---

### "0 cards found on /membership/\<slug\>"

Either:
- The slug is wrong (check it loads in your browser)
- You're not subscribed to that month (the page renders empty for non-members)

The tool walks every order's slug — orders for months you weren't subscribed to will get `0 cards`. This is harmless.

---

### "Key field never populated within timeout"

Humble's claim took longer than 30 seconds.

**Fixes**:
- Re-run (often transient)
- Bump `--claim-delay-s` and try again
- If reproducible on a specific game, capture a diagnose bundle and open an issue:

```bash
humble-bundle-keys diagnose --membership-page <slug> -v
```

---

### "Reveal calls succeeded but didn't return a key"

Read the categorization in the summary. Most of these are structurally not auto-redeemable (vouchers, keyless, software bundles). See [[What's Claimable]] for the full breakdown.

This only happens on the old site. The `choice` category is fixable via `--browser-claim`. The summary now prints a copy-pasteable re-run command with the exact flags and membership slug needed.

**Note**: Entries categorized as `softwarebundle`, `voucher`, `keyless`, or `freegame` are now pre-skipped before attempting a reveal POST — they won't appear as errors or silent-no-key entries. Instead, they show up in a separate "Pre-skipped" line in the summary.

---

### Selector breakage (tool stops finding buttons/cards)

Humble periodically redesigns their frontend. If selectors stop matching:

1. Run `humble-bundle-keys diagnose -v`
2. Attach the resulting `safe-to-share.zip` to a [GitHub issue](https://github.com/gfargo/humble-bundle-keys/issues)

The bundle is sanitized — keys are replaced with `REDACTED-KEY`, emails with `REDACTED@example.com`, and order gamekeys with `REDACTED-GAMEKEY`.

---

### Session expired / "Please log in"

Sessions typically last 1–4 weeks. When they expire:

```bash
humble-bundle-keys logout
humble-bundle-keys
```

Or force a fresh login directly:

```bash
humble-bundle-keys --force-login
```

---

### Slow runs on large accounts

If you have hundreds of orders, the first run can take a few minutes (one API call per order). Subsequent runs are much faster thanks to the order cache (6h TTL by default).

To speed things up:
- Let the cache do its job — don't use `--no-cache` unless debugging
- Use `--cache-ttl-h 24` for even longer caching if your library doesn't change often
- The tool shows progress with `-v`

---

### A key shows "Unavailable", or "Humble is out of keys"

From v0.11.1. **Unavailable** means the key's page in your Humble library says "page not found", while Humble's library list still shows the game (often with a deadline months away). Humble does this when it withdraws a game from a month; Streets of Rage 4 from December 2025 Humble Choice is one reported case. Retrying won't help, so the app stops offering it until your next export rechecks it. If many keys turn Unavailable at once, check your sign-in (an expired session can also show "page not found"), then export again. If the page really is gone, contact Humble support.

**Out of keys** means Humble showed "Unable to Redeem: this is temporarily out of stock". The key stays Unrevealed; Humble says it emails you when it's back. Try again later.

**"Humble has signed you out"** (v0.12.1+): the sign-in ended part way, so the run stopped. Sign in again and run it again; keys already revealed are saved. In v0.11.1 to v0.12.0 this could mark the remaining keys Unavailable by mistake. An export clears those marks.

**"Couldn't write to ...csv"** (v0.12.1+): another program has the file open, usually Excel on Windows. Close it there. The keys are kept, and written with the next one.

**"The browser window closed before the app was done with it"** (v0.11.3+; before that, "Target page, context or browser has been closed"): the reveal window was closed, or Chrome quit, while the app was still using it. Reveals and exports open a visible window that closes by itself when the task ends; leave it open until then. Anything already revealed is saved in the CSV, and Reveal all stops at once and says how far it got.

To send a run log with a report, use **Help → Open Log Folder** in the desktop app. It opens `~/.humble-bundle-keys/runs/` (on Windows `C:\Users\<you>\.humble-bundle-keys\runs\`), which holds the 20 most recent logs, one per launch; error messages in the app name the file. Keys appear only as their first five characters, but the log is a full debug log, so look it over before posting it publicly.

---

### Desktop app problems

Gatekeeper and SmartScreen warnings, a blank window on Linux, and "No browser found" are covered on [Desktop App → Troubleshooting](Desktop-App#troubleshooting).

---

## Getting help

If none of the above fixes your issue:

1. Run with `-vv` for maximum console output
2. Check the auto-generated log at `~/.humble-bundle-keys/runs/run-<timestamp>.log`
3. If it's a selector/API issue, capture a diagnose bundle (see [[Diagnose Command]])
4. Open a [GitHub issue](https://github.com/gfargo/humble-bundle-keys/issues) with:
   - The error message or unexpected behavior
   - Your Python version (`python --version`)
   - The tool version (`humble-bundle-keys --version` or `pip show humble-bundle-keys`)
   - The `safe-to-share.zip` if applicable
