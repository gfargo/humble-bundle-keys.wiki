# Humble's Redesigned Site (November 2026)

In November 2026 Humble rebuilt its store as a Next.js app. Two things the tool relied on went away:

- `https://www.humblebundle.com/home/keys` now redirects to `/home/library`. The old keys table is gone.
- `GET /api/v1/user/order`, the order list the API scraper started from, now answers **404**.

Sign-in moved too: login now runs through Humble's Ory flow on `auth.humblebundle.com`.

Version **0.7.0** supports the new site. Versions up to 0.6.0 write 0 rows or time out at login on it, so upgrade first:

```bash
uv tool upgrade humble-bundle-keys
# or
pip install -U humble-bundle-keys
```

---

## What works on the new site

| Task | Command | Notes |
| --- | --- | --- |
| Export every key in the library | `humble-bundle-keys` | `--scraper auto` (the default) falls back to the library scan once the order API returns 404. Read-only: nothing is revealed. |
| Same, forcing the library scan | `humble-bundle-keys --scraper library` | Skips the API attempt. |
| Reveal every unrevealed key | `humble-bundle-keys --reveal-all` | v0.13.0+. Asks first, then opens a browser window. Saves each key as it goes, soonest deadline first. |
| Reveal one Choice month | `humble-bundle-keys --browser-claim --membership-only may-2025` | Opens a browser window and clicks **Reveal** on each unrevealed, unexpired key of that month. |
| Keep an older CSV's rows | add `--merge` | Rows written before the redesign are matched to the new library's rows. See [[Output Format]]. |
| Warn about keys about to expire | on by default | `--expiring-within DAYS` sets the window (default 30, `0` turns it off). |

## What no longer works

- **`--claim-choice`** needs the old order JSON. With no API it prints an error and claims nothing.
- **`--browser-claim` without `--membership-only`** used the order list to find months. On the new site, name the month, or use `--reveal-all` for everything.
- **`--scraper api`** fails, because the order API is gone.
- **`--scraper dom`** read the old keys table. It was removed in v0.10.6 and now stops with a pointer to `--scraper library`. `--expand-bundles`, `--max-pages` and `--debug-dir`, which only drove that page, do nothing.
- The old per-key reveal (`POST /humbler/redeemkey` for each entry in the order list) has nothing to start from. Use `--reveal-all`, or `--browser-claim --membership-only` for one month.

---

## Whole-library scan (`--scraper library`)

The library page lists items through a Next.js server action (`filterUserLibrary`), five per page. The tool types a query into the library's **Search by name** box so the page sends that request, then sends the same request again with an empty query and a page size large enough for the whole library. On a real account that is 1,521 entries in about 10 seconds.

- Each result already carries its key when the key has been revealed (`redemptionData.keyFormatted`), so no per-item page loads are needed.
- Download-only items, which have no key, are left out.
- If the number of results read doesn't match Humble's total, the run logs a warning.
- The scan **never reveals** anything. Unrevealed keys appear in the CSV with an empty `key` and `key_status` = `unrevealed`.

## Choice month reveals (`--browser-claim --membership-only <month>`)

With no order list to work from, `--browser-claim --membership-only <month>` drives `/home/library` directly:

1. The month slug (`may-2025`) becomes the subtitle Humble uses. Every era's naming is matched: "May 2025 Humble Choice", "May 2019 Humble Monthly", "October 2017 Monthly".
2. The tool types the month into **Search by name** and repeats that search with a page size big enough for the whole month. Humble's 5-per-page pagination isn't stable (an item can show up on two pages while another never shows up), so the tool avoids paging when it can.
3. Revealed keys are read straight from the search results.
4. For each unrevealed key that hasn't expired, the tool opens the item's page (`/home/library/content/<id>`), clicks **Reveal**, and reads the key from the page's React payload.

Details:

- If repeating the search fails, the tool pages through the results instead. It first resets any saved **Sort & Filter** choices, which Humble stores on the account.
- `--max-claims` caps **Reveal clicks**, not rows. Keys already revealed don't count.
- `--no-reveal` and `--dry-run` list the month without clicking anything.
- A slug that isn't `<month>-<year>` (`smarch-2025`, `may2025`) is rejected before the browser starts, with exit code 2.
- Revealing a key uses up its claim on Humble's side, so the tool asks you to type `yes` first unless you pass `-y`.

## Reveal deadlines

Humble gives recent Choice games a date by which the key must be revealed, roughly 6 to 12 months after the month. After it the library shows "Key expired" and the key can't be revealed any more. Older keys have no deadline.

- The CSV's `key_status` column is `revealed`, `unrevealed` or `expired`. See [[Output Format]].
- After every run the tool lists unrevealed keys whose deadline falls within the next 30 days, soonest first, and counts keys that already expired unrevealed. Change the window with `--expiring-within DAYS`; `0` turns it off.

## Login

See [[Authentication]]. In short: the login window now waits for the session cookie (`ory_session_*` or `_simpleauth_sess`) instead of a `/home/` URL, and confirms the session in a second tab before closing.
