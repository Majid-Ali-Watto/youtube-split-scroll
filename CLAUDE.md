# CLAUDE.md

Split Scroll for YouTube: a Manifest V3 browser extension that moves YouTube comments into a left column with independent scrolling and a docked player.

Store listing and privacy: `store/listing.md`, `PRIVACY.md`. Changes: `CHANGELOG.md`.

## Commands

- `npm ci`: install (`package-lock.json` is committed).
- `npm run check-version`: fails if `manifest.json` and `package.json` versions differ.
- `npm run lint`: `web-ext lint`. Passes (exit 0); it reports one existing `MANIFEST_FIELD_UNSUPPORTED` warning for `background.scripts`.
- `npm run build`: `web-ext build` into `dist/` as `youtube-split-scroll-<version>.zip`. Not run during this check.
- `npm run icons`: regenerate `icons/` and `store/promo-440x280.png` from the SVG sources. Needs `npm run test:install` once.
- `npm test`: Playwright smoke tests against live youtube.com. Needs network and `npm run test:install` once.

## Layout

- `manifest.json`: MV3 manifest. The only place permissions and content-script matches are declared.
- `background.js`: service worker (toggle command).
- `settings.js`, `content.js`, `styles.css`: content script and CSS on `www.youtube.com`. `settings.js` loads first.
- `popup.html`, `popup.js`, `popup.css`: toolbar popup.
- `_locales/en/messages.json`: all user-facing strings, referenced as `__MSG_*__`.
- `icons/`, `store/`, `docs/screenshots/`: assets.
- `scripts/check-version.js`, `scripts/build-icons.mjs`: release and asset helpers.
- `tests/`: Playwright specs. `web-ext-config.mjs`: what goes into the store ZIP.

## Rules

- Version is in `manifest.json` and `package.json`. Bump both; `check-version` and CI enforce it, and a `v*` tag must match `manifest.json`.
- Permissions stay minimal: `storage` only, host `*://www.youtube.com/*` only. Widening them changes the privacy story (`data_collection_permissions: none`).
- Keep the `browser_specific_settings.gecko` id and `strict_min_version` unless you mean to change the Firefox listing.
- Add user-facing text to `_locales/en/messages.json` and reference it with `__MSG_*__`.
- Release: push a `vX.Y.Z` tag. `release.yml` checks the version, lints, builds the ZIP and creates the GitHub release.
- A failing `smoke.yml` run (weekly, live YouTube) usually means a YouTube selector changed in `content.js`.

## Done means

- `npm run check-version` and `npm run lint` pass.
- `npm run build` passes for changes to the manifest, code or assets.
- Changes to `content.js` selectors or DOM handling: run `npm test` (needs network) or check on youtube.com.
