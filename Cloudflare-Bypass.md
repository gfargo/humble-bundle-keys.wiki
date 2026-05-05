# Cloudflare Bypass

## Why headed mode is required

Cloudflare sits in front of `humblebundle.com` and fingerprints HTTP/2 + TLS handshakes. This creates a split behavior:

- **GETs work fine** via Playwright's `APIRequestContext` — read-only requests don't trigger the challenge
- **State-changing POSTs get 403'd** — Cloudflare flags them as bot traffic

This means all `/humbler/redeemkey` and `/humbler/choosecontent` calls must come from a real Chrome browser, not from a programmatic HTTP client.

## How the tool handles it

All POSTs are routed through `page.evaluate("fetch(...)")` inside the actual headed browser:

```javascript
// Executed inside the browser's page context
fetch(url, {
  method: 'POST',
  headers: { 'Content-Type': 'application/x-www-form-urlencoded', ... },
  body: formEncodedData
})
```

This gives us:
- Same TLS handshake as a real user
- Same cookies (sent automatically)
- Same JA3/JA4 fingerprint
- Cloudflare is satisfied

The implementation lives in `humble_bundle_keys/_browser_fetch.py` (`post_form_in_browser()`).

## Auto-headed behavior

Since v0.2.5, the CLI automatically flips to headed mode when the run will mutate state:

- `--reveal` (default) + not `--dry-run` → headed
- `--claim-choice` → headed
- `--browser-claim` → headed (inherently needs a visible browser)

The tool prints a notice when it does this. Users who want headless can combine `--no-reveal --dry-run` for read-only operation.

## What Cloudflare rejection looks like

If you somehow end up making POSTs from headless mode, you'll see:

```
<!DOCTYPE html>... <html class="no-js ie6 oldie">
```

This is Cloudflare's challenge template. The run summary will show "0 keys revealed, N errors" with the HTML snippet in the error details.

## Automatic retry for transient 403s

Even in headed mode, Cloudflare occasionally challenges a single request in an otherwise-successful run (e.g. 1 out of ~200 reveal POSTs). The tool now automatically retries 403 responses up to 3 times with exponential backoff (1s, then 2s delay). This resolves most transient challenges without user intervention.

If a 403 persists after all retries, it's recorded as an error in the summary. Consistent 403s on the same game across multiple runs may indicate a deeper issue worth investigating.

## Headless Chromium also gets flagged

Even the `page.evaluate("fetch(...)")` trick doesn't help in headless mode — Cloudflare detects headless Chromium regardless of how the fetch is initiated. The browser must be headed (visible window) for state-changing operations.

## Impact on CI

For CI/scheduled runs that need to reveal keys or claim Choice games, you need either:

1. A display server (Xvfb on Linux) to run headed Chromium
2. Or use `HUMBLE_SESSION_COOKIE` with `--dry-run` for read-only CI validation

Most CI use cases are read-only (verifying the tool builds and tests pass), which doesn't need a browser at all.
