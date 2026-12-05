# Changelog

All notable changes to **Material Icons** are documented in this file.

## [2.0.1] - 2026-12-05

### Changed
- Standardized plugin README and changelog documentation.
- Updated Biome configuration and code formatting.

## [2.0.0] - 2026-10-04

### Added

- Synced with `vscode-material-icon-theme` upstream: ~240 new icons (`copilot`, `cursor`, `biome`, `astro-config`, `nx`, `toml`, etc.) and 1,400+ new file/folder associations.
- Added generic `document` fallback icon for unmatched files.
- Added missing mappings for `js`, `ts`, `html`, `php`, and dotfiles (`.env`, `.npmrc`, etc.).

### Changed

- Migrated to the new `fileIcons` pack API (CodeMirror / Acode `1011+`) and removed legacy Ace CSS injection.
- Consolidated icons into a single data-URI stylesheet instead of ~800 individual SVG requests.
- Migrated build pipeline to Go (`npm run build` in ~3s).

### Fixed

- Fixed off-center and clipped artwork (`git`, `vue`, `hex`, `roblox`, `codeowners`, `adonis`, `moonscript`) and normalized SVG `viewBox` attributes.

## [1.2.4]

### Changed

- Legacy Ace-based icon injection (deprecated).
