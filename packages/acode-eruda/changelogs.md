# Changelog

All notable changes to **Eruda Acode** are documented in this file.

## [1.0.9] - 2026-12-05

### Changed
- Standardized plugin README and changelog documentation.
- Updated Biome configuration and code formatting.

## [1.0.8]

### Changed

- Migrated build pipeline to Go (`npm run build` completes in seconds).

### Fixed

- Fixed settings listener removal so it unsubscribes the correct handler.
- Handled offline CDN load failures with a clear error instead of hanging.
- Prevented duplicate script tags when toggling rapidly.

## [1.0.7]

### Changed

- Migrated to CodeMirror (native Acode support).

### Fixed

- Resolved startup errors when the plugin is installed.

## [1.0.6]

### Added

- Added `changelogs.md` to track plugin updates.

### Changed

- Updated `readme.md` and `plugin.json` for clarity and accuracy.
