# 05 Environment

## Requirements

| Need | Version | Checked |
|---|---|---|
| Node.js | 22, as in CI | 22.24.0 worked |
| npm | Ships with Node; lockfile is `package-lock.json` | 10.9.9 worked |
| Chromium | For end-to-end tests: `npx playwright install chromium` | The audit machine had one installed |
| Python 3 | Only for `scripts/*.py` | `lines2json.py --check` ran |
| Rust stable, Windows, WebView2 | To run or package the desktop app | Not available in the audit; CI does this |

No environment variables, keys or `.env` file are needed to build or test.

## Setup

```bash
npm ci        # also runs `wxt prepare`, which generates .wxt/ types
```

If type checking complains about missing `.wxt` files, run `npx wxt prepare`.

## Commands

| Command | Does | Result on 2026-12-27 |
|---|---|---|
| `npm run dev` | Opens Chrome with hot reload | Not run |
| `npm run typecheck` | `svelte-check`, warnings fail | Pass |
| `npm test` | Unit tests | Pass: 341, 1 skipped |
| `npm run build` | Builds `.output/chrome-mv3` | Pass, 14.78 MB |
| `npm run check` | The three above in order | Each part passed separately |
| `npm run e2e` | Test build to `.output-e2e`, then Playwright | Pass: 40, 6 skipped |
| `npm run zip` | `.output/kobutai-<version>-chrome.zip` for stores | Pass, 9.64 MB |
| `npm run match:check` | Checks the matching table against live Petdex | Pass. Behind a proxy, prefix it with `NODE_USE_ENV_PROXY=1` |
| `npm run desktop:check` | Desktop types and unit tests, any OS | Pass: 97 |
| `npm run desktop:ui:build` | Builds `desktop/dist` | Pass |
| `npm run desktop:e2e` | Desktop page in Chromium with Tauri stubbed | Pass: 2 |
| `npm run desktop:dev`, `npm run desktop:build` | Run or package the app | Not run, needs Windows |
| `python3 scripts/lines2json.py --check` | Validates character lines | Pass: 857 lines in each language |

One file or test at a time:

```bash
npx vitest run src/lib/gacha
npx playwright test overlay                    # needs .output-e2e from `npm run e2e`
HEADED=1 npx playwright test popup             # same, with a visible browser
```

Load the extension by hand: `npm run build`, open `chrome://extensions`, turn on Developer mode, choose **Load unpacked**, pick `.output/chrome-mv3`.

### Environment flags

| Flag | Effect |
|---|---|
| `KOBUTAI_E2E=1` | Builds to `.output-e2e` with host access granted. Never ship this build |
| `PETDEX_LIVE=1` | Adds end-to-end tests against the live Petdex site |
| `MATCH_LIVE=1` | Enables the live matching test (set by `match:check`) |
| `STORE_SHOTS=1` | Regenerates store screenshots |
| `HEADED=1` | Shows the browser in extension end-to-end tests |

## Rust tests without Windows

`cargo test` in `desktop/src-tauri` needs Tauri's system libraries. On a plain Linux machine it stops at `gdk-3.0` before compiling this project's code. The pure logic can be tested alone:

```bash
rustc --edition 2021 --test desktop/src-tauri/src/logic.rs -o /tmp/logic_tests && /tmp/logic_tests
```

For the audit, `lib.rs`, `logic.rs` and `payload.rs` were copied to a temporary crate with only `serde` and `serde_json`: 28 tests passed. `main.rs`, `media.rs`, `overlay.rs` and `tray.rs` were not compiled in the audit. The last Desktop workflow on `main` (`73c6a9b`, 2026-10-25) compiled them on Windows and passed.

## Releases and deployment

| Target | How | Trigger |
|---|---|---|
| GitHub Release | `release.yml` runs `npm run check`, zips, builds Windows installers and publishes `v<version>` | A push to `main` with a new `version` in `package.json` |
| Website | `pages.yml` | A push to `main` touching `site/`. Skipped if the Cloudflare secrets are missing |
| Remote characters | None, `main` is read directly | Any push to `main` touching `library/` |
| Chrome Web Store, Edge Add-ons | By hand: upload the zip | Owner only |

To release: raise `version` in `package.json` and `package-lock.json` with `npm version <x.y.z> --no-git-tag-version`, run `npm run check` and `npm run e2e`, merge to `main`, then the owner uploads the zip to each store. An existing release is left alone unless the workflow is started by hand, which replaces its files and notes.

The desktop version is separate: `desktop/src-tauri/tauri.conf.json` and `Cargo.toml`, both 0.1.0.

Secrets are referenced by name only: `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` in `pages.yml`, and `WINDOWS_CERTIFICATE` in `desktop.yml`, which does nothing useful yet. Whether each is set is UNKNOWN from here.

## Network needs

| Host | Used for |
|---|---|
| `registry.npmjs.org`, `crates.io` | Installing dependencies |
| `raw.githubusercontent.com` | Remote library at run time |
| `assets.petdex.dev` | Petdex import, matching, live tests |
| `fonts.gstatic.com` | `scripts/gen-emoji.mjs` |

## Dependency advisories

`npm audit` on 2026-12-27 listed 11 advisories: 1 critical, 7 high, 3 moderate.

- With `--omit=dev`, one remains: `ws` 8.22.0 (high, memory exhaustion), pulled in by `pi-ai`. Its server and compression code was not found in the built `background.js` by a text search, so it probably does not ship. That is not proof.
- The critical one is `vite` 8.3.2, which concerns the development server. Avoid exposing `npm run dev` or `desktop:ui:dev` to a network until it is updated.
- npm says `npm audit fix` resolves `ws`, `vite`, `vitest`, `happy-dom` and `css-what`. The `linkedom` chain under `wxt` has no automatic fix. Nothing was updated during the audit.

## Reproducibility limits

- The source videos behind built-in characters are not in git, so their sheets cannot be rebuilt from a clone.
- The classifier is trained in another project. See [06_DATA_AND_VALIDATION.md](06_DATA_AND_VALIDATION.md).
- Font subsetting needs the original font files, which are not in git.
