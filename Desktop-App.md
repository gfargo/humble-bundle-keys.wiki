# Desktop App

> **Preview.** The window covers the common jobs. Every other option is still CLI-only. This page describes v0.13.0. v0.8.1 reworded the window and moved the reveal confirmation into it; v0.8.2 fixed signing in with 2FA; v0.8.3 stopped the export summary counting expired keys as unrevealed; v0.8.4 added the full revealed / unrevealed / expired split to the Activity log; v0.8.5 fixed an expired sign-in passing the sign-in check and added a warning when the Intel build runs on an Apple silicon Mac; v0.9.0 added the About panel, an update check, the File and Help menus and the footer. v0.9.2 put the app icon in the header and the About panel. v0.10.0 added revealing one key at a time. v0.10.1 made titles open their Humble page and made a failed reveal say what the page showed. v0.10.2 labels copies of the same game. v0.10.3 makes the reveal dialog name which copy it reveals. v0.11.0 added **Reveal all unrevealed…**. v0.11.1 marks keys Humble has withdrawn as Unavailable and says when a key is out of stock. v0.11.2 makes a month reveal name the games it couldn't reveal. v0.11.3 says plainly when the browser window was closed mid-task. v0.12.0 recognises games with no key ("Redeem on Epic Games") and asks Humble for its pages in English. v0.12.1 retries a failed export in a visible window and stops a reveal when Humble signs you out. v0.13.0 updates the table during a Reveal all.

The desktop app is a small window over the same code the CLI runs. It can:

- **Sign in** to Humble once. The session is saved and shared with the CLI.
- **Export my keys**: read every key in your library and save it as a CSV. If the file already exists, the export merges into it.
- Show **Your keys** in a table you can search and filter by status (Revealed, Unrevealed, Expired).
- List **Expiring soon**: unrevealed keys whose reveal deadline falls within the next 7, 30, 90 or 365 days.
- **Reveal one key**, **a whole Choice month**, or **every unrevealed key at once**, after you confirm.

It reads the redesigned library (`/home/library`), the same as `humble-bundle-keys --scraper library`. See [[Redesigned Site]].

![The desktop app after an export of a sample library: 12 keys saved, three keys in Expiring soon with Reveal key… and Reveal month… links, the key table with 6 revealed, 4 unrevealed and 2 expired, a Reveal… link under each unrevealed key, and the Activity panel.](images/desktop-app-main.png)

*The window after an export, on a sample CSV with invented keys.*

## Install

### Standalone app (no Python needed)

