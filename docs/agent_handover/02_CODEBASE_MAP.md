# 02 Codebase map

## Top level

| Path | Contents |
|---|---|
| `src/` | Extension code, and the core shared with the desktop app |
| `desktop/` | Windows app: `ui/` (TypeScript), `src-tauri/` (Rust), `e2e/` |
| `public/` | Files packaged as they are: characters, model, emoji, fonts, icons, store locales |
| `library/` | Remote character library. **Live: served to users from `main`** |
| `site/` | Landing page, install guide and privacy page. **Live: deployed from `main`** |
| `tests/` | Extension end-to-end tests and shared fixtures |
| `scripts/` | Asset and data generators, and the community character tool |
| `art/` | Character prompts, roster and manifests. The media files themselves are not in git |
| `docs/` | Project documentation, mostly Chinese |
| `.github/` | Three workflows and the character submission issue form |
| `.agents/`, `.claude/`, `skills-lock.json` | Two installed agent skills (`grill-me`, `grilling`) |

## Extension entry points: `src/entrypoints/`

| File | Responsibility |
|---|---|
| `background.ts` | Service worker: wires hub, engine, tagger, matcher, catalog and hourly library check |
| `media-hook.content.ts` | Page-world hook, all frames, `document_start` |
| `content/index.ts` | Top frame: reports media and mounts the overlay |
| `frame.content.ts` | Subframes: reports media only, kept small |
| `popup/` | Toolbar player |
| `options/` | Options page with tabs Collection, Import, AI models, Settings, plus share and login dialogs |

## Shared UI: `src/components/`

| File | Responsibility |
|---|---|
| `Overlay.svelte` | Position, drag, resize, hover and visibility |
| `Character.svelte` | Plays the pack's state animations |
| `Bubble.svelte` | Emoji, kaomoji and lines, and when each appears |
| `ControlBar.svelte` | Media controls, source picker, reroll, lock |
| `PipView.svelte` | Contents of the always-on-top window |

## Core library: `src/lib/`

| Path | Responsibility |
|---|---|
| `messages.ts` | Every message type and port name |
| `hub.ts`, `registry.ts` | Connects frames; chooses the primary media |
| `settings.ts` | Every stored setting, its key and default |
| `media/` | Snapshot types, page controller, reporter, hook, and adapters for YouTube, YouTube Music, Bilibili and Spotify. All other sites use the generic path |
| `gacha/` | Draw engine and pools |
| `tagging/` | Tagger, AI call, keyword rules; `model/` holds inference |
| `match/` | Automatic matching: `table.ts` rules, `matcher.ts` text matching, `auto.ts` downloads and eviction |
| `dialogue/` | Line picking; `lines.json` is **generated** |
| `emoji/` | Emoji choice, kaomoji and encores; `sheets.gen.ts` is **generated** |
| `pack/` | Pack types, validation, loading and catalog |
| `render/` | Sprite and video renderers behind one `Renderer` interface |
| `remote.ts`, `librarySync.ts` | Remote library download, caching and lock |
| `petdex.ts`, `importer.ts`, `blobstore.ts` | Petdex format, imports and IndexedDB storage |
| `share/` | Exports a character as a zip and pre-fills a GitHub issue |
| `llm/` | AI providers, credentials, OAuth and Node shims |
| `i18n/` | `zh.ts` is the source; `en.ts` and `ja.ts` are typed against it |
| `ui/` | Live state store, presence rule, picture-in-picture and theme |

Unit tests sit beside the code as `*.test.ts`.

## Windows app: `desktop/`

| File | Responsibility |
|---|---|
| `ui/main.ts` | Mounts the overlay and reports hit regions |
| `ui/core.ts` | Desktop counterpart of `background.ts` |
| `ui/sessions.ts` | Turns system sessions into hub ports and snapshots |
| `ui/hitRegions.ts`, `ui/cursor.ts` | Click-through reporting and hover cleanup |
| `ui/shims/` | Replacements for WXT `storage` and `browser` |
| `src-tauri/src/media.rs` | Reads and controls Windows media sessions |
| `src-tauri/src/overlay.rs` | Transparent window, cursor polling. `NO_ACTIVATE` is on line 25 |
| `src-tauri/src/tray.rs` | Tray menu, show or hide, start at login, quit |
| `src-tauri/src/logic.rs`, `payload.rs` | Pure logic and wire types, unit tested |
| `src-tauri/tauri.conf.json` | Window, CSP, bundle and version (0.1.0) |

## Scripts

| Script | Purpose | Needs |
|---|---|---|
| `lines2json.py` | Checks and exports character lines. `--check` only checks | Python 3 |
| `video2pack.py` | Turns character videos into a sprite pack | ffmpeg, numpy, Pillow, local art |
| `add-character.mjs` | Validates a submission and adds it to `library/` | Node, `unzip` |
| `subset-font.py` | Rebuilds display fonts. Rerun after adding Chinese or Japanese interface text | fonttools, brotli, source fonts |
| `gen-emoji.mjs`, `gen-raster.mjs`, `gen-placeholders.mjs`, `gen-promo.mjs`, `mascot.mjs` | Regenerate emoji sheets, icons, sample art and store images | Node; some need Chromium or network |

These scripts were read, not run, during the audit, except `lines2json.py --check`.

## Workflows: `.github/workflows/`

| File | Runs on a push to `main` that touches | Does |
|---|---|---|
| `desktop.yml` | `desktop/`, `src/`, `public/`, package files | Front-end checks, `cargo test`, unsigned installers |
| `pages.yml` | `site/` | Deploys to Cloudflare Pages |
| `release.yml` | `package.json`, `desktop/`, itself | Publishes a GitHub Release if this version has none |

No workflow runs on pull requests.

## Large or generated files to skip when reading

`public/model/artists.tsv` (25,826 lines), `public/model/kobutai.bin`, `src/lib/dialogue/lines.json`, `tests/fixtures/model-vectors.json`, `tests/fixtures/real-titles.json`, `package-lock.json`, `desktop/src-tauri/Cargo.lock`, `site/assets/kobutai-intro.mp4` (15 MB), all sprite sheets.
