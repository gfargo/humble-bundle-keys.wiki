# Output Format

## CSV structure

The tool writes `humble-bundle-keys.csv` (or the path specified by `--output`) with one row per key.

## Columns

| Column | Example | Description |
| --- | --- | --- |
| `game_title` | `Like a Dragon Gaiden: The Man Who Erased His Name` | The game's display name from Humble |
| `platform` | `steam` | Normalized platform identifier |
| `key` | `AAAAA-BBBBB-CCCCC` | The actual redemption key |
| `bundle_name` | `December 2025 Humble Choice` | Which bundle or subscription month this came from |
| `bundle_date` | `December 2025` | Human-readable date of the bundle |
| `redemption_deadline` | `Must be redeemed by January 6th, 2027.` or `2026-05-04T17:00:00.000Z` | Reveal deadline from Humble, if any. The old site gives text; the redesigned library gives an ISO timestamp. |
| `redeemed_on_humble` | `true` | Whether the key has been "revealed" on Humble's side |
| `os_support` | `Windows` | Supported operating systems |
| `humble_url` | `https://www.humblebundle.com/home/library/content/<id>` (redesigned site) or `https://www.humblebundle.com/downloads?key=…` (old site) | Direct link to this entry on Humble |
| `key_status` | `unrevealed` | `revealed`, `unrevealed`, `expired`, `unavailable` or `keyless`. See below. |

`key_status` is the last column, so tools that read columns by position keep working.

## `key_status`

| Value | Meaning |
| --- | --- |
| `revealed` | The `key` column holds the key. It stays `revealed` after the deadline passes, since you already have the key. |
| `unrevealed` | Not revealed yet, and either there's no deadline or it hasn't passed. You can still reveal it. |
| `expired` | Never revealed, and past Humble's reveal deadline. The key can no longer be revealed. |
| `keyless` | No key exists: Humble delivers the game straight to a linked store account ("Redeem on Epic Games"). Set by a reveal that found the Redeem button (v0.12.0+), and kept by later exports. It still has a redeem-by date, so the expiry warning keeps listing it; redeem it on humblebundle.com. |
| `unavailable` | Never revealed, and a reveal (v0.11.1+) found that Humble's page for it says "page not found": Humble has withdrawn it, though the library list may still show it. The next export re-reads Humble's list and clears it; a later reveal marks it again if it's still gone. |

It is recomputed every time the CSV is written, so a key whose deadline passed since the last run turns `expired`, and one revealed since turns `revealed`. An older CSV passed through `--merge` gains the column.

Deadlines are read in every format the scrapers produce: ISO timestamps from the redesigned library, "Must be redeemed by January 6th, 2027" from the old site, and "Expired" from the old API.

### Expiry warning

After each run the tool lists unrevealed keys whose deadline falls within the next 30 days, soonest first, and counts keys that already expired unrevealed. Change the window with `--expiring-within DAYS`; `--expiring-within 0` turns it off. To reveal the listed keys, run `--reveal-all`, or `--browser-claim --membership-only <month>` for one month.

## Platform values

The `platform` column is normalized to one of:

- `steam`
- `gog`
- `origin`
- `uplay`
- `epic`
- `battlenet`
- `rockstar`
- `xbox`
- `microsoft`
- `drmfree`
- *(empty)* — if the platform can't be determined

## Merge behavior

When using `--merge`, the tool loads the existing CSV and combines it with freshly extracted data:

- **Identity key**: `(humble_url, game_title, platform)`. This triple identifies a row.
- **New rows** are appended
- **Existing rows** are updated if the fresh data has more information (e.g., a key that was previously null is now revealed)
- **Rows only in the old CSV** are preserved (handles cases where a re-run misses something a previous run caught)

### Merging across Humble's redesign

Humble's November 2026 redesign changed every link: `/downloads?key=...` became `/home/library/content/<id>`. Matching on `humble_url` alone would list every key twice when you merge a new run into a CSV written before the redesign (1,943 rows instead of 1,231 on a real library). Since v0.7.0, when a new row's identity doesn't match, it's paired with an old row:

1. **By key**: an old row with the same key and the same title is the same entry.
2. **By name** (unrevealed keys, which have no key to compare): title + platform + bundle, but only when exactly one older row fits. If more than one fits (two copies of a game), they stay separate rows rather than being guessed at.

When a pair is found the new row's link wins, older details such as OS support are kept, and no key is lost.

### Why not `bundle_name`

The merge identity deliberately does **not** use `bundle_name` because earlier versions of the tool sometimes extracted it incorrectly, leaving it blank. Using `humble_url` (which carries the stable order gamekey) means old blank-bundle-name rows collapse cleanly with freshly-extracted populated-bundle-name rows.

## Tips for working with the CSV

### Sort by bundle to see what's in each purchase

Most spreadsheet apps can sort by `bundle_name` to group games by purchase.

### Filter for keys ready to use

Filter `key` is not empty to find keys ready to paste into Steam. Filter `key_status` = `unrevealed` for keys you still need to reveal on Humble.

### Bulk-paste into Steam

Steam's "Activate a Product" dialog accepts one key at a time, but you can use the CSV to work through them systematically. The tool deliberately does not automate Steam redemption — that's a separate trust boundary.

### Check deadlines

Filter `key_status` = `unrevealed` and sort by `redemption_deadline` to find keys that need revealing soon, or rely on the expiry warning printed after each run. Recent Humble Choice keys have deadlines roughly 6 to 12 months after the month; older keys have none.
