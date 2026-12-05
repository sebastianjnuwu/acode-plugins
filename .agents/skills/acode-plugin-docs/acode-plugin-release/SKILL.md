---
name: acode-plugin-release
description: Release and publish an Acode plugin in this monorepo (version bump, changelog update, README badge sync, Go build verification, and automated publishing via GitHub Actions).
---

# Acode Plugin Release Workflow

Use this skill whenever preparing a new release for any plugin under `packages/<plugin>`.

## Prerequisites

- Default branch is `acode`.
- Each package builds with Go `1.23+` (`packages/<plugin>/.acode/gobuild`) and outputs `packages/<plugin>/.acode/plugin.zip`.
- Automated publishing is handled by `.github/workflows/publish-plugins.yml` using `Acode-Foundation/publish-plugin@v1` and the `ACODE_API_KEY` repository secret.

## Release Checklist

1. **Bump version** (must be strictly greater than the live version on `acode.app`):
   - Update `"version"` in `packages/<plugin>/plugin.json`.
   - Update `"version"` in `packages/<plugin>/package.json` to match.
2. **Update documentation**:
   - Add a new `## [x.y.z] - YYYY-MM-DD` entry at the top of `packages/<plugin>/changelogs.md` using `### Added`, `### Changed`, `### Fixed`.
   - Update the version badge in `packages/<plugin>/readme.md`.
   - Update the version column in the root `readme.md` table.
3. **Verify build & code quality**:
   ```bash
   cd packages/<plugin>
   npm run lint
   npm run format
   npm run build
   ```
   Confirm `packages/<plugin>/.acode/plugin.zip` is generated without errors.
4. **Commit and push to `acode`**:
   - Pushing a change to `packages/<plugin>/plugin.json` automatically triggers `.github/workflows/publish-plugins.yml` for **only** the modified plugin(s).
5. **Post-publish security scan**:
   - `acode.app` automatically runs `plugin_scanner` on every uploaded `.zip`.
   - If clean, the update goes live immediately; if flagged, check the **Security** tab on `acode.app`.
