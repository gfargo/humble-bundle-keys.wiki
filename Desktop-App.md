# Desktop App

> **Preview, new in v0.8.0.** The window covers the common jobs. Every other option is still CLI-only.

The desktop app is a small window over the same code the CLI runs. It can:

- **Sign in** to Humble once. The session is saved and shared with the CLI.
- **Export my keys**: read every key in your library and save it as a CSV. If the file already exists, the export merges into it.
- Show the keys in a table you can search and filter by status (revealed, unrevealed, expired).
- List **Expiring soon**: unrevealed keys whose reveal deadline falls within the next 7, 30, 90 or 365 days.
- **Reveal a Choice month**, after you confirm.

It reads the redesigned library (`/home/library`), the same as `humble-bundle-keys --scraper library`. See [[Redesigned Site]].

## Install

### Standalone app (no Python needed)

Download the package for your system from the [latest GitHub release](https://github.com/gfargo/humble-bundle-keys/releases/latest):

| System | Packages |
| --- | --- |
| macOS 11+ (Apple silicon and Intel) | `.dmg`, `.zip` |
| Windows 10+ (x64) | `-setup.exe` (installs per user, no admin needed), portable `.zip` |
| Linux x64 (glibc 2.35+) | `.AppImage`, `.deb`, `.rpm`, `.tar.gz` |
| Linux arm64 (glibc 2.39+) | `.AppImage`, `.deb`, `.rpm`, `.tar.gz` |

Each release also includes `humble-bundle-keys-<version>-desktop-SHA256SUMS.txt`. To check a download against it:

```bash
shasum -a 256 -c humble-bundle-keys-0.8.0-desktop-SHA256SUMS.txt --ignore-missing   # macOS
sha256sum -c humble-bundle-keys-0.8.0-desktop-SHA256SUMS.txt --ignore-missing       # Linux
```

**The builds aren't code-signed yet**, so the first launch shows a warning:

- **macOS**: Gatekeeper says the app can't be opened. Right-click the app, choose **Open**, then **Open** again. You only need to do this once.
- **Windows**: SmartScreen shows "Windows protected your PC". Click **More info**, then **Run anyway**.
- **Linux**: no warning. The `.deb` and `.rpm` install to `/opt/humble-bundle-keys` and add a `humble-bundle-keys-desktop` command plus a menu entry. Before running the AppImage, make it executable with `chmod +x`.

### From PyPI

If you already use the CLI:

```bash
pip install 'humble-bundle-keys[gui]'
humble-bundle-keys gui
```

On Linux, pywebview also needs a webview backend. Either run `pip install 'pywebview[qt]'`, or install PyGObject and WebKit2GTK from your distro. `humble-bundle-keys gui --debug` turns on the web inspector.

## Browser

The app doesn't bundle a browser. It drives your installed **Google Chrome** or **Microsoft Edge**, in that order. If neither is installed, it offers to download Playwright's Chromium (about 150 MB, once). Linux arm64 always needs this, because Google ships no Chrome for it. The download goes to the usual per-user folder:

- macOS: `~/Library/Caches/ms-playwright`
- Linux: `~/.cache/ms-playwright`
- Windows: `%LOCALAPPDATA%\ms-playwright`

To fetch it from a terminal instead, run the app's binary with `--install-browser`. With the `.deb` or `.rpm`, that's `humble-bundle-keys-desktop --install-browser`.

The `HUMBLE_BROWSER` environment variable picks the browser here, the same as in the CLI. Set it to `chrome`, `msedge` or `chromium`.

## Using it

### Sign in

Click **Sign in**. If there's no saved session, or it has expired, a browser window opens. Sign in there; two-factor authentication works as usual. The window closes on its own when you're done.

The session is saved to `~/.humble-bundle-keys/storage_state.json`, the same file the CLI uses, so one sign-in covers both. **Sign out** deletes it, like `humble-bundle-keys logout`. See [[Authentication]].

### Export my keys

**Export my keys** asks where to save the CSV, then reads your whole library in the background. **It reveals nothing**: keys you haven't revealed on Humble appear without a key.

If the file you choose already exists, the export merges into it, so keys saved by an earlier run (from the app or the CLI) are kept. The columns are the same as the CLI's; see [[Output Format]].

The app remembers the last CSV it wrote and shows it again the next time it opens. **Open a CSV…** loads any CSV the tool wrote, including one from the CLI.

### Expiring soon

The box above the table lists unrevealed keys whose reveal deadline falls within the window you choose (7, 30, 90 or 365 days), soonest first. Revealed keys and keys already past their deadline aren't listed. The deadlines come from the CSV's `redemption_deadline` column; see [[Output Format]].

### Reveal a Choice month

**This changes your Humble account.** A revealed key can't be un-revealed. See [[What's Claimable]] for what a reveal can and can't recover.

1. Under **Reveal a Choice month**, pick a month. The list shows months in the loaded CSV that have unrevealed keys. To enter one by hand, pick **Another month…** and type a slug like `may-2025`.
2. Click **Reveal this month…**. The app asks for confirmation before it changes anything.
3. A visible browser window opens and reveals that month's keys. It has to be visible because Humble rejects reveals from a hidden browser (see [[Cloudflare Bypass]]). It waits about 3 seconds between reveals.
4. The new keys are merged into the current CSV. If no CSV is open yet, the app asks where to save one. If you cancel that, the keys stay on screen but aren't saved.

This is the same flow as `humble-bundle-keys --browser-claim --membership-only <month>`. See [[Choice Claim Flow]].

Only one action runs at a time. Starting another while one is running shows "Another action is still running."

## Logs

The **Activity** panel shows progress. Each session's full debug log is written to `~/.humble-bundle-keys/runs/run-<timestamp>.log`, alongside the CLI's logs; the newest 20 are kept. Attach the log when you [file an issue](https://github.com/gfargo/humble-bundle-keys/issues).

## What's CLI-only

The CLI can do these things and the app can't:

- The old-site extraction modes (`--claim-choice`, a `--browser-claim` over every month)
- `--max-claims`, `--dry-run`, `--expiring-within`, and the scraper and cache flags
- Session cookies from `HUMBLE_SESSION_COOKIE`, for CI
- The `diagnose` subcommand

See [[CLI Reference]].

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| macOS: "can't be opened because Apple cannot check it" | Right-click the app, choose **Open**. |
| Windows: "Windows protected your PC" | **More info → Run anyway**. |
| `humble-bundle-keys gui` says it needs pywebview | `pip install 'humble-bundle-keys[gui]'` |
| Linux, from pip: the window doesn't open or is blank | Install a webview backend: `pip install 'pywebview[qt]'`. |
| "No browser found" | Accept the Chromium download, or install Chrome or Edge. |
| Sign-in keeps asking again | Click **Sign out**, then **Sign in**. See [[Authentication]]. |
| Anything else | Check the run log above, then see [[Troubleshooting]]. |

## Building it yourself

```bash
pip install -e '.[app]'
pyinstaller packaging/humble-bundle-keys.spec --noconfirm
```

That builds the app for the system you're on. Packaging for each platform, the smoke tests and signing are covered in [packaging/README.md](https://github.com/gfargo/humble-bundle-keys/blob/main/packaging/README.md) and on [[Releasing]].
