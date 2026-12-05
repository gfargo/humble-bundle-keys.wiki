# Choice Claim Flow

This page documents how the tool claims and reveals Humble Choice keys. The two-step API contract below is the **old site's** "Get Game on Steam" flow, which `--claim-choice` and `--browser-claim` automate there. Since Humble's November 2026 redesign, Choice keys live in the Next.js library at `/home/library` and are revealed one month at a time; see [Choice months on the redesigned site](#choice-months-on-the-redesigned-site) below.

---

## Background

On the old site Humble had two distinct "claim a key" flows:

| Flow | Location | Endpoint | Tool support |
| --- | --- | --- | --- |
| **Standard Redeem** | `/home/keys` (old site) — green "Redeem" button | `POST /humbler/redeemkey` | ✅ Default mode (API path) |
| **Choice "Get Game on Steam"** | `/membership/<month-slug>` — card grid → modal → blue button | Two-step POST (below) | ✅ `--claim-choice` / `--browser-claim` |
| **Library "Reveal"** (redesigned site) | `/home/library/content/<id>` — **Reveal** button | Next.js page action | ✅ `--browser-claim --membership-only <month>` |

The key difference: Choice content requires a `choosecontent` POST *before* the `redeemkey` POST will work. Calling `redeemkey` directly on unclaimed Choice content silently no-ops.

---

## The two-step API contract

### Step 1 — Register the user's choice

```http
POST https://www.humblebundle.com/humbler/choosecontent
Content-Type: application/x-www-form-urlencoded; charset=UTF-8
X-Requested-With: XMLHttpRequest
Referer: https://www.humblebundle.com/membership/<month-slug>

gamekey=<order_gamekey>&parent_identifier=initial&chosen_identifiers[]=<short_id>
```

**Response** (200):

```json
{"force_refresh": true, "success": true}
```

**Notes**:
- Body is form-encoded with PHP/Rails-style array notation
- `chosen_identifiers[]=foo&chosen_identifiers[]=bar` claims multiple games in one POST
- `parent_identifier=initial` is what current monthly Choice uses
- `force_refresh: true` is advisory — Humble telling its frontend to re-pull data

### Step 2 — Reveal the key

```http
POST https://www.humblebundle.com/humbler/redeemkey
Content-Type: application/x-www-form-urlencoded; charset=UTF-8
X-Requested-With: XMLHttpRequest

keytype=<machine_name>&key=<order_gamekey>&keyindex=0
```

**Response** (200):

```json
{"key": "XXXXX-XXXXX-XXXXX", "success": true}
```

**Notes**:
- Same endpoint as the standard Redeem flow
- `keytype` is the tpk's `machine_name` (e.g. `zerohour_row_choice_steam`)
- `key` is the order gamekey (same as step 1)
- `keyindex` is typically `0` for the first/only key

---

## Required headers

Both calls need:
- Session cookie (`_simpleauth_sess`) — sent automatically by the browser
- `X-Requested-With: XMLHttpRequest` — acts as soft anti-CSRF (can't be set by cross-site form POST)
- `Referer` set to the membership page

No explicit CSRF token header was observed in captures, but the implementation sends one defensively if available.

---

## Deriving identifiers

The `short_id` for `choosecontent` is derived from the `machine_name`:

- `machine_name`: `zerohour_row_choice_steam`
- Strip the Choice suffix (`_row_choice_steam`, `_choice_steam`, `_naeu_choice_steam`, etc.)
- Result: `zerohour`

The tool's `short_id_for_keytype()` function handles this, including Humble's known typo (`_hoice_steam` missing the `c`).

---

## What happens on the UI side

When a user clicks "GET GAME ON STEAM" in the membership page modal:

1. The button triggers both POSTs back-to-back
2. A 3–10 second async delay occurs (backend allocating a key from Steam's pool)
3. The modal updates with a "CLAIMED" banner and shows the key
4. On the old site, the corresponding entry on `/home/keys` updates: the Choice bundle row gets an individual key row with `redeemed_key_val` populated

---

## Analytics calls (ignored)

Two telemetry POSTs fire alongside the real work:

- `POST /api/v1/analytics/content-choice/content-tile/click/<month_slug>/<short_id>`
- `POST /api/v1/analytics/content-choice/choice/choice/get-game/<month_slug>/<short_id>`

Empty bodies, empty responses. The tool doesn't call these — they're not required for the claim to succeed.

---

## Batched order endpoint (bonus discovery)

On the old site, the `/home/keys` SPA fetched order details via a batched endpoint:

```
GET /api/v1/orders?all_tpkds=true&gamekeys=<gk1>&gamekeys=<gk2>&...
```

Up to 40 gamekeys per request; the SPA fetched an entire library in ~5 calls regardless of size. The tool does one call per order. The redesigned site no longer uses this page, and its library scan reads everything in one request instead (see below).

---

## Choice months on the redesigned site

Since November 2026, `/home/keys` redirects to `/home/library` and `GET /api/v1/user/order` returns 404, so there's no order list to find months or gamekeys in. `--browser-claim --membership-only <month>` falls back to the Next.js library when the order list is unavailable. (Without `--membership-only`, `--browser-claim` still needs the old order list and prints an error.)

**Module**: `humble_bundle_keys/nextjs_choice.py`

### 1. Find the month's items

The slug (`may-2025`) becomes the subtitle Humble gives that month's items. Every era's naming is matched:

| Era | Subtitle |
| --- | --- |
| Humble Choice | `May 2025 Humble Choice` |
| Humble Monthly | `May 2019 Humble Monthly` |
| Early Monthly | `October 2017 Monthly` |

December 2019, the changeover month, has both Choice and Monthly items; both are matched.

The tool types the month into the library's **Search by name** box. The page sends a `filterUserLibrary` server action, which the tool captures and sends again with a page size large enough for the whole month. It does this because Humble's 5-per-page pagination isn't stable: an item can appear on two pages while another never appears.

If the repeated request fails, the tool pages through the results with the **Next** link instead. Before that it resets any saved **Sort & Filter** choices, which Humble stores on the account and which would otherwise hide items.

If the number of items found doesn't match Humble's total for the search, the run logs a warning naming the month. Download-only items (no key) are skipped.

### 2. Read revealed keys

Each `filterUserLibrary` result carries the key once it's revealed (`redemptionData.keyFormatted`), so revealed keys come straight from the search. They're returned as rows even though nothing was clicked.

### 3. Reveal the rest

For each item without a key:

- **Expired** (past its reveal deadline): logged and skipped. The key can't be revealed any more.
- **`--dry-run` or `--no-reveal`**: logged as unrevealed, nothing clicked.
- **Otherwise**: the tool opens `/home/library/content/<id>`, clicks the **Reveal** button (matched by label, not generated ids), and reads the key from the page's React Server Components payload (`redemptionData.keyFormatted`).

`--max-claims` caps Reveal clicks, not rows, so a month with many already-revealed keys doesn't use up the cap. `--claim-delay-s` sets the pause between reveals.

Before any click the tool warns that revealing uses up the key's claim on Humble's side, and asks you to type `yes` unless `-y` is given.

### Month slug validation

A `--membership-only` value that isn't `<month>-<year>` (e.g. `smarch-2025`, `may2025`) is rejected before the browser starts, with exit code 2.

---

## Edge cases and unknowns

- **"Pick N of M" vs "claim everything"**: Current months are "claim everything". Legacy months had a pick limit. The tool refuses to auto-claim from months where the ratio matters until confirmed safe.
- **Idempotency**: Calling `choosecontent` for an already-claimed game appears to be a no-op (`success: true`).
- **Rate limits**: Likely exist. The tool uses a polite 3s delay between claims (`--claim-delay-s`).
- **Redesigned site**: selectors and the server-action payload are matched by what they are (a tab named "Purchased", a button whose label mentions reveal), not by generated ids, but the new pages may still change. If a month reveal breaks, run `humble-bundle-keys diagnose --library-item <id> -v` on one of the affected items and attach `safe-to-share.zip` to an issue (see [[Diagnose Command]]).
