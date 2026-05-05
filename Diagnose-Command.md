# Diagnose Command

The `diagnose` subcommand captures a sanitized debug bundle that's safe to attach to GitHub issues. It's the primary tool for reporting selector breakage or API changes.

## Usage

```bash
# Capture the /home/keys page
humble-bundle-keys diagnose -v

# Also capture a specific membership page
humble-bundle-keys diagnose --membership-page march-2026 -v
```

## What it captures

The command opens a headed browser, navigates to the relevant pages, and records:

- All XHR responses (API calls)
- Page HTML snapshots
- Screenshots
- Console logs
- Request method, headers, and body for each XHR

## Output structure

```
humble-diagnose/diagnose-<timestamp>/
├── raw/                    ← Contains real keys. NEVER share this.
│   ├── api/
│   │   ├── 001-orders.json
│   │   └── ...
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
│   ├── membership/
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
| Cookie header | Stripped entirely |
| Set-Cookie header | Stripped entirely |
| Authorization header | Stripped entirely |
| CSRF-Prevention-Token header | Stripped entirely |
| X-CSRF-Token header | Stripped entirely |
| X-CSRFToken header | Stripped entirely |
| X-XSRF-Token header | Stripped entirely |

## Before sharing

Even though the sanitizer is thorough (14 unit tests covering every known category), it's good practice to spot-check:

1. Open a few of the JSON/HTML files in `safe-to-share/`
2. Search for `XXXXX-XXXXX-XXXXX`-shaped strings
3. Search for `@` characters (email addresses)
4. If you find anything the sanitizer missed, that's itself a bug worth filing

## When to use diagnose

- **Selector breakage**: The tool stops finding buttons, cards, or key fields after a Humble redesign
- **API changes**: Responses have a different shape than expected
- **Claim failures**: A specific game consistently fails to claim
- **New key types**: You see `other: N` in the summary and want to help categorize it

## Attaching to issues

1. Run the diagnose command
2. Spot-check the sanitized output
3. Attach `safe-to-share.zip` to your [GitHub issue](https://github.com/gfargo/humble-bundle-keys/issues)
4. Include the tool version and a description of what broke
