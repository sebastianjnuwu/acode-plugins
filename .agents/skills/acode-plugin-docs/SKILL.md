---
name: acode-plugin-docs
description: Standardize and maintain READMEs and changelogs across the acode-plugins monorepo.
---

# Acode Plugin Documentation Standard

Use this skill when creating a new plugin or updating documentation in `acode-plugins`.

## Package `readme.md` Template

Every package under `packages/<plugin>/readme.md` must follow this structure:

1. **Centered header (`<div align="center">`)**:
   - Clickable `128px` icon linking to `https://acode.app/plugin/<plugin-id>`
   - `<h1>Plugin Name</h1>`
   - Short bold tagline
   - `flat-square` badges: License (`Apache 2.0`), Version (`vX.Y.Z`), Min Acode (`vNNN+`), Store (`acode.app`)
2. **`## Features`**: Concise bullet list with bold lead-ins.
3. **`## Preview` or `## Icon Previews`** *(optional)*: Screenshots or collapsible `<details>` icon tables.
4. **`## Installation & Usage`**: Numbered activation steps matching `minVersionCode` in `plugin.json`.
5. **`## Credits`** *(when using third-party assets)*.
6. **`## Resources`**: Links to Plugin Store, `./changelogs.md`, Source Code, GitHub Sponsors, and `./LICENSE`.

## Package `changelogs.md` Template

Follow **Keep a Changelog** in descending version order:

```markdown
# Changelog

All notable changes to **<Plugin Name>** are documented in this file.

## [x.y.z] - YYYY-MM-DD

### Added
- ...

### Changed
- ...

### Fixed
- ...
```

## Root `readme.md` Sync

Whenever a plugin is added, renamed, or bumped, keep the **Plugins** table in the root `readme.md` synchronized (`Icon`, `Plugin`, `Version`, `Min Acode`, `Description`, `Links`).
