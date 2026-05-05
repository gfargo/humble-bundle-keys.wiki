# Extraction Modes

The tool has three distinct extraction modes that cover different parts of Humble's surface. They share authentication, share the CSV output, and can run in the same invocation.

## Mode 1: Default extract + reveal

**Command**: `humble-bundle-keys` (no special flags needed)

The basic flow. Hits Humble's private JSON API to list all your orders, pulls metadata for every game in your library, and POSTs to `/humbler/redeemkey` for any unrevealed-but-pre-allocated entry to unmask the key.

**Speed**: Fast — most of the work is GETs, ~1s per reveal POST.

**Catches**:
- Regular bundle keys
- Legacy Humble Monthly subscription games you'd previously selected but never clicked Redeem on
- Humble Choice keys that were already revealed

**Pre-skips**: Entries categorized as `softwarebundle`, `voucher`, `keyless`, or `freegame` are automatically skipped before attempting a reveal POST (they use different redemption flows and would return no key). This saves time on accounts with many non-Steam entries.

**When to use**: Always. This is the baseline that runs on every invocation.

---

## Mode 2: Choice claim via API (`--claim-choice`)

**Command**: `humble-bundle-keys --claim-choice`

For Humble Choice subscription months where the key hasn't been allocated yet on Humble's side. Drives the two-step `POST /humbler/choosecontent` then `POST /humbler/redeemkey` flow that the SPA uses behind "GET GAME ON STEAM".

**Speed**: Fast — 2 POSTs per game.

**Catches**: Current "claim everything" Humble Choice content where the games are listed in your order but `redeemed_key_val` is null.

**Off by default** because it mutates state — you'll get a confirmation prompt unless you pass `-y`.

**When to use**: When you have modern Choice months with unclaimed games visible in your order JSON.

---

## Mode 3: Browser-driven Choice claim (`--browser-claim`)

**Command**: `humble-bundle-keys --browser-claim`

The most thorough mode. Opens each `/membership/<month-slug>` page in a real Chromium window, finds unclaimed game cards, clicks each one, clicks "GET GAME ON STEAM" in the modal, waits for the key to materialize, extracts it.

**Speed**: Slow — 5–15 seconds per game (full DOM interaction + Humble's backend allocation latency).

**Catches**: Humble Choice subscription games not yet visible in any order, including legacy months with unused choice slots ("pick N of M" months where unselected games never appear in your order JSON until claimed).

**When to use**: When `--claim-choice` doesn't find everything, or for legacy Choice months.

---

## Comparison table

| Aspect | Default reveal | `--claim-choice` | `--browser-claim` |
| --- | --- | --- | --- |
| Speed | Fast (~1s/game) | Fast (2 POSTs/game) | Slow (5–15s/game) |
| Visibility | Background | Background | Visible browser window |
| Coverage | Most of a typical library | Modern Choice months | Everything API can't see |
| Failure mode | Silent no-key (categorized) | Server-side rejection | Modal/timing edge cases |
| Side effects | Reveals key on Humble | Same | Same + visible UI changes |

---

## Combined run (recommended for full coverage)

```bash
humble-bundle-keys --browser-claim --max-claims 200 --merge -v
```

This runs all three modes sequentially:
1. Default API reveal (always)
2. Choice claim via API (included with `--browser-claim`)
3. Browser-driven claim for anything the API missed

`--merge` preserves any keys from a previous CSV that this run might miss (useful if you already have a working CSV from a past run).

---

## Dry-run mode

All modes respect `--dry-run`:

```bash
# See what would happen without changing anything
humble-bundle-keys --browser-claim --dry-run -v
```

In dry-run mode, the tool walks everything and reports what it finds, but never clicks Redeem, never calls choosecontent, and never claims games. Use this first to understand what's in your library.
