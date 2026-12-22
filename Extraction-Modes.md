# Extraction Modes

The tool has several extraction modes that cover different parts of Humble's site. They share authentication, share the CSV output, and can run in the same invocation.

Which ones apply depends on which version of Humble's site you see. In November 2026 Humble moved the library to `/home/library` and turned off the JSON order API (`/api/v1/user/order` now returns 404). See [[Redesigned Site]] for the full story.

| Your account sees | Read the library | Reveal / claim keys |
| --- | --- | --- |
| **Redesigned site** (`/home/keys` redirects to `/home/library`) | `humble-bundle-keys` (library scan, read-only) | `--reveal-all` for everything, or `--browser-claim --membership-only <month>` for one month |
| **Old site** (`/home/keys` table) | `humble-bundle-keys` (API path, reveals as it goes) | `--claim-choice`, `--browser-claim` |

---

## Mode 1: Default extract

**Command**: `humble-bundle-keys` (no special flags needed)

`--scraper auto`, the default, tries each way of reading the library in turn:

1. **JSON API (old site).** Lists all your orders via `GET /api/v1/user/order`, pulls metadata for every game, and POSTs to `/humbler/redeemkey` for any unrevealed-but-pre-allocated entry to unmask the key.
2. **Library scan (redesigned site).** Used once the API answers 404. Reads every key in `/home/library` in one request (1,521 entries in about 10 seconds on a real account). **Read-only**: it never reveals anything, so unrevealed keys come out with an empty `key` and `key_status` = `unrevealed`.
If neither works, the run stops and suggests running `diagnose`. (A third fallback, a DOM scraper for the old `/home/keys` table, was removed in v0.10.6.)

Force one path with `--scraper api` or `--scraper library`.

**Speed**: Fast. The API path is mostly GETs plus ~1s per reveal POST. The library scan is a single request.

**Catches**:
- Regular bundle keys
- Legacy Humble Monthly subscription games you'd previously selected but never clicked Redeem on (old site; on the redesigned site they're listed, and revealing them takes Mode 3)
- Humble Choice keys that were already revealed

**Pre-skips** (API path): entries categorized as `softwarebundle`, `voucher`, `keyless`, or `freegame` are skipped before attempting a reveal POST. They use different redemption flows and would return no key.

**When to use**: Always. This is the baseline that runs on every invocation.

---

## Mode 2: Choice claim via API (`--claim-choice`, old site only)

**Command**: `humble-bundle-keys --claim-choice`

For Humble Choice subscription months where the key hasn't been allocated yet on Humble's side. Drives the two-step `POST /humbler/choosecontent` then `POST /humbler/redeemkey` flow that the old site used behind "GET GAME ON STEAM".

**Speed**: Fast, 2 POSTs per game.

**Catches**: Current "claim everything" Humble Choice content where the games are listed in your order but `redeemed_key_val` is null.

**Off by default** because it mutates state: you'll get a confirmation prompt unless you pass `-y`.

**Redesigned site**: needs the order JSON from the API, which no longer exists. The tool prints an error and claims nothing. Use Mode 3 with `--membership-only`.

---

## Mode 3: Browser-driven Choice claim (`--browser-claim`)

**Command**: `humble-bundle-keys --browser-claim` (old site) or `humble-bundle-keys --browser-claim --membership-only may-2025` (either site)

### Old site

Opens each `/membership/<month-slug>` page in a real Chromium window, finds unclaimed game cards, clicks each one, clicks "GET GAME ON STEAM" in the modal, waits for the key to appear, and extracts it.

**Catches**: Humble Choice subscription games not yet visible in any order, including legacy months with unused choice slots ("pick N of M" months where unselected games never appear in your order JSON until claimed).

### Redesigned site

There's no order list to find months in, so name the month with `--membership-only`. The tool searches `/home/library` for that month, reads keys that are already revealed, then for each unrevealed key that hasn't expired opens its page and clicks **Reveal**. Every era's naming is matched ("May 2025 Humble Choice", "May 2019 Humble Monthly", "October 2017 Monthly"). Details in [[Choice Claim Flow]].

- `--max-claims` caps Reveal clicks, not rows.
- `--no-reveal` and `--dry-run` list the month without clicking.
- A bad month slug (`smarch-2025`, `may2025`) fails before the browser opens, with exit code 2.

**Speed**: Slow, several seconds per key (full page interaction plus Humble's backend).

**When to use**: Old site: when `--claim-choice` doesn't find everything, or for legacy Choice months. Redesigned site: whenever you want a month's unrevealed keys revealed, especially ones close to their reveal deadline.

---

## Reveal everything (`--reveal-all`, redesigned site)

**Command**: `humble-bundle-keys --reveal-all` (v0.13.0+). The desktop app's **Reveal all** does the same.

Runs the library scan, then opens each unrevealed key's page in one visible browser window and clicks **Reveal**, soonest deadline first, about 15 seconds a key. Bundle, Monthly and Choice keys all work the same way.

- Asks before it starts, with the number of keys. `-y` skips the question.
- Merges each key into the CSV as soon as it's revealed.
- A withdrawn game is marked `unavailable`, and a game delivered to an Epic account is marked `keyless`. Later runs skip `keyless` ones.
- Stops if the window closes, Humble signs you out, or three errors happen in a row.

---

## Comparison table

| Aspect | Default (API, old site) | Default (library scan, new site) | `--claim-choice` (old site) | `--browser-claim` |
| --- | --- | --- | --- | --- |
| Speed | Fast (~1s/reveal) | One request for the whole library | Fast (2 POSTs/game) | Slow (seconds per key) |
| Visibility | Background | Background | Background | Visible browser window |
| Coverage | Most of a typical library | Whole library, revealed or not | Modern Choice months | Everything the API can't see (old site); one month (new site) |
| Reveals keys | Yes | No | Yes | Yes |
| Failure mode | Silent no-key (categorized) | Warning if counts don't add up | Server-side rejection | Modal/timing edge cases |

---

## Reveal deadlines

Humble gives recent Choice games a date by which the key must be revealed, roughly 6 to 12 months after the month. After it, the key is gone. Every mode fills in `redemption_deadline` (when Humble gives one) and the `key_status` column (`revealed`, `unrevealed`, `expired`). After each run the tool lists unrevealed keys whose deadline falls within 30 days, soonest first; change the window with `--expiring-within DAYS` (`0` turns it off). See [[Output Format]].

---

## Combined runs

**Redesigned site:**

```bash
# Every key in the library, merged into your existing CSV
humble-bundle-keys --merge

# Then reveal everything that's left
humble-bundle-keys --reveal-all

# Or only the months you care about
humble-bundle-keys --browser-claim --membership-only may-2025 --merge
```

**Old site:**

```bash
humble-bundle-keys --browser-claim --max-claims 200 --merge -v
```

This runs all three modes in order:
1. Default API reveal (always)
2. Choice claim via API (included with `--browser-claim`)
3. Browser-driven claim for anything the API missed

`--merge` keeps keys from a previous CSV that this run might miss. Rows from CSVs written before the redesign are matched to the new library's rows rather than duplicated.

---

## Dry-run mode

All modes respect `--dry-run`:

```bash
# See what would happen without changing anything
humble-bundle-keys --browser-claim --dry-run -v
```

In dry-run mode, the tool walks everything and reports what it finds, but never clicks Redeem or Reveal, never calls choosecontent, and never claims games. Use this first to understand what's in your library.
