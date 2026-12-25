---
title: Tungsten Shell
emoji: 🧱
colorFrom: indigo
colorTo: red
sdk: static
license: mit
pinned: false
short_description: Shared tokens, topbar, backup contract, single-file build
---

# Tungsten Shell

**Tungsten Shell** is the shared template behind the Tungsten suite. Copy these files into an app so every tool has the same design, the same local-first behaviour, and the same build.

**Build model:** Tungsten Shell uses an **esbuild single-file bundler**, not a zero-build setup. Each app keeps its source in `version-a/` and ships a prebuilt `version-b/` file made by `scripts/build-single.mjs`. Rebuild after every source change.

## What is inside

| File | Purpose |
| :--- | :--- |
| `css/tokens.css` | Design tokens: colours, fonts, radii, shadows, light and dark themes. `--topbar-h: 48px`. |
| `css/base.css` | Reset, typography, focus ring, helpers (`mono`, `tnum`, `break-all`), loading and view states. |
| `css/shell.css` | App shell, sidebar, the unified 48px top bar, offline status pill, responsive rules. |
| `css/components.css` | Core buttons, badges, cards, fields, modal, settings, toast and empty states. |
| `js/backup.js` | Shared backup contract `{ app: "tungsten-<name>", version: 1, state }`, JSON/CSV export helpers and file download. |
| `js/shell.js` | Theme, toast, modal, offline pill, "Download Offline HTML" button and standard backup controls. |
| `js/metrics.js` | Cookie-free aggregate counts: sends only the app name and one event name to the suite counter (no cookies, no IDs). Skips offline use and single-file builds. Copy it into an app and set `APP`. |
| `js/install.js` | Small install bar that uses the browser's own install prompt, shown only after the app dispatches `tungsten:task-done`. |
| `scripts/build-single.mjs` | The esbuild single-file bundler: Version A (PWA files) to Version B (one standalone HTML file). |
| `build.config.example.json` | Example config for the build script. |

## Standard layout in every Tungsten app

```text
.
├── index.html                 # landing page (links Version A, Version B, ?mode=lite redirect)
├── build.config.json          # input for scripts/build-single.mjs
├── scripts/build-single.mjs   # copied from this folder
├── version-a/                 # PWA: index.html, manifest, sw.js, css/, js/, icons/, data/
│   ├── css/tokens.css         # copied from this folder (keep identical)
│   ├── css/base.css           # copied from this folder (keep identical)
│   ├── js/backup.js           # copied from this folder (keep identical)
│   └── index.html
└── version-b/
    ├── index.html             # generated single file, runs from file://
    └── README.md              # Space card for the single-file build
```

## Unified top bar

Every app uses the 48px top bar. The right side holds the offline status pill, the **Download Offline HTML** button, a theme toggle and a Settings button.

```html
<header class="topbar">
  <button class="icon-btn topbar__menu" type="button" data-shell="menu" aria-label="Open navigation" aria-expanded="false"></button>
  <span class="topbar__brand">Tungsten App</span>
  <div class="topbar__actions">
    <span class="net-pill" id="net-pill" role="status" aria-live="polite" title="Connection status">
      <span data-net-icon></span><span class="net-pill__online-label">Online</span><span class="net-pill__offline-label">Offline</span>
    </span>
    <button class="chip-btn" type="button" data-shell="offline-html" title="Download this app as one HTML file that works offline">
      <svg class="icon" viewBox="0 0 24 24" aria-hidden="true"><path d="M12 3.5v11m-4.5-4 4.5 4.5 4.5-4.5M4.5 19.5h15"/></svg>
      <span data-shell-label>Offline HTML</span>
    </button>
    <button class="icon-btn" type="button" data-shell="theme" aria-label="Switch theme" title="Switch theme"></button>
    <button class="icon-btn" type="button" data-shortcut="settings" aria-label="Open settings" title="Settings"></button>
  </div>
</header>
```

## Backup contract

Every app exports and accepts exactly this JSON envelope:

```json
{
  "app": "tungsten-<name>",
  "version": 1,
  "state": {}
}
```

- `import { parseBackup, serializeBackup, exportBackupFile } from './backup.js'` in the app.
- `import { mountBackupControls, backupSectionHtml } from './shell.js'` wires identical Export JSON / Import backup / Reset all data buttons in any settings modal.
- OpenPolyglot keeps accepting its legacy `"app": "openpolyglot"` backups through `aliases`.

## Build: Version A (PWA) and Version B (standalone HTML)

Copy `scripts/build-single.mjs`, add a `build.config.json`, then run:

```bash
node scripts/build-single.mjs
```

The script bundles the Version A entry with esbuild (`iife`, `es2020`), inlines every stylesheet in the listed order, removes manifest/icon/module-script links, embeds the favicon, and writes one HTML file to `version-b/index.html`. It needs network only once to fetch `esbuild@0.25.10` through `npx`; set `ESBUILD_BIN` or install esbuild locally to skip that.

Optional `prelude` config names a module that exports `async function prelude(ctx)` and returns `{ scripts: string[], stats: string }`. OpenPolyglot uses it to embed its curriculum JSON as JavaScript.

## Apps built on this template

| App | Live | Notes |
| :--- | :--- | :--- |
| [Tungsten Calculator](https://huggingface.co/spaces/tungsten-org/tungsten-calc) | https://tungsten-org-tungsten-calc.static.hf.space/ | `?mode=lite` for the compact calculator; `tungsten-calc-lite` redirects there |
| [Tungsten X-Ray](https://huggingface.co/spaces/tungsten-org/tungsten-xray) | https://tungsten-org-tungsten-xray.static.hf.space/ | BYOK RPC, JSON/CSV export, dark-first theme |
| [Tungsten Write](https://huggingface.co/spaces/tungsten-org/tungsten-write) | https://tungsten-org-tungsten-write.static.hf.space/ | Markdown editor, `?mode=focus`, `.md`/`.html`/`.pdf`/`.docx` export |
| [OpenPolyglot](https://huggingface.co/spaces/tungsten-org/openpolyglot) | https://tungsten-org-openpolyglot.static.hf.space/ | Russian + Polish courses, shared backup contract |
| Tungsten Grid (`tungsten-grid`) | — | **Planned (not yet published)** |
| Tungsten Voxel (`tungsten-voxel`) | — | **Planned (not yet published)** |

## Suite site

The whole suite also runs from one free site: https://tungsten-suite.tungsten-org.workers.dev/ (source: `tungsten-site`). It hosts copies of the apps under `/xray/`, `/write/`, `/calc/` and `/openpolyglot/`, plus single-file downloads, guides and a one-file backup for all apps on that site.

## License

MIT. See [LICENSE](LICENSE).
