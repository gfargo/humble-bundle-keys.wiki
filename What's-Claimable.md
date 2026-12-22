# What's Claimable

After a complete run, the summary may show a "Reveals that returned no key" line with a category breakdown. This page explains what each category means and which are recoverable.

The tool categorizes each unrevealed entry by inspecting its `tpk.machine_name` (the internal identifier Humble uses for each key type).

---

## ✅ Recoverable categories

### `choice` — Modern Humble Choice content

**Pattern**: `*_choice_steam`, `*_row_choice_steam`, `*_naeu_choice_steam`, `*_choice_epic_keyless`, and the typo'd `*_hoice_steam`.

These are subscription games where the key hasn't been allocated yet on Humble's side. On the redesigned site, `--reveal-all` (v0.13.0+) reveals them along with everything else. On the old site, the tool claims them via either:

- `--claim-choice` — fast, API-only, two-step POST flow
- `--browser-claim` — slower, drives the membership page UI, catches cases the API path can't

**If you see `choice: N` in the summary** (old site only), the tool now prints a copy-pasteable re-run command:

```bash
# The summary will suggest something like:
humble-bundle-keys --claim-choice --membership-only august-2023

# Or for multiple months:
humble-bundle-keys --browser-claim --max-claims 200 -v
```

### `monthly` — Legacy Humble Monthly

**Pattern**: `*_monthly_steam`.

Pre-Choice subscription games. Most are pre-allocated and handled by the default reveal flow without any extra flag.

A small number get stuck in a "Humble says I claimed this but no key materializes" state. Causes:

- The key was gifted to a friend and Humble's bookkeeping wasn't updated
- The game was refunded/removed but the row still exists
- The key expired upstream and Humble hasn't cleaned the entry

**These need a Humble support ticket** — the tool can't fix them.

---

## ❌ Structurally unrecoverable categories

> **Note**: These categories are now **pre-skipped** before attempting a reveal POST. They won't appear as errors or silent-no-key entries — instead they show up in a separate "Pre-skipped (vendor/keyless)" line in the summary. This saves ~1s per entry that would otherwise be a wasted round-trip.

### `keyless` — Epic Games "keyless" delivery

**Pattern**: `*_epic_keyless`.

Some games are delivered to your Epic Games library directly — no key exists. Humble's UI shows a "Get on Epic" button that links your accounts. There is nothing to extract into a CSV.

**On the redesigned library (v0.12.0+).** The entry's page shows **Redeem on Epic Games** instead of Reveal. The library export can't tell these apart from keys yet, so they first appear as `unrevealed`. The first reveal that opens one marks it `key_status=keyless` and stops there, without clicking anything. From then on it's never offered for Reveal or counted in Reveal all, and the mark survives later exports. The desktop app shows it as **On Epic**, with a **No key** chip. It stays in Expiring soon with **Redeem on Humble ↗**, because it can still pass its redeem-by date. The tool never redeems these itself: that would mean signing in to Epic. Not every Epic game is keyless: some, like Fort Solis (January 2025 Humble Choice), come with an Epic key and reveal normally.

### `freegame` — Free-game promos

**Pattern**: `*_freegame_steam`.

Promotional free-game claims (e.g. "DESYNC", "Kingdom: Classic" giveaways). These use a different redemption endpoint. Rare enough that support hasn't been needed yet.

**If you care about these**, the summary now lists each freegame entry with its `machine_name` — include that in a feature request.

### `softwarebundle` — Audio/software vendor bundles

**Pattern**: `*_softwarebundle`.

Audio software bundles (Mixcraft, Voltage Modular, etc.) use vendor-specific redemption flows that vary per publisher. Each vendor has its own activation page, account creation requirements, and license delivery.

**Must be claimed manually** on the vendor's site.

### `voucher` — Store-credit vouchers

**Pattern**: `*_voucher`, `*_giftcard`.

Store-credit vouchers (e.g. "Synty Store $10 USD Voucher") are URLs/codes for the vendor's storefront, not Steam-shaped keys.

### `bundle` — Plain bundle key (should already work)

**Pattern**: `*_bundle_steam`, `*_bundle_<other>`.

Regular Humble Bundle game keys. These *should* work via the default reveal flow. If `bundle: N` shows up in the summary, that's unexpected — open an issue with the affected `tpk.machine_name`.

### `other` — Unrecognized

Anything that doesn't match a known pattern. Paste the line into a GitHub issue and we'll add it to the categorizer.

---

## The bigger picture

| Category | Auto-claimable? | Action needed |
| --- | --- | --- |
| `choice` | ✅ | `--reveal-all` (old site: `--browser-claim`) |
| `monthly` | ⚠️ Most work | Stuck ones need Humble support |
| `bundle` | ✅ Should work | File an issue if it doesn't |
| `freegame` | ❌ Not yet | Feature request |
| `keyless` | ❌ No key exists | Redeem it on humblebundle.com |
| `softwarebundle` | ❌ Vendor-specific | Claim manually |
| `voucher` | ❌ Not a game key | Claim manually |
| `other` | ❓ Unknown | File an issue |

After a complete `humble-bundle-keys --reveal-all` run, you'll see most of your library in the CSV. The holdouts in the summary are categorized so you know which need follow-up vs. which are inherent to how Humble distributes that specific item.
