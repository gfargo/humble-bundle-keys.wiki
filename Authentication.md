# Authentication

## How sessions work

`humble-bundle-keys` uses a real Chromium browser for authentication. This means it supports everything a normal browser does: email/password login, 2FA codes, CAPTCHAs, and any other challenge Humble presents.

### Persisted session (default)

On first run, the tool opens a headed Chromium window. You log in normally. The session cookies are saved to:

```
~/.humble-bundle-keys/storage_state.json
```

Every subsequent run reuses this session silently — no browser window, no interaction needed. The session typically lasts 1–4 weeks before Humble expires it.

### Session expiry

When the session expires, the tool detects it (the keys page redirects to login) and opens a fresh browser window for you to log in again. You can also force a fresh login:

```bash
humble-bundle-keys --force-login
```

Or explicitly clear the session:

```bash
humble-bundle-keys logout
```

## CI / scheduled use — environment variable

For automated or headless environments, you can bypass the browser login entirely by providing your session cookie directly:

```bash
export HUMBLE_SESSION_COOKIE='your_simpleauth_sess_value_here'
humble-bundle-keys --no-interactive
```

### How to get the cookie value

1. Open your browser's DevTools (F12)
2. Go to humblebundle.com and ensure you're logged in
3. In DevTools → Application → Cookies → `www.humblebundle.com`
4. Find the cookie named `_simpleauth_sess`
5. Copy its value

### Important notes about the cookie

- The session cookie is bound to your **IP address** and **User-Agent**
- Switching networks (VPN, mobile hotspot) can invalidate it
- The cookie value is long (several hundred characters) — make sure you copy the whole thing
- Store it securely (e.g., GitHub Actions secrets, not in plaintext config files)

## Precedence

When both are available:

1. `HUMBLE_SESSION_COOKIE` environment variable (highest priority)
2. Saved `storage_state.json` file
3. Interactive browser login (fallback)

## Troubleshooting login issues

### "Auth error: /home/keys is still redirecting to login"

Sometimes Humble inserts a region/age-gate page after login. Fix:

1. Open `https://www.humblebundle.com/home/keys` in your normal browser
2. Click through whatever gate it shows
3. Then: `humble-bundle-keys logout && humble-bundle-keys`

### Session invalidated after network change

If you switched WiFi, VPN, or moved to a different network:

```bash
humble-bundle-keys logout
humble-bundle-keys
```

### Cookie not working in CI

Verify:
- The full cookie value was copied (no truncation)
- The CI runner's IP hasn't changed since you captured the cookie
- The User-Agent matches (Playwright's Chromium UA)

For GitHub Actions, store the cookie as a repository secret and reference it:

```yaml
env:
  HUMBLE_SESSION_COOKIE: ${{ secrets.HUMBLE_SESSION_COOKIE }}
```
