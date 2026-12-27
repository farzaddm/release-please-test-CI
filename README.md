# Release-Please-Test-CI

A test repository for automating versioning, changelog generation, and GitHub releases using [Release Please](https://github.com/googleapis/release-please) and GitHub Actions.

## How It Works

Every push to `main` triggers the [`release-please.yml`](.github/workflows/release-please.yml) workflow, which runs `googleapis/release-please-action@v4`:

1. Release Please inspects commit messages on `main` using [Conventional Commits](https://www.conventionalcommits.org/).
2. It opens or updates a **Release PR** that bumps the version in [`.release-please-manifest.json`](.release-please-manifest.json) and updates [`CHANGELOG.md`](CHANGELOG.md).
3. When the Release PR is merged, Release Please automatically creates a Git tag and publishes a GitHub Release.

## Commit Message Convention

| Prefix | Release Bump | Example |
| --- | --- | --- |
| `fix:` | Patch (`0.x.y` → `0.x.y+1`) | `fix(notes): add missing period` |
| `feat:` | Minor (`0.x.y` → `0.x+1.0`) | `feat(notes): add a new line` |
| `feat!:` or `BREAKING CHANGE:` | Minor while `< 1.0.0` (`bump-minor-pre-major: true`), otherwise Major | `feat!: change release format` |
| `chore:`, `docs:`, `refactor:`, `test:` | No release | `docs: update README` |

## Configuration

| File | Purpose |
| --- | --- |
| [`.github/workflows/release-please.yml`](.github/workflows/release-please.yml) | Runs Release Please on every push to `main`. |
| [`release-please-config.json`](release-please-config.json) | Uses `release-type: "simple"`, writes to `CHANGELOG.md`, enables `bump-minor-pre-major`, and disables component names in tags. |
| [`.release-please-manifest.json`](.release-please-manifest.json) | Tracks the current released version (`0.3.0`). |
| [`CHANGELOG.md`](CHANGELOG.md) | Auto-generated changelog maintained by Release Please. |

> **Note:** `notes.md` and `temp.md` are sandbox files used to trigger test commits and releases.

## Workflow Permissions

The GitHub Actions workflow requires these permissions on `GITHUB_TOKEN`:

- `contents: write` — to update files and create release tags
- `pull-requests: write` — to open and update Release PRs
- `issues: write` — to manage release labels/comments
