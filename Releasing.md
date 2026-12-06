# Releasing

Releases are tag-driven via GitHub Actions.

## Release workflow

```bash
# After merging the version bump PR:
git tag v0.4.0
git push origin v0.4.0
```

This triggers the `.github/workflows/release.yml` pipeline:

1. Build sdist + wheel
2. Smoke-test the wheel (install and run `--help`)
3. Publish to PyPI via trusted publishing
4. Create a GitHub Release with the wheel attached
5. Release notes pulled from `CHANGELOG.md`

The same tag also triggers `.github/workflows/desktop.yml` (v0.8.0+). It builds the [[Desktop App]] with PyInstaller on macOS (arm64, x64), Windows (x64) and Linux (x64, arm64), installs or runs each package and smoke-tests it, and then attaches every package plus `humble-bundle-keys-<version>-desktop-SHA256SUMS.txt` to the release. Its `release` job waits up to 30 minutes for `release.yml` to create the release, and uploads with `--clobber`, so re-running the job replaces the files. Details: [packaging/README.md](https://github.com/gfargo/humble-bundle-keys/blob/main/packaging/README.md).

## Version bumping

Version must be updated in two places (the release workflow checks they match):

1. `pyproject.toml` — `[project] version = "X.Y.Z"`
2. `humble_bundle_keys/__init__.py` — `__version__ = "X.Y.Z"`

## PyPI trusted publishing

Publishing uses [PyPI trusted publishing](https://docs.pypi.org/trusted-publishers/) — no API tokens stored as GitHub secrets. The `pypi` environment in the workflow corresponds to the `pypi.org/p/humble-bundle-keys` project's trusted-publishing configuration.

## Pre-release checklist

1. All tests pass: `pytest`
2. Lint clean: `ruff check humble_bundle_keys tests`
3. Version bumped in both files
4. `CHANGELOG.md` updated with user-visible changes
5. PR merged to `main`
6. Tag pushed
7. After the tag: the **Desktop app** workflow attached all 14 packages and the SHA256SUMS file to the release

## Versioning

This project follows [Semantic Versioning](https://semver.org/):

- **Patch** (0.4.1): Bug fixes, selector updates, no new features
- **Minor** (0.5.0): New features, new flags, new extraction capabilities
- **Major** (1.0.0): Breaking changes to CLI interface or CSV format

## CI pipeline

GitHub Actions runs on every push/PR to `main`:

- Matrix: Python 3.10, 3.11, 3.12
- Steps: lint → test → build sdist+wheel → sanity-check install
- Tests do NOT require Playwright browsers (all unit/parser tests)
