# Installation

## Requirements

- **Python 3.10+** (tested on 3.10, 3.11, 3.12)
- **Chromium** (auto-installed via Playwright)

## Install with uv (recommended)

[uv](https://docs.astral.sh/uv/) is the fastest way to install Python CLI tools:

```bash
uv tool install humble-bundle-keys
playwright install chromium
```

## Install with pip

```bash
pip install humble-bundle-keys
playwright install chromium
```

## Install from source (development)

```bash
git clone https://github.com/gfargo/humble-bundle-keys.git
cd humble-bundle-keys

# Using uv:
uv venv && source .venv/bin/activate
uv pip install -e ".[dev]"

# Or plain pip:
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"

# Install the browser engine:
playwright install chromium
```

## Verify installation

```bash
humble-bundle-keys --help
```

You should see the full help output with all available flags and subcommands.

## Upgrading

```bash
# With uv:
uv tool upgrade humble-bundle-keys

# With pip:
pip install --upgrade humble-bundle-keys

# After upgrading, ensure Chromium is still current:
playwright install chromium
```

## Platform notes

- **macOS**: Works out of the box. Playwright handles Chromium installation.
- **Linux**: You may need system dependencies for Chromium. Run `playwright install-deps chromium` if you get missing-library errors.
- **Windows**: Supported via WSL or native Python. Playwright handles Chromium.
- **Docker/CI**: See [[Authentication]] for headless/session-cookie usage patterns.
