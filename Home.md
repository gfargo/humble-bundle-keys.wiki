# humble-bundle-keys

> Pull every Steam key out of your Humble Bundle account into a single CSV.

[![PyPI version](https://img.shields.io/pypi/v/humble-bundle-keys.svg)](https://pypi.org/project/humble-bundle-keys/)
[![Python versions](https://img.shields.io/pypi/pyversions/humble-bundle-keys.svg)](https://pypi.org/project/humble-bundle-keys/)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/gfargo/humble-bundle-keys/blob/main/LICENSE)
[![CI](https://github.com/gfargo/humble-bundle-keys/actions/workflows/ci.yml/badge.svg)](https://github.com/gfargo/humble-bundle-keys/actions/workflows/ci.yml)

`humble-bundle-keys` walks every page of your [Humble Bundle](https://www.humblebundle.com) Keys & Entitlements list, drives the Humble Choice membership pages on your behalf, captures every revealed key it finds, and writes them all into a single CSV you can sort, search, and bulk-paste into Steam.

It does **not** log into Steam. It stays inside humblebundle.com so the security model is simple.

> **Not affiliated with or endorsed by Humble Bundle.** Humble Bundle and the Humble logo are trademarks of [Tinybuild](https://www.humblebundle.com). This is an independent open-source tool that automates browser actions you could perform yourself.

---

## Wiki Contents

### Getting Started

- [[Installation]] — Install the tool and its dependencies
- [[Quick Start]] — Your first run, from login to CSV
- [[Desktop App]] — The window app (preview): standalone downloads, sign in, export, expiring keys, reveal one key, a Choice month, or every unrevealed key
- [[Authentication]] — How sessions work, CI usage, troubleshooting login
- [[Redesigned Site]] — What changed when Humble moved to `/home/library` (November 2026) and how v0.7.0 handles it

### Usage

- [[Extraction Modes]] — The extraction modes, on the old and redesigned site, and when to use each
- [[CLI Reference]] — All flags, subcommands, and options
- [[Output Format]] — CSV columns and what they mean

### Understanding Your Results

- [[What's Claimable]] — Key categories and what's auto-recoverable vs manual
- [[Troubleshooting]] — Common errors and how to fix them

### Architecture & Internals

- [[Architecture]] — How the extraction paths fit together
- [[Choice Claim Flow]] — The reverse-engineered API contract for Humble Choice
- [[Cloudflare Bypass]] — Why headed mode is required for POSTs

### Contributing

- [[Contributing]] — Dev setup, running tests, filing bugs
- [[Diagnose Command]] — How to capture debug bundles for selector bugs
- [[Releasing]] — Tag-driven release workflow

---

## Quick Links

- [PyPI Package](https://pypi.org/project/humble-bundle-keys/)
- [GitHub Repository](https://github.com/gfargo/humble-bundle-keys)
- [Issue Tracker](https://github.com/gfargo/humble-bundle-keys/issues)
- [Changelog](https://github.com/gfargo/humble-bundle-keys/blob/main/CHANGELOG.md)
