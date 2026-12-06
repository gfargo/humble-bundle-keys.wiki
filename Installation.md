# Installation

## Requirements

- **Python 3.10+** (tested on 3.10, 3.11, 3.12)
- **A Chromium browser**: your installed Google Chrome or Microsoft Edge is used first (v0.8.0+). With neither, run `playwright install chromium`.

> **Don't want Python?** Download the desktop app from the [latest release](https://github.com/gfargo/humble-bundle-keys/releases/latest) instead. See [[Desktop App]].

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

## Desktop app from PyPI

```bash
pip install 'humble-bundle-keys[gui]'
humble-bundle-keys gui
```

On Linux, also install a webview backend: `pip install 'pywebview[qt]'`. See [[Desktop App]].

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