Download the package for your system from the [latest GitHub release](https://github.com/gfargo/humble-bundle-keys/releases/latest):

| System | Packages |
| --- | --- |
| macOS 11+, Apple silicon (M1 and later) | `-macos-arm64.dmg`, `-macos-arm64.zip` |
| macOS 11+, Intel | `-macos-x64.dmg`, `-macos-x64.zip` |
| Windows 10+ (x64) | `-setup.exe` (installs per user, no admin needed), portable `.zip` |
| Linux x64 (glibc 2.35+) | `.AppImage`, `.deb`, `.rpm`, `.tar.gz` |
| Linux arm64 (glibc 2.39+) | `.AppImage`, `.deb`, `.rpm`, `.tar.gz` |

**On a Mac, pick the build for your chip.** Apple menu → **About This Mac**: "Chip: Apple M…" means Apple silicon (`arm64`), "Processor: … Intel" means Intel (`x64`). The Intel build does run on Apple silicon, through Rosetta, but so does the Chrome it opens: the sign-in window lags by seconds and reading your library can time out. From v0.8.5 the app warns about this in the Activity panel when it opens, and names the file to download instead.

Each release also includes `humble-bundle-keys-<version>-desktop-SHA256SUMS.txt`. To check a download against it (here for v0.8.5):

```bash
shasum -a 256 -c humble-bundle-keys-0.8.5-desktop-SHA256SUMS.txt --ignore-missing   # macOS
sha256sum -c humble-bundle-keys-0.8.5-desktop-SHA256SUMS.txt --ignore-missing       # Linux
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

The app doesn't bundle a browser. It drives your installed **Google Chrome** or **Microsoft Edge**, in that order. If neither is installed, it asks **Download a browser for the app?** and offers to download Playwright's Chromium (about 150 MB, once). Linux arm64 always needs this, because Google ships no Chrome for it. The download goes to the usual per-user folder:

- macOS: `~/Library/Caches/ms-playwright`
- Linux: `~/.cache/ms-playwright`
- Windows: `%LOCALAPPDATA%\ms-playwright`

To fetch it from a terminal instead, run the app's binary with `--install-browser`. With the `.deb` or `.rpm`, that's `humble-bundle-keys-desktop --install-browser`.

The `HUMBLE_BROWSER` environment variable picks the browser here, the same as in the CLI. Set it to `chrome`, `msedge` or `chromium`.

## Using it

### Sign in

Click **Sign in**. If there's no saved session, or it has expired, a browser window opens on Humble's sign-in page. Sign in there, including your 2FA code if Humble asks for one. The window closes on its own when you're done, and you have 5 minutes. Don't close it yourself: that cancels the sign-in, and the Activity panel says "The sign-in window was closed before you finished signing in."

Once you're signed in, the header shows **Signed in since** and a date, and the button reads **Check sign-in**.

The session is saved to `~/.humble-bundle-keys/storage_state.json`, the same file the CLI uses, so one sign-in covers both. **Sign out** deletes it, like `humble-bundle-keys logout`.

> Up to v0.8.1 the window could close a few seconds after the password, before Humble asked for the 2FA code. Fixed in v0.8.2 ([#19](https://github.com/gfargo/humble-bundle-keys/pull/19)): update if you're on an older version. See [[Authentication]].

### Export my keys

**Export my keys** asks where to save the CSV, then reads your whole library in the background. A status line beside the buttons shows what it's doing and for how long; large libraries take a few minutes. **It reveals nothing**: keys you haven't revealed on Humble appear without a key.

If the file you choose already exists, the export merges into it, so keys saved by an earlier run (from the app or the CLI) are kept. The columns are the same as the CLI's; see [[Output Format]].

When it finishes, the status line says how many keys it saved, where, and how long it took. The Activity panel also gives the split, for example "Saved 12 keys to keys.csv. 6 revealed, 4 unrevealed, 2 expired.", counted the same way as the table's filter chips (v0.8.4+). **Open a CSV…** reports the same split. If the export fails, the status line says so and the Activity panel says what to do next.

The app remembers the last CSV it wrote and shows it again the next time it opens. **Open a CSV…** loads any CSV the tool wrote, including one from the CLI. You can also drop a CSV on the window (v0.10.6+); anything else dropped there is refused with a note in Activity.

### Your keys

The table shows each key's **Title**, **Store** (Steam, GOG, Epic...), **Bundle**, **Status** (Revealed, Unrevealed, Expired, Unavailable, or On Epic for a game with no key) and **Reveal by** (the deadline, or — if there is none). Click a column heading to sort by it, or Tab to it and press Enter or Space (v0.10.6+). Sorting ignores case and reads numbers in titles as numbers, so "Game 2" comes before "Game 10"; keys with no deadline stay at the bottom either way. Click a game's title (marked ↗) to open that key's page on humblebundle.com in your browser; titles in Expiring soon work the same way.

Humble sometimes lists the same game more than once in one bundle: a second copy, or a gift copy. Each is its own entry with its own key, so the table keeps them all and labels them **copy 1 of 2**, **copy 2 of 2** under the title. Click each title to compare them on humblebundle.com. The search box matches titles and bundles; the chips filter by status and show how many keys each has. With nothing loaded, the table offers **Export my keys** and **Open a CSV…**.

### Expiring soon

The box above the table lists unrevealed keys whose reveal deadline falls within the window you choose (7, 30, 90 or 365 days), soonest first. Revealed keys and keys already past their deadline aren't listed. The deadlines come from the CSV's `redemption_deadline` column; see [[Output Format]]. Each key has **Reveal key…** (see below) and, for a Choice or Monthly key, **Reveal month…**.

### Reveal one key

From v0.10.0, every unrevealed key in the table has a **Reveal…** link under its status, and every key in Expiring soon has **Reveal key…**.

**This changes your Humble account.** A revealed key can't be un-revealed.

1. Click **Reveal…** (or **Reveal key…**). Before any browser opens, the app asks **Reveal \<game\>?** and names the bundle it came from. When Humble lists the game more than once in that bundle, the question names the copy too, for example **Reveal Hades II (copy 2 of 2)?**, so you know which key you are revealing. **Keep hidden** (or Esc) cancels; **Reveal key** goes ahead.

   ![The app asking Reveal Pentiment? The dialog names May 2025 Humble Choice, says Humble then counts the game as claimed and that a browser window opens for a few seconds, and has Keep hidden focused next to a blue Reveal key button.](images/desktop-app-reveal-key.png)

2. A visible browser window opens on that key's page in your Humble library, clicks Reveal, reads the key and closes. If the key was already revealed on humblebundle.com, the app reads it without clicking anything.
3. The key is merged into the current CSV and shown beside the buttons, where you can select and copy it. If no CSV is open yet, the app asks where to save one.

This works for Choice, Monthly and bundle keys alike. The link only appears on rows that point to their own page in your library, which every export from v0.7 on does. A CSV written before v0.7 has no such links: click **Export my keys** again to get them. The app looks for Humble's Reveal button for up to 10 seconds. If it finds none, the Activity panel says what the page showed instead. You can always click the title to open the page and reveal the key on humblebundle.com.

When a reveal doesn't produce a key, the line beside the buttons says why, so you know whether trying again can help:

- **"\<game\> isn't on Humble any more. Marked Unavailable."** (v0.11.1+) The entry's page says "page not found", though Humble's library list still shows it, often with a deadline months away. Humble does this when it withdraws a game from a month. The row's status becomes **Unavailable**: it loses its Reveal link, leaves Expiring soon, and Reveal all and Reveal month skip it. An **Unavailable** chip appears above the table. The next **Export my keys** re-reads Humble's list and checks it again. If "page not found" shows up for keys you know are there, check your sign-in first (**Check sign-in**).
- **"\<game\> has no key to reveal."** (v0.12.0+) The page offers **Redeem on Epic Games** instead of Reveal: Humble adds the game straight to a linked Epic account. The row becomes **On Epic**, loses its Reveal link, and gets a **No key** chip. It stays in Expiring soon with **Redeem on Humble ↗**, which opens its page so you can redeem it there before the date. The app doesn't redeem it for you; that would mean signing in to Epic.
- **"Humble is out of keys for \<game\>."** (v0.11.1+) Humble answered with "Unable to Redeem: this is temporarily out of stock", and says it emails you when the game is back. The key stays Unrevealed. Try again later.
- **"\<game\> wasn't revealed."** Anything else; the Activity panel says what the page showed.

### Reveal a Choice month

**This changes your Humble account.** A revealed key can't be un-revealed. See [[What's Claimable]] for what a reveal can and can't recover.

1. Under **Reveal a Choice month**, pick a month. The list shows months in the loaded CSV that have unrevealed keys, with the month whose keys expire first selected. To enter one by hand, pick **Another month…** (**Choose a month…** when no CSV is loaded) and type a month like `May 2025`.
2. Click **Reveal this month…**. Before any browser opens, the app asks **Reveal \<month\>?** and says how many keys it will reveal. **Keep hidden** (or Esc) cancels; **Reveal N keys** goes ahead. Humble counts a game as claimed once its key is shown.
3. A visible browser window opens and reveals that month's keys. It has to be visible because Humble rejects reveals from a hidden browser (see [[Cloudflare Bypass]]). It waits about 3 seconds between reveals.
4. The new keys are merged into the current CSV. If no CSV is open yet, the app asks where to save one. If you cancel that, the keys stay on screen but aren't saved.
5. From v0.11.2 the run ends by naming every game it couldn't reveal, grouped by why, in the Activity panel and beside the buttons. For example: "Not revealed in December 2025: Streets of Rage 4 (no longer on Humble, now marked Unavailable); Guardians of the Galaxy (out of stock at Humble, try again later)." Games with no reveal button the app recognised are listed too; reveal those from their title on humblebundle.com.

Games already marked Unavailable or On Epic are left out.

This is the same flow as `humble-bundle-keys --browser-claim --membership-only <month>`. See [[Choice Claim Flow]].

### Reveal all unrevealed keys

From v0.11.0, **Reveal all N unrevealed…** in the toolbar (or **File → Reveal All Unrevealed Keys…**) reveals every unrevealed key in the table in one go: Choice and Monthly keys and bundle keys alike. The button shows how many keys it will reveal.

**This changes your Humble account.** A revealed key can't be un-revealed, and Humble counts each game as claimed once its key is shown. See [[What's Claimable]].

1. Click **Reveal all N unrevealed…**. Before any browser opens, the app asks **Reveal all N unrevealed keys?** and says roughly how long it will take: about 15 seconds a key. **Keep hidden** (or Esc) cancels; **Reveal N keys** goes ahead. If no CSV is open yet, the app asks where to save one first.
2. A visible browser window opens and reveals the keys one at a time, the ones that expire soonest first, with about 3 seconds between keys. The line beside the buttons says which key it's on, and from v0.13.0 the table and its counts update after each one. Leave the window open.
3. **Each key is merged into the CSV as soon as it's revealed.** Click **Stop** next to the button to end the run after the current key. If the run stops for any reason (Stop, a closed window, a crash), every key revealed so far is already saved, and the next Reveal all carries on with the rest.

A key the app can't reveal is skipped and named in the Activity panel; reveal it from its title on humblebundle.com. A key Humble has withdrawn is marked Unavailable and an out-of-stock key is left for later, as described under Reveal one key, and the summary at the end counts each kind. The run ends if Humble signs you out (v0.12.1+; click **Sign in**, then run it again) or after three errors in a row. The app never reveals more keys than the number it asked about. Unrevealed rows from a CSV written before v0.7 don't link to their own library page, so Reveal all counts them, skips them, and says to click **Export my keys** again.

It works from the loaded table, not from Humble's order list (which Humble removed in November 2026), so export or open your CSV first to reveal everything your library holds.

Only one action runs at a time: the buttons are disabled while one is running.

### Updates

From v0.9.0 the app checks GitHub for a newer release when it opens, at most once a day. It doesn't download or install anything: the builds aren't code-signed, so the app can't safely replace itself. When a newer version is out:

- the footer shows **Get version X**, which opens the release page;
- the Activity panel names the file for your computer, for example `humble-bundle-keys-0.9.1-macos-arm64.dmg`. An Intel build running on an Apple silicon Mac is pointed at the arm64 file.

Download it, install it over the old one, and your sign-in and CSV files are kept. To check at any time, use **Check for Updates…** (in the **Humble Bundle Keys** menu on macOS, in **Help** on Windows and Linux) or **Check now** in the About panel. To turn the launch check off, untick **Check for updates when the app opens** in About. The check sends one request to `api.github.com` with the app's version in the User-Agent, nothing else.

A pip install gets the same check and is told to run `pip install --upgrade 'humble-bundle-keys[gui]'`.

### About and the menus

**About** (in the footer, or **Help → About Humble Bundle Keys**) shows the version, what the app does, its licence, links to the source and this page, and ways to support the app: **Sponsor on GitHub** and **Work with me**.

![The About panel: the app icon, version 0.9.2 by @gfargo, what the app does, Sponsor on GitHub and Work with me, and an update check that says 0.9.2 is the latest version.](images/desktop-app-about.png)

The menu bar has:

| Menu | Items |
| --- | --- |
| File | Open a CSV…, Export My Keys…, Reveal All Unrevealed Keys… |
| Help | Humble Bundle Keys Help (this page), Report a Problem…, Open Log Folder, Sponsor on GitHub…, Work with Me…, About Humble Bundle Keys |
| Humble Bundle Keys (macOS) | Check for Updates… |

Edit and View keep their usual items, so copy and paste work in the table and the Activity panel. The menu items have no keyboard shortcuts: pywebview can't attach them.

## Logs

The **Activity** panel shows progress in plain words, and what to do when something fails. When an error has no plainer explanation, the message gives the path to the run log. Each session's full debug log is written to `~/.humble-bundle-keys/runs/run-<timestamp>.log`, alongside the CLI's logs; the newest 20 are kept. **Help → Open Log Folder** opens that folder. **Help → Report a Problem…** opens a new GitHub issue with the app version and your system filled in; it doesn't attach the log. The log lists your game titles and the Humble pages the app opened, so read it before you attach it.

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
| "Download a browser for the app?" | Neither Chrome nor Edge is installed. Accept the Chromium download, or install one of them. |
| The browser closed before you entered the 2FA code | Update to v0.8.2 or later ([#19](https://github.com/gfargo/humble-bundle-keys/pull/19)). |
| "The sign-in window was closed before you finished signing in." | The window was closed by hand. Click **Sign in** again and leave the window open until it closes by itself. |
| "Sign-in timed out." | The login took more than 5 minutes. Click **Sign in** and finish within 5 minutes, 2FA code included. |
| "Couldn't read your library. Humble's pages didn't look the way the app expects…" | Humble may have changed its site. Try again in a few minutes; if it keeps happening, update the app and [file an issue](https://github.com/gfargo/humble-bundle-keys/issues) with the run log. |
| Mac: the sign-in window takes seconds to react, or the export fails with "Couldn't read your library" | On an Apple silicon Mac you may have the Intel build. Check the chip in **About This Mac**, and install the `-macos-arm64.dmg` instead. Your sign-in and CSV files are kept. |
| "Couldn't check for updates. GitHub didn't answer." | The computer is offline, or GitHub is rate-limiting requests from your network. Try **Check now** later, or look at the [releases page](https://github.com/gfargo/humble-bundle-keys/releases). |
| Sign-in keeps asking again | Click **Sign out**, then **Sign in**. See [[Authentication]]. |
| Anything else | Check the run log above, then see [[Troubleshooting]]. |

## Building it yourself

```bash
pip install -e '.[app]'
pyinstaller packaging/humble-bundle-keys.spec --noconfirm
```

That builds the app for the system you're on. Packaging for each platform, the smoke tests and signing are covered in [packaging/README.md](https://github.com/gfargo/humble-bundle-keys/blob/main/packaging/README.md) and on [[Releasing]].
