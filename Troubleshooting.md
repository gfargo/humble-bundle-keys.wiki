# Troubleshooting

## Common errors and fixes

### "0 keys revealed this run, N errors"

**Check the summary's first 5 errors.** If they show `<!DOCTYPE html>... no-js ie6 oldie`, that's Cloudflare blocking the request.

**Fix**: Re-run without `--headless`. Since v0.2.5, the tool auto-flips to headed mode when state will mutate, but if you've overridden somewhere, use `--no-headless` explicitly.

**Note**: Individual transient 403s are now automatically retried (up to 3 attempts with exponential backoff). A single 403 in a large run is normal and usually resolves on retry without user intervention. Worry only if the same game fails consistently across multiple runs.

---

### "Auth error: /home/keys is still redirecting to login"

Sometimes Humble inserts a region/age-gate page after login.

**Fix**:
1. Open `https://www.humblebundle.com/home/keys` in your normal browser
2. Click through whatever gate it shows
3. Then: `humble-bundle-keys logout && humble-bundle-keys`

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

The `choice` category is fixable via `--browser-claim`. The summary now prints a copy-pasteable re-run command with the exact flags and membership slug needed.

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
