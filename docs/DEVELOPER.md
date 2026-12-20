# Developer Documentation

This document covers local development, testing, packaging, publishing, and contribution workflows. See [FILES.md](./FILES.md) for a directory overview. The [Asset Policy](#asset-policy) at the end defines where images and other static assets belong.

## Contents

- [Prerequisites](#prerequisites)
- [Install dependencies](#install-dependencies)
- [Available scripts](#available-scripts)
- [Run and test locally](#run-and-test-locally)
  - [Run the web app locally](#run-the-web-app-locally)
  - [Test the production build and PWA](#test-the-production-build-and-pwa)
  - [Run the VS Code extension locally](#run-the-vs-code-extension-locally)
  - [Manual smoke test checklist](#manual-smoke-test-checklist)
- [Build and package the VS Code extension](#build-and-package-the-vs-code-extension)
- [Publishing and distribution options](#publishing-and-distribution-options)
  - [Host the web app only](#host-the-web-app-only)
  - [Publish to the VS Code Marketplace](#publish-to-the-vs-code-marketplace)
  - [Publish to Open VSX](#publish-to-open-vsx)
  - [Distribute a VSIX directly](#distribute-a-vsix-directly)
  - [Chrome extension status](#chrome-extension-status)
- [Contributing, forking, and license](#contributing-forking-and-license)
  - [Contribute](#contribute)
  - [Fork and rebrand](#fork-and-rebrand)
  - [License](#license)
- [Asset Policy](#asset-policy)

## Prerequisites

| Tool | Requirement |
| --- | --- |
| Node.js | 20 or later (22 LTS recommended) |
| npm | 10 or later (the repo uses lockfile v3) |
| VS Code | 1.90 or later (`engines.vscode` in `package.json`) |
| Browser | Chrome or Edge for the web app; the File System Access API (`showDirectoryPicker`) is required |
| `vsce` | Optional, for packaging/publishing: `npm install -g @vscode/vsce` |

No database, server, or API key is required for local development. Plan data is written to the user's chosen folder as JSON.

## Install dependencies

```bash
git clone https://github.com/manhowong/plan-inplace.git
cd plan-inplace
npm install
```

For a fork, use your fork's URL.

## Available scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Starts the Vite dev server at `http://localhost:3000/` |
| `npm run build` | Builds the web app and PWA into `dist/` |
| `npm run build:extension` | Bundles the extension host into `dist-extension/extension.cjs` |
| `npm run preview` | Serves the production build from `dist/` at `http://localhost:4173/` |
| `npm run lint` | Runs `tsc --noEmit` across the repo |
| `npm run clean` | Removes `dist/` and `dist-extension/` |

There is no `npm test` script or checked-in test suite at the moment. Vitest is installed as a dev dependency; until a suite is added, use `npm run lint` plus the [manual smoke test checklist](#manual-smoke-test-checklist).

## Run and test locally

The project has two runtime targets that share most of the same React code:

- **Web/PWA** — Vite serves `index.html` (landing page) and `app.html` (the app).
- **VS Code extension** — the extension host loads the built web app from `dist/app.html` inside a webview.

### Run the web app locally

```bash
npm run dev
```

Then open:

- `http://localhost:3000/` — landing page
- `http://localhost:3000/app.html` — the application

Use a Chromium-based browser. The app calls `showDirectoryPicker()` to read and write the `plan-inplace/` folder; browsers without the File System Access API cannot create or open plans.

The Vite dev server provides hot module replacement. The PWA service worker is not enabled in dev mode (`devOptions` is not enabled in `vite.config.ts`), so offline behavior must be tested against the production build.

### Test the production build and PWA

```bash
npm run build
npm run preview
```

Open `http://localhost:4173/app.html` and verify:

1. The app loads and can create/open a plan.
2. In DevTools → Application → Service Workers, `sw.js` is installed and activated.
3. Reload once while online so the service worker controls the page.
4. Switch DevTools → Network → Offline, then reload. The app shell should still load.
5. Run `npm run build` again, reload online, and confirm the "New version available" prompt appears. Click **Update** and verify the new build loads.

After a real deployment, open the app online once and refresh once before testing offline behavior, as described in the [PWA Caching Rules](#pwa-caching-rules).

### Run the VS Code extension locally

Two artifacts are involved:

- `dist/` — the web app loaded by `MainView._getHtmlForWebview()` from `dist/app.html`.
- `dist-extension/extension.cjs` — the extension host entry referenced by `main` in `package.json`.

The F5 launch configuration in `.vscode/launch.json` runs `npm run build:extension` automatically, but it does **not** build the web app. Run `npm run build` first, and rerun it whenever web UI files change.

1. Install dependencies and build the web app:
   ```bash
   npm install
   npm run build
   ```
2. Open the repository in VS Code.
3. Open **Run and Debug** (`Ctrl+Shift+D`), select **Run Extension**, and press `F5`.
4. In the Extension Development Host window, open a scratch folder outside this repository (for example `~/plan-inplace-test`). Do not test in the repository itself; creating a plan writes a `plan-inplace/` folder into the workspace.
5. Click the **Plan InPlace** icon in the Activity Bar, create a plan, add a task, and open the full app with `Shift+Alt+P` or the command palette command `Plan InPlace: Open Plan InPlace App`.
6. To debug the webview, focus the webview and run `Developer: Open Webview Developer Tools` from the Extension Development Host command palette.
7. After changing extension code, stop the debug session and press `F5` again (or run `npm run build:extension` and use `Developer: Reload Window`). After changing web UI code, run `npm run build` and reload the Extension Development Host window.

For faster iteration, run watch builds in two terminals:

```bash
# Terminal 1: rebuild dist/ on web changes
npx vite build --watch

# Terminal 2: rebuild the extension host bundle
npx esbuild apps/vscode/extension.ts --bundle --outfile=dist-extension/extension.cjs --external:vscode --platform=node --format=cjs --watch
```

Then use `Developer: Reload Window` in the Extension Development Host instead of relaunching the whole debug session.

### Manual smoke test checklist

Run these checks before opening a pull request or publishing a build.

| Area | Checks |
| --- | --- |
| Web app | Create and open a plan; add, edit, complete, archive, and delete tasks; reload and confirm persistence |
| Web views | Switch between Board and Table; change grouping/settings; drag and drop tasks; verify custom fields |
| PWA | Service worker activates; offline reload works; update prompt appears after a rebuild |
| VS Code sidebar | Create a plan in a workspace; add/archive/delete tasks; reopen the workspace and confirm auto-load |
| VS Code main view | `Shift+Alt+P` opens the app; task changes persist; editing `plan.json` externally refreshes the view |
| VS Code commands | `Plan InPlace: Open Plan InPlace App` and `Plan InPlace: Open Documentation` both work |
| Packaged VSIX | Install the `.vsix`, repeat the extension checks, and verify the webview loads `dist/app.html` |

## Build and package the VS Code extension

Packaging a VSIX requires both build outputs. `npm run build` produces the web app in `dist/`; `npm run build:extension` produces the extension host bundle in `dist-extension/`. Both directories are gitignored but explicitly allowlisted in `.vscodeignore`.

### 1. Bump the version

```bash
npm version patch --no-git-tag-version
```

Use `minor` or `major` instead of `patch` as appropriate, or edit `"version"` in `package.json` manually. The application version in plan metadata comes from `package.json` via `packages/core/logic.ts`, so do not hard-code a second version elsewhere.

### 2. Clean and build

```bash
npm run clean
npm install
npm run build
npm run build:extension
```

### 3. Inspect the package contents

```bash
vsce ls --no-dependencies
```

If `vsce` is not installed globally:

```bash
npx @vscode/vsce ls --no-dependencies
```

The file list should include `package.json`, `README.md`, `LICENSE`, the runtime images under `assets/images/`, `dist/`, and `dist-extension/`. It should **not** include `node_modules/`, `apps/`, `packages/`, `docs/`, `plan-inplace/` (local test data), or `*.vsix`.

### 4. Create the VSIX

```bash
mkdir -p release
vsce package --no-dependencies -o release/plan-inplace-1.2.1.vsix
```

Replace `1.2.1` with the version in `package.json`. Running `vsce package --no-dependencies` without `-o` writes `plan-inplace-<version>.vsix` to the repository root.

Use `--no-dependencies` because the runtime dependencies are already bundled: Vite bundles them into `dist/`, and esbuild bundles them into `extension.cjs`. `node_modules/` is excluded by `.vscodeignore`, so a dependency walk is unnecessary and can produce misleading warnings.

To produce a pre-release build, add `--pre-release`:

```bash
vsce package --pre-release --no-dependencies
```

### 5. Install and verify the VSIX

```bash
code --install-extension release/plan-inplace-1.2.1.vsix --force
```

If the `code` CLI is not on your `PATH`, use the Extensions view: **Views and More Actions...** → **Install from VSIX...**.

### Packaging notes

- Run `vsce` from the repository root so it reads this project's `package.json` and `.vscodeignore`.
- If you add a new runtime file that is not under `dist/`, `dist-extension/`, `assets/images/`, `README.md`, or `LICENSE`, update `.vscodeignore` to include it.
- The generated `plan-inplace/` folder is ignored by Git and by `.vscodeignore`; never publish a developer's local plan data.
- `vsce publish <version>` can bump the version and create a Git commit/tag; use `--no-git-tag-version` if your release process manages tags separately.

## Publishing and distribution options

Choose the target(s) that fit your fork:

| Option | Best for | Command/tool |
| --- | --- | --- |
| Static web hosting | Users who want the app in a browser/PWA | Deploy `dist/` |
| VS Code Marketplace | VS Code users | `vsce publish` |
| Open VSX | VSCodium/Gitpod and other Open VSX clients | `ovsx publish` |
| Direct VSIX | Private/offline distribution | `vsce package` + share the file |

### Host the web app only

```bash
npm run build
```

Deploy the contents of `dist/` to any static host. The build contains both entry points:

- `dist/index.html` — landing page
- `dist/app.html` — the application
- `dist/sw.js` and `dist/workbox-*.js` — generated PWA service worker files
- `dist/assets/` — fingerprinted JS, CSS, and images

**Netlify**: This repo already has a [`netlify.toml`](../netlify.toml) with build command `npm run build` and publish directory `dist`. Connect the repository (or a fork), or deploy manually with the Netlify CLI:

```bash
npm run build
npx netlify deploy --prod --dir=dist
```

**Vercel / Cloudflare Pages / other static hosts**: use `npm run build` as the build command and `dist` as the output directory.

**GitHub Pages**: publish `dist/`. If the site is served from a subpath such as `https://<user>.github.io/<repo>/`, update `base` in `vite.config.ts` and the `id`, `start_url`, and `scope` values in [`apps/web/manifest.webmanifest`](../apps/web/manifest.webmanifest), then rebuild. The current manifest assumes the app is served from the site root.

Hosting requirements and notes:

- Serve over HTTPS. `localhost` is treated as a secure context; plain HTTP on a LAN address is not, so the service worker and File System Access API may not work there.
- Users need a Chromium-based browser for folder access. The app has no backend; plan data stays in the folder the user selects.
- Keep the `index.html` and `app.html` filenames; `app.html` is the app entry point and is also loaded by the VS Code extension.
- Ensure `sw.js` is served without long-lived caching so clients can pick up updates; fingerprinted files under `dist/assets/` can be cached aggressively.
- The provided `netlify.toml` redirects unknown paths to `index.html`. Static files such as `app.html` are still served; verify `/app.html` after deploying.

### Publish to the VS Code Marketplace

The `publisher` field in `package.json` is the Marketplace publisher ID (`manho-wong` in this repository). A fork must use its own publisher ID.

1. Create a publisher at <https://marketplace.visualstudio.com/manage>.
2. Create an Azure DevOps Personal Access Token (PAT) with the **Marketplace (Manage)** scope and **All accessible organizations**.
3. Authenticate `vsce`:
   ```bash
   vsce login <publisher-id>
   ```
4. Publish:
   ```bash
   # Publish the version currently in package.json
   vsce publish --no-dependencies

   # Or bump and publish in one step
   vsce publish patch --no-dependencies
   ```
5. Alternatively publish a VSIX you already built:
   ```bash
   vsce publish --packagePath release/plan-inplace-1.2.1.vsix
   ```

Notes:

- `vsce publish <version>` accepts `patch`, `minor`, `major`, or an exact semver version. When it increments the version, it also creates a Git commit and tag unless you pass `--no-git-tag-version`.
- The Marketplace requires a PNG icon; `package.json` points at `assets/images/icon.png`.
- Microsoft recommends trusted publishing over long-lived PATs. `npx @vscode/vsce publish --oidc` can publish from GitHub Actions using an OIDC token (requires `id-token: write` and `@vscode/vsce` 4.0.0+ with Node.js 22+). Azure DevOps global PATs are scheduled to retire on January 27, 2027.
- Update the hard-coded Marketplace link in `apps/vscode/extension.ts` (`plan-inplace.openMarketplace`) if you publish under a different publisher or extension name.

### Publish to Open VSX

Open VSX is used by VSCodium, Gitpod, and other VS Code-compatible clients.

1. Create a token at <https://open-vsx.org/user-settings/tokens>.
2. Create the namespace once if it does not exist. The namespace must match the `publisher` field:
   ```bash
   export OVSX_PAT="<your-token>"
   ovsx create-namespace <publisher-id>
   ```
3. Publish an existing VSIX:
   ```bash
   ovsx publish release/plan-inplace-1.2.1.vsix
   ```
   Or package and publish from the repository root:
   ```bash
   ovsx publish --no-dependencies
   ```

Use `npx ovsx ...` if the CLI is not installed (`npm install -g ovsx`). Creating a namespace does not automatically grant exclusive ownership; follow the Open VSX namespace-access process if you need to claim it.

### Distribute a VSIX directly

For private, enterprise, or offline distribution, attach `plan-inplace-<version>.vsix` to a GitHub release or share it directly:

```bash
code --install-extension plan-inplace-1.2.1.vsix
```

Use `--force` to reinstall the same version over an existing installation. Users receive updates only when they install a newer VSIX; this path does not provide Marketplace auto-updates.

### Chrome extension status

The repository includes [`chrome/manifest.json`](../chrome/manifest.json), which points at `app.html`, but there is currently no Chrome-specific build or packaging script and `npm run build` does not produce a Chrome extension bundle. Do not treat the Chrome listing path as a supported release target without adding and testing that pipeline (manifest, icons, and built assets assembled into one unpacked extension). The in-app About screen still labels the Chrome extension as "Coming Soon".

## Contributing, forking, and license

### Contribute

- Source: <https://github.com/manhowong/plan-inplace>
- Issues and feature requests: <https://github.com/manhowong/plan-inplace/issues/new>
- Pull requests are restricted to invited contributors to prevent bot-generated PRs. Open a **Become a contributor** issue first:
  <https://github.com/manhowong/plan-inplace/issues/new?template=become-a-contributor.md>
  See [`.github/ISSUE_TEMPLATE/become-a-contributor.md`](../.github/ISSUE_TEMPLATE/become-a-contributor.md).
- Sponsor: <https://github.com/sponsors/manhowong>

Before opening a pull request:

```bash
npm run lint
npm run build
npm run build:extension
```

Also run the relevant checks in the [manual smoke test checklist](#manual-smoke-test-checklist). Keep changes focused, update documentation when behavior or commands change, and do not commit `dist/`, `dist-extension/`, `*.vsix`, or local `plan-inplace/` test data.

Typical fork/branch workflow:

```bash
git clone https://github.com/<your-user>/plan-inplace.git
cd plan-inplace
git remote add upstream https://github.com/manhowong/plan-inplace.git
git fetch upstream
git switch -c fix/my-change
npm install
# make changes, then run lint/build checks
git add <files>
git commit -m "Fix: describe the change"
git push origin fix/my-change
```

### Fork and rebrand

The Apache License 2.0 permits forks and commercial use. If you distribute a fork, keep the license and copyright notices and state that you changed the files (Apache License 2.0, section 4(b)).

Rebranding checklist:

- [`package.json`](../package.json): `name`, `displayName`, `publisher`, `version`, `description`, `icon`, `keywords`, `repository`, `homepage`, `bugs`, and `sponsor`.
- `apps/vscode/extension.ts`: the hard-coded extension ID in the `plan-inplace.openMarketplace` command.
- Web UI links: [`apps/web/components/modules/general/About.tsx`](../apps/web/components/modules/general/About.tsx), [`apps/web/components/modules/general/Help.tsx`](../apps/web/components/modules/general/Help.tsx), and [`index.html`](../index.html).
- [`apps/web/manifest.webmanifest`](../apps/web/manifest.webmanifest): `id`, `name`, `short_name`, `start_url`, `scope`, and icons.
- [`chrome/manifest.json`](../chrome/manifest.json) if you use it.
- [`.github/FUNDING.yml`](../.github/FUNDING.yml), [`.github/ISSUE_TEMPLATE/become-a-contributor.md`](../.github/ISSUE_TEMPLATE/become-a-contributor.md), and [`README.md`](../README.md).
- Deployment configuration such as [`netlify.toml`](../netlify.toml) and any hard-coded web app URLs.
- Branding assets under [`assets/images/`](../assets/images/) and [`public/assets/images/`](../public/assets/images/).

Find remaining references:

```bash
git grep -n -E "manhowong|manho-wong|planinplace\.netlify\.app"
```

After rebranding, run `npm run clean`, rebuild both targets, and repackage the VSIX. Keep the `version` field authoritative: it is imported into plan metadata by `packages/core/logic.ts`.

### License

Plan InPlace is released under the [Apache License 2.0](../LICENSE). Source files may include SPDX license identifiers. Third-party dependencies remain under their own licenses; review them before redistributing a bundle.

## Asset Policy

### Purpose
This policy keeps asset handling consistent across:
- PWA/web app deployment
- Chrome-based installable web app behavior
- VS Code extension packaging and runtime

### Folder Responsibilities

#### `public/assets/images/`
Use for files that must exist at a stable, literal URL.

Examples:
- PWA manifest icons (`icon-192.png`, `icon-512.png`)
- Favicon-style assets referenced directly in HTML
- Critical branding images that should be explicitly precached for offline startup

Characteristics:
- Served as-is at `/assets/images/...`
- Not fingerprinted by Vite
- Best for URL-contract files (manifest/HTML literals)

#### `assets/images/`
Use for application UI assets imported by code.

Examples:
- React component images (`import logo from '@assets/images/logo.png'`)
- Themed UI logos used in TSX modules
- Non-critical UI/media assets

Characteristics:
- Processed and fingerprinted by Vite during build
- Better cache busting when files change
- Preferred for most app-facing images

### Referencing Rules

1. Root HTML (`index.html`, `app.html`) and `manifest.webmanifest`:
- Use literal paths under `/assets/images/...` and ensure those files live in `public/assets/images/`.

2. React/TSX/CSS modules:
- Prefer imports from `assets/images/` (for example `@assets/images/...`).
- Avoid hardcoded `/assets/images/...` URLs in app code unless the file is intentionally served from `public`.

### PWA Caching Rules

1. Critical assets:
- Keep critical branding/icon assets in `public/assets/images/`.
- Include them in VitePWA `includeAssets` so they are precached and available offline on first app launch after service worker install.

2. Non-critical images:
- Use runtime caching (`CacheFirst`) for `/assets/*.(png|jpg|jpeg|svg|webp|gif)` so images are available offline after first successful online fetch.

3. Operational note:
- After deploy, open the app online once and refresh once to activate updated service worker caches before testing offline behavior.

### VS Code Extension Note

Do not assume web `public/` URL paths automatically map to extension webview paths.

For extension UI:
- Prefer extension-safe asset resolution and packaging conventions in extension code.
- Keep extension asset handling independent from web/PWA URL contracts where needed.
