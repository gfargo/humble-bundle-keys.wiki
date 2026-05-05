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
| `redemption_deadline` | `Must be redeemed by January 6th, 2027.` | Deadline text from Humble, if any |
| `redeemed_on_humble` | `true` | Whether the key has been "revealed" on Humble's side |
| `os_support` | `Windows` | Supported operating systems |
| `humble_url` | `https://www.humblebundle.com/downloads?key=…` | Direct link to this order on Humble |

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

- **Identity key**: `(humble_url, game_title, platform)` — this triple uniquely identifies a row
- **New rows** are appended
- **Existing rows** are updated if the fresh data has more information (e.g., a key that was previously null is now revealed)
- **Rows only in the old CSV** are preserved (handles cases where a re-run misses something a previous run caught)

The merge identity deliberately does **not** use `bundle_name` because earlier versions of the tool sometimes extracted it incorrectly, leaving it blank. Using `humble_url` (which carries the stable order gamekey) means old blank-bundle-name rows collapse cleanly with freshly-extracted populated-bundle-name rows.

## Tips for working with the CSV

### Sort by bundle to see what's in each purchase

Most spreadsheet apps can sort by `bundle_name` to group games by purchase.

### Filter for unredeemed keys

Filter `redeemed_on_humble` = `true` and `key` is not empty to find keys ready to paste into Steam.

### Bulk-paste into Steam

Steam's "Activate a Product" dialog accepts one key at a time, but you can use the CSV to work through them systematically. The tool deliberately does not automate Steam redemption — that's a separate trust boundary.

### Check deadlines

Sort by `redemption_deadline` to find keys that expire soon. Humble Choice keys typically have shorter deadlines (months) compared to regular bundle keys (years).
