# Contributing

Thanks for poking at this project! Issues and PRs are welcome.

## The fragile parts

The most fragile parts of `humble-bundle-keys` are:

1. **Page parsing and selectors** (`nextjs_choice.py`, `browser_choice.py`) — break when Humble redesigns
2. **Undocumented API shapes** (`api.py`, `choice.py`) — break when Humble changes their backend

Both will eventually break. The fastest path to a fix is a captured **diagnose bundle** (see [[Diagnose Command]]).

## Dev setup

```bash
git clone https://github.com/gfargo/humble-bundle-keys.git
cd humble-bundle-keys

# Using uv (recommended):
uv venv && source .venv/bin/activate
uv pip install -e ".[dev]"

# Or plain pip:
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"

# Browser engine:
playwright install chromium
```

## Running tests + lint

```bash
# Unit tests — should run in well under a second
pytest

# Lint
ruff check humble_bundle_keys tests

# Lint with autofix
ruff check --fix humble_bundle_keys tests
```

All tests in `tests/` run without a network or browser. Tests that need a real Humble account should be marked `@pytest.mark.live` and are excluded from the default `pytest` run.

## Test conventions

- Tests mirror source modules 1:1 (e.g. `test_api_parser.py` tests `api.py`)
- Fixtures are sanitized real-world captures in `tests/fixtures/`
- Pure parsing helpers should always have direct unit tests — they're the cheapest layer to test

## Adding tests when you change a selector

If you fix a selector and have access to a fresh diagnose bundle:

1. Drop the relevant `safe-to-share/membership/01-initial.html` into `tests/fixtures/<topic>/<name>.html`
2. Add a fixture-based test that loads the file and asserts the new selector matches
3. Prefer BeautifulSoup over Playwright for fixture tests (avoids browser dependency in CI)

## PR conventions

- Bump `version` in both `pyproject.toml` and `humble_bundle_keys/__init__.py` (release workflow checks they match)
- Add a `CHANGELOG.md` entry under a new version heading — explain the *user-visible* change, not the implementation
- Run `ruff check humble_bundle_keys tests` and `pytest` before pushing

## Filing bugs

### Selector broken

If the tool stops finding rows/cards/buttons after a Humble redesign:

```bash
humble-bundle-keys diagnose -v
# For membership page issues:
humble-bundle-keys diagnose --membership-page <slug> -v
```

Attach `safe-to-share.zip` to the issue. See [[Diagnose Command]] for details.

### Choice month has unclaimed games we can't see

Attach:
1. Output of `humble-bundle-keys --browser-claim --dry-run --membership-only <slug> -vv`
2. A `humble-bundle-keys diagnose --membership-page <slug>` bundle

### General bugs

Include:
- The error message or unexpected behavior
- Python version (`python --version`)
- Tool version (`humble-bundle-keys --version`)
- Console output with `-vv`
- The auto-generated log at `~/.humble-bundle-keys/runs/run-<timestamp>.log`

## Code style

- **Line length**: 100 characters
- **Target**: Python 3.10
- **Linter**: Ruff with rules E, F, W, I, B, UP
- **Internal modules**: Prefixed with underscore (`_browser_fetch.py`, `_orders_cache.py`)
- **Entry point**: `cli.py:main`, wired via `[project.scripts]` in pyproject.toml
