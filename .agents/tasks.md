# Monorepo Tasks

Quick operational checklists for maintaining `sebastianjnuwu/acode-plugins`.

## 1. Publish a New Plugin Version
- [ ] Bump `version` in `packages/<plugin>/plugin.json` and `packages/<plugin>/package.json`
- [ ] Add release notes to `packages/<plugin>/changelogs.md`
- [ ] Update version badges in `packages/<plugin>/readme.md` and root `readme.md`
- [ ] Run `npm run lint`, `npm run format`, and `npm run build` inside `packages/<plugin>`
- [ ] Commit and push to `acode` (triggers `.github/workflows/publish-plugins.yml`)
- [ ] Verify the upload and `plugin_scanner` security scan status on [acode.app](https://acode.app)

## 2. Trigger Manual Publish (GitHub Actions)
- [ ] Open **Actions → Publish Acode Plugins → Run workflow**
- [ ] Select the target plugin (`all` or a specific package)
- [ ] Enable `create_if_missing` only for brand-new free plugins (paid plugins must be submitted manually on `acode.app`)

## 3. Add a New Plugin to the Monorepo
- [ ] Create `packages/<new-plugin>` with `plugin.json`, `package.json`, `icon.png`, `readme.md`, `changelogs.md`, and `.acode/gobuild`
- [ ] Add the plugin row (with `32px` icon) to the root `readme.md` table
- [ ] Add `<new-plugin>` to `workflow_dispatch.inputs.plugin.options` and the `all` array in `.github/workflows/publish-plugins.yml`

## 4. Security Scan Verification (`acode.app`)
- [ ] Remember: *"No security scans yet. Scans run when a new version is uploaded."* means no new `.zip` has been uploaded since `acode.app` enabled `plugin_scanner`
- [ ] Upload a new bumped version via GitHub Actions to trigger the automated scan
