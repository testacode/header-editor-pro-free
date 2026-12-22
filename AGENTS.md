# AGENTS.md

Header Editor Pro - Free is a Chrome and Firefox extension (Manifest V3) that edits HTTP headers, redirects and cookies per profile. Vanilla JavaScript, bundled with Rspack. One `src/manifest.json` serves both browsers. This repository is public: internal notes go in `plans/` (gitignored), never in `docs/`.

## Commands

- `npm run code-quality`: lint + format check + tests, the same gate CI runs.
- `npm run build`: build into `dist/`; load that folder in `chrome://extensions`.
- `npm run playground -- --check`: end-to-end check in Chrome for Testing. Unit tests mock `chrome.*`, so this is the only check that runs the real rule engine. It must pass before opening a PR.
- `npm run build:site`: regenerate the website.
- `npm run store:screenshots`: regenerate the store and landing images.

Every user-visible feature gets a section in `scripts/playground/page.html`, seed data in `run.mjs` and a step in `runChecks`.

## Where things are

- `src/popup/popup.js` is the UI and `src/background/background.js` the service worker. `popup.js` is already split into managers: extend those instead of growing it.
- `src/background/rule-compiler.js` turns state into declarativeNetRequest rules. Keep it pure, with no `chrome.*`.
- `src/popup/requestly-import.js` is the pure parser for Requestly exports; `import-export.js` wires it in.

## Generated files

`index.html`, `privacy.html`, `404.html`, `sitemap.xml`, `README.md` and the `es/ ja/ ko/ ru/ zh-CN/ zh-TW/` folders are generated from `site/` and committed so GitHub Pages can serve them. Edit `site/templates/` and `site/locales/`, run `npm run build:site`, and commit the result.

## Text and languages

Every string the user reads comes from the catalogs. In JS use `t('key')` from `src/popup/i18n.js`; in HTML use `data-i18n`, `data-i18n-title`, `data-i18n-placeholder` or `data-i18n-value`. Errors that reach the UI are `throw new LocalizedError('errKey', ...)`.

- A new key goes in all 7 files under `src/_locales/`; the tests fail otherwise. `appName` and `appDesc` also have store length limits.
- The extension uses `zh_CN` and the site uses `zh-CN`, with separate catalogs.
- Not translated: the `'default'` profile key, HTTP header names, tab-group colours, storage keys and `console.*` messages.

Full rules: `docs/i18n.md`.

## Behaviour to preserve

- Rules are swapped in one atomic update. Removing and adding in two calls lets traffic through with no rules.
- Redirects cover subresources only, not pages or frames. Users write `$1` and the compiler emits `\1`.
- A redirect's optional CORS headers have the lowest priority, so headers the user sets always win.
- Managed cookies are appended to the `Cookie` header and never written to the browser's cookie jar, so pausing or switching profile removes them.
- Profiles scoped to a tab group run together with the selected profile. Firefox ignores tab groups.
- Notes never affect rules.
- The theme is in `localStorage`, not `chrome.storage`, so it applies before the first paint. `popupPinned` has its own storage key so that writing it doesn't wake the background.
- `migrateLegacyFlags()` reads data saved by versions up to 2.6.2. Keep it.

## Code style

- ES2020 classes, no TypeScript, no CSS frameworks.
- Keep the existing `console.*` calls: they are there for debugging on the device.
- Stores accept minified code but not obfuscated code.

## Releasing

`./scripts/release.sh` bumps the version in `src/manifest.json`, `package.json` and the mock in `src/__tests__/setup.js`, and updates the lockfile. All four must agree, because CI runs `npm ci`.

The privacy policy URL is set in each store's dashboard, not in the manifest, and is always the English page.

## Docs

`docs/GOTCHAS.md` (read it before touching rules, i18n or the build), `docs/development.md`, `docs/usage.md`.
