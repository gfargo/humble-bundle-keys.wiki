# Authentication

## How sessions work

`humble-bundle-keys` uses a real Chromium browser for authentication. This means it supports everything a normal browser does: email/password login, 2FA codes, CAPTCHAs, and any other challenge Humble presents.

### Persisted session (default)

On first run, the tool opens a headed Chromium window at `https://www.humblebundle.com/login`. You log in normally. The session cookies are saved to:

```
~/.humble-bundle-keys/storage_state.json
```

Every later run reuses this session silently: no browser window, no interaction needed. The session typically lasts 1–4 weeks before Humble expires it. Before using it, the tool asks Humble's login service whether the session is still active; if not, it opens the login window again.

> Up to v0.8.4 that check only looked at the library page after 2 seconds. The redesigned site sends a signed-out reader to the login page from JavaScript, sometimes later, so an expired session could pass: the desktop app said "Signed in." without opening a window, then the export failed with "Couldn't read your library" on `auth.humblebundle.com/login`. Fixed in v0.8.5 ([#22](https://github.com/gfargo/humble-bundle-keys/pull/22)). On older versions, sign out and sign in again.

### Login on the redesigned site (Ory)

Since Humble's November 2026 redesign (see [[Redesigned Site]]), sign-in runs through an Ory login on `auth.humblebundle.com`. That flow doesn't always send the login tab back to a store page; it can leave it on `/login`. So the login window (since v0.7.0) doesn't wait for a particular URL. It:

1. Watches for a session cookie, which every tab shares: `ory_session_*` (new site) or `_simpleauth_sess` (old site). The login tab reaching any `www.humblebundle.com` page other than `/login` also counts as a hint.
2. When it sees one, opens a **separate tab** to confirm the session, at most every 5 seconds. Your login tab is never navigated away. A cookie set before you finish 2FA doesn't close the window early: the check fails and the window keeps waiting.
3. Saves the session and closes the window once the check passes.

You have 5 minutes to finish. If time runs out, the error names the page it stopped on, e.g. `Timed out waiting for login. … Last page: auth.humblebundle.com/login`.

### How the tool decides you're signed in

It loads `https://www.humblebundle.com/home/keys` and looks at where it ends up:

| Final URL | Meaning |
| --- | --- |
| `/home/library` (new site: `/home/keys` redirects there) | Signed in |
| `/home/keys` (old site) | Signed in |
| `auth.humblebundle.com/...` or any `/login` page | Signed out |

Versions before 0.7.0 required `/home/keys` in the final URL, so on the redesigned site every valid session looked signed out and the run ended with "Timed out waiting for login". Upgrade if you see that.

### Session expiry

When the session expires, the tool detects it (the check above lands on a login page) and opens a fresh browser window for you to log in again. You can also force a fresh login:

```bash
humble-bundle-keys --force-login
```

Or explicitly clear the session:

```bash
humble-bundle-keys logout
```

## CI / scheduled use — environment variable

For automated or headless environments, you can skip the browser login by providing your session cookie directly:

```bash
export HUMBLE_SESSION_COOKIE='your_simpleauth_sess_value_here'
humble-bundle-keys --no-interactive
```

The tool sets this value as a `_simpleauth_sess` cookie on `.humblebundle.com`, then runs the same signed-in check as above. If the check fails, the run stops with "HUMBLE_SESSION_COOKIE is set but the resulting session isn't authenticated."

> **Redesigned site:** the variable only sets `_simpleauth_sess`. If your account signs in through Ory and the check fails with this cookie alone, use a saved `storage_state.json` instead: log in once interactively on a machine with a display, then copy `~/.humble-bundle-keys/storage_state.json` to the runner (or point `--storage-state` at it). Treat that file like a password.

### How to get the cookie value

1. Open your browser's DevTools (F12)
2. Go to humblebundle.com and make sure you're logged in
3. In DevTools → Application → Cookies → `www.humblebundle.com`
4. Find the cookie named `_simpleauth_sess`
5. Copy its value

### Important notes about the cookie

- The session cookie is bound to your **IP address** and **User-Agent**
- Switching networks (VPN, mobile hotspot) can invalidate it
- The cookie value is long (several hundred characters), so make sure you copy the whole thing
- Store it securely (e.g., GitHub Actions secrets, not in plaintext config files)

## Precedence

When more than one is available:

1. `HUMBLE_SESSION_COOKIE` environment variable (highest priority)
2. Saved `storage_state.json` file
3. Interactive browser login (fallback; disabled by `--no-interactive`)

## Troubleshooting login issues

### "Timed out waiting for login"

- **On v0.6.0 or older:** upgrade. Those versions can't recognise a signed-in session on the redesigned site.
- **On v0.7.0:** the message ends with `Last page: <host><path>`. If that's `auth.humblebundle.com`, the login (often the 2FA email step) wasn't finished within 5 minutes; re-run and complete it. If it's a store page, Humble may be showing a region or age gate: open `https://www.humblebundle.com/home/library` in your normal browser, click through the gate, then run `humble-bundle-keys logout && humble-bundle-keys`.

### Saved session keeps sending you to login

Sometimes Humble inserts a region/age-gate page after login. Fix:

1. Open `https://www.humblebundle.com/home/library` in your normal browser
2. Click through whatever gate it shows
3. Then: `humble-bundle-keys logout && humble-bundle-keys`

### Session invalidated after network change

If you switched WiFi, VPN, or moved to a different network:

```bash
humble-bundle-keys logout
humble-bundle-keys
```

### Cookie not working in CI

Check:
- The full cookie value was copied (no truncation)
- The CI runner's IP hasn't changed since you captured the cookie
- The User-Agent matches (Playwright's Chromium UA)
- On the redesigned site, see the note above about using `storage_state.json`

For GitHub Actions, store the cookie as a repository secret and reference it:

```yaml
env:
  HUMBLE_SESSION_COOKIE: ${{ secrets.HUMBLE_SESSION_COOKIE }}
```
