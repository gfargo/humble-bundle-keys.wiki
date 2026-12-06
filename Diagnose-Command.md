# Diagnose Command

The `diagnose` subcommand captures a sanitized debug bundle that's safe to attach to GitHub issues. It's the primary tool for reporting selector breakage or API changes.

## Usage

```bash
# Capture your library: the /home/keys table (old site) or /home/library (redesigned site)
humble-bundle-keys diagnose -v

# Redesigned site: also save one item's page, where the Reveal button is
humble-bundle-keys diagnose --library-item <content-id-or-link> -v

# Old site: also capture a specific membership page
humble-bundle-keys diagnose --membership-page march-2026 -v
```

Library capture and `--library-item` need **v0.7.2 or later** (`uv tool upgrade humble-bundle-keys` or `pip install -U humble-bundle-keys`). v0.7.0 and older load `/home/keys`, get redirected, and save a single snapshot. v0.7.1 captures the library, but a page's `api/*.json` list data can belong to the page before it.

## What it captures

The command opens a browser (headless unless `--membership-page` is given), loads `/home/keys`, and records:

- All XHR responses (API calls)
- Page HTML snapshots
- Screenshots
- Console logs
- Request method, headers, and body for each XHR

### Redesigned site (`/home/library`)

Since November 2026, `/home/keys` redirects to `/home/library`. `diagnose` notices the redirect and captures the library instead:

- It waits for the library's **Search by name** box before the first snapshot.
- `--pages N` (default 2) pages through the list with the library's **Next** link.
- The list's `filterUserLibrary` server-action calls are saved in `api/` with `library` in the file name.
- `manifest.json` says `"site": "library"` (redesigned) or `"site": "keys"` (old site).
- It never resets the library's saved **Sort & Filter** choices, so the capture shows the list as your account currently filters it.

With `--library-item ID` it also loads `/home/library/content/<ID>`, the page with the item's **Reveal** button, and saves it to `library-item/`. Pass the id or the full link (copy it from the item in your library). Nothing is clicked: revealing a key uses up its claim on Humble's side, so `diagnose` never does it.

## Output structure

```
humble-diagnose/diagnose-<timestamp>/
├── raw/                    ← Contains real keys. NEVER share this.
│   ├── api/
│   │   ├── 001-keys-order.json       (old site)
│   │   ├── 001-library-library.json  (redesigned site)
│   │   └── ...
│   ├── library-item/       (if --library-item was used)
│   │   ├── content.html
│   │   └── content.png
│   ├── membership/         (if --membership-page was used)
│   │   ├── 01-initial.html
│   │   └── 01-initial.png
│   ├── page-01.html
│   ├── page-01.png
│   ├── console.log
│   └── trace.zip
├── safe-to-share/          ← Sanitized. Safe to attach to issues.
│   ├── api/
│   │   └── ...
│   ├── library-item/       (HTML only)
│   │   └── content.html
│   ├── membership/         (HTML only)
│   │   └── ...
│   ├── page-01.html
│   ├── page-01.png
│   ├── console.log
│   └── manifest.json
└── safe-to-share.zip       ← Convenience zip of the safe folder
```

## Sanitization

The `safe-to-share/` copy has all sensitive data replaced:

| Data type | Replacement |
| --- | --- |
| Steam-shaped keys (`XXXXX-XXXXX-XXXXX`) | `REDACTED-KEY` |
| Email addresses | `REDACTED@example.com` |
| `?gamekey=` URL parameters | `REDACTED-GAMEKEY` |
| Key fields in JSON (`redeemed_key_val`, `key_val`, and the redesigned library's `keyFormatted`), whatever the key looks like | `REDACTED-KEY` |
| Email, user id and address fields in JSON (`customer_email`, `email`, `user_id`, `shipping_address`, …) and the library's `externalAccountName` | `REDACTED` |
| The same fields written as text, including the escaped JSON the redesigned library embeds in its HTML | `REDACTED-KEY` / `REDACTED` |
| Cookie header | Stripped entirely |
| Set-Cookie header | Stripped entirely |
| Authorization header | Stripped entirely |
| CSRF-Prevention-Token header | Stripped entirely |
| Screenshots of the library item and membership pages | Left out (they show the revealed key on screen) |
| X-CSRF-Token header | Stripped entirely |
| X-CSRFToken header | Stripped entirely |
| X-XSRF-Token header | Stripped entirely |

## Before sharing

Even though the sanitizer is thorough (unit tests cover every known category), it's good practice to spot-check:

1. Open a few of the JSON/HTML files in `safe-to-share/`
2. Search for `XXXXX-XXXXX-XXXXX`-shaped strings, and for a key you know is in your library (redesigned-site keys aren't always that shape)
3. Search for `@` characters (email addresses)
4. If you find anything the sanitizer missed, that's itself a bug worth filing

## When to use diagnose

- **Selector breakage**: The tool stops finding buttons, cards, or key fields after a Humble redesign
- **Reveal failures on the redesigned site**: `--browser-claim --membership-only <month>` can't find or click Reveal. Add `--library-item` with one of the affected items
- **API changes**: Responses have a different shape than expected
- **Claim failures**: A specific game consistently fails to claim
- **New key types**: You see `other: N` in the summary and want to help categorize it

## Attaching to issues

1. Run the diagnose command
2. Spot-check the sanitized output
3. Attach `safe-to-share.zip` to your [GitHub issue](https://github.com/gfargo/humble-bundle-keys/issues)
4. Include the tool version and a description of what broke
