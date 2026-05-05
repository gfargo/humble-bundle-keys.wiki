# Choice Claim Flow

This page documents the reverse-engineered API contract for Humble Choice's "Get Game on Steam" flow. This is what the `--claim-choice` and `--browser-claim` modes automate.

---

## Background

Humble has two distinct "claim a key" flows:

| Flow | Location | Endpoint | Tool support |
| --- | --- | --- | --- |
| **Standard Redeem** | `/home/keys` — green "Redeem" button | `POST /humbler/redeemkey` | ✅ Default mode |
| **Choice "Get Game on Steam"** | `/membership/<month-slug>` — card grid → modal → blue button | Two-step POST (below) | ✅ `--claim-choice` / `--browser-claim` |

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
4. The corresponding entry on `/home/keys` updates — the Choice bundle row gets an individual key row with `redeemed_key_val` populated

---

## Analytics calls (ignored)

Two telemetry POSTs fire alongside the real work:

- `POST /api/v1/analytics/content-choice/content-tile/click/<month_slug>/<short_id>`
- `POST /api/v1/analytics/content-choice/choice/choice/get-game/<month_slug>/<short_id>`

Empty bodies, empty responses. The tool doesn't call these — they're not required for the claim to succeed.

---

## Batched order endpoint (bonus discovery)

The `/home/keys` SPA fetches order details via a batched endpoint:

```
GET /api/v1/orders?all_tpkds=true&gamekeys=<gk1>&gamekeys=<gk2>&...
```

Up to 40 gamekeys per request. The SPA fetches an entire library in ~5 calls regardless of size. The tool currently does one call per order — this is a tracked future optimization.

---

## Edge cases and unknowns

- **"Pick N of M" vs "claim everything"**: Current months are "claim everything". Legacy months had a pick limit. The tool refuses to auto-claim from months where the ratio matters until confirmed safe.
- **Idempotency**: Calling `choosecontent` for an already-claimed game appears to be a no-op (`success: true`).
- **Rate limits**: Likely exist. The tool uses a polite 3s delay between claims.
