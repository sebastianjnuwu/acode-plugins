<div align="center">
  <img alt="Acode Logo" src="https://raw.githubusercontent.com/Acode-Foundation/Acode/main/res/logo_1.png" width="38%" />
  <h1>Acode Plugins</h1>
  <p><strong>Open-source plugins, icon packs, and themes for Acode Editor.</strong></p>
  <p>
    <a href="https://github.com/sebastianjnuwu/acode-plugins/blob/acode/LICENSE">
      <img alt="License" src="https://img.shields.io/badge/License-Apache%202.0-2563EB?style=flat-square&logo=apache" />
    </a>
    <a href="https://docs.acode.app">
      <img alt="Acode Docs" src="https://img.shields.io/badge/Docs-docs.acode.app-0F172A?style=flat-square&logo=readthedocs&logoColor=white" />
    </a>
    <a href="https://play.google.com/store/apps/details?id=com.foxdebug.acodefree">
      <img alt="Google Play" src="https://img.shields.io/badge/Acode-Google%20Play-16A34A?style=flat-square&logo=googleplay&logoColor=white" />
    </a>
    <a href="https://github.com/sponsors/sebastianjnuwu">
      <img alt="Sponsor" src="https://img.shields.io/badge/Sponsor-sebastianjnuwu-DB2777?style=flat-square&logo=githubsponsors&logoColor=white" />
    </a>
  </p>
</div>

---

## Plugins

| Icon | Plugin | Version | Min Acode | Description | Links |
| :---: | :--- | :---: | :---: | :--- | :--- |
| <img src="./packages/acode-eruda/icon.png" width="32" alt="Eruda" /> | **Eruda** | `1.0.8` | `260+` | Mobile developer console to inspect DOM, network requests, and console logs. | [Source](./packages/acode-eruda) · [Store](https://acode.app/plugin/sebastianjnuwu.acode.eruda) |
| <img src="./packages/material-icons/icon.png" width="32" alt="Material Icons" /> | **Material Icons** | `2.0.0` | `1011+` | Minimalist Material icon pack for files and folders in Acode. | [Source](./packages/material-icons) · [Store](https://acode.app/plugin/sebastianjnuwu.material.icons) |
| <img src="./packages/symbols-icons/icon.png" width="32" alt="Symbols Icons" /> | **Symbols Icons** | `2.0.0` | `1011+` | Clean Symbols icon pack for files and folders in Acode. | [Source](./packages/symbols-icons) · [Store](https://acode.app/plugin/sebastianjnuwu.symbols.icons) |
| <img src="./packages/theme-purple/icon.png" width="32" alt="Acode Purple" /> | **Acode Purple (theme)** | `1.1.8` | `280+` | Custom dark purple theme crafted for comfortable coding sessions. | [Source](./packages/theme-purple) · [Store](https://acode.app/plugin/sebastianjnuwu.theme.vscode) |

---

## Development

Each plugin lives in `packages/<plugin>` and is built with Go (`1.23+`) via its local `.acode/gobuild` tool:

```bash
cd packages/<plugin>
npm run build   # Generates .acode/plugin.zip
npm run lint    # Lints code with Biome
npm run format  # Formats code with Biome
```

---

## Automated Publishing

This repository uses [`.github/workflows/publish-plugins.yml`](./.github/workflows/publish-plugins.yml) with the official [`Acode-Foundation/publish-plugin@v1`](https://docs.acode.app) action to build and publish plugins directly to [acode.app](https://acode.app).

1. Generate an API key in [acode.app](https://acode.app) (**Account → API keys**) with the **Publish updates** (`plugin:publish`) scope.
2. Add it as a repository secret named `ACODE_API_KEY` under **Settings → Secrets and variables → Actions**.
3. Bump `version` in `packages/<plugin>/plugin.json` and push to `acode` — only modified plugins are built and published. You can also trigger a manual release via **Actions → Publish Acode Plugins → Run workflow**.

---

## Community & License

- **Documentation:** [docs.acode.app](https://docs.acode.app)
- **Code of Conduct:** [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md)
- **Security Policy:** [SECURITY.md](./SECURITY.md)
- **Support the Author:** [GitHub Sponsors](https://github.com/sponsors/sebastianjnuwu)
- **License:** [Apache-2.0](./LICENSE)
