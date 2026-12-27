# 01 Architecture

Everything here is IMPLEMENTED unless marked otherwise. Paths are relative to the repository root.

## Overview

One TypeScript core in `src/` serves two hosts.

| | Browser extension | Windows app |
|---|---|---|
| Host | Chrome MV3, built with WXT 0.21 (Vite) | Tauri 2: Rust shell plus WebView2 |
| Media source | Content scripts in every frame | Windows system media sessions (GSMTC) |
| Where the core runs | Service worker, `src/entrypoints/background.ts` | The overlay page itself, `desktop/ui/core.ts` |
| Overlay | `src/components/Overlay.svelte` in a Shadow DOM | The same component in a transparent, click-through window |
| Storage | `chrome.storage` and IndexedDB | `localStorage` shim and IndexedDB |

There is no server. The only first-party remote data is the character library, read from this repository on `raw.githubusercontent.com`.

## Extension data flow

```mermaid
flowchart TD
  subgraph Page["Web page, every frame"]
    H["media-hook.content.ts (page's own JS world)"]
    R["frame.content.ts and content/index.ts: adapter, controller, reporter"]
    O["Overlay in Shadow DOM (top frame only)"]
  end
  subgraph SW["Background service worker"]
    HUB["Hub and MediaRegistry"]
    G["GachaEngine"]
    T["Tagger"]
    M["AutoMatcher (opt-in)"]
    C["PackCatalog"]
  end
  H -- "data-happydesk-* attributes, happydesk:* events" --> R
  R -- "snapshot, port 'happydesk'" --> HUB
  HUB -- "command" --> R
  HUB -- "primary content changed" --> G
  G --> M
  G --> T
  G --> C
  G -- "draw" --> HUB
  HUB -- "state and draw" --> O
  O -- "command, select, reroll, lock" --> HUB
```

1. **Hook.** `src/entrypoints/media-hook.content.ts` runs in the page's JavaScript world at `document_start`. It mirrors Media Session handlers, metadata and media elements that never enter the DOM (Spotify) through `src/lib/media/bridge.ts`.
2. **Report.** Each frame picks an adapter (`src/lib/media/adapters/`), builds a `MediaSnapshot` (`src/lib/media/types.ts`) and sends it over a port. `src/lib/media/reporter.ts` polls every 2 s and reconnects with backoff up to 10 s.
3. **Choose the primary.** `src/lib/registry.ts` keeps one entry per `tabId:frameId`. The primary is the entry that started playing most recently, unless the user picked one since.
4. **Draw.** When site, title, artist or playing state changes, `background.ts` queues `engine.onMedia()`. All engine work runs through one promise chain so draws never interleave.
5. **Broadcast.** The hub sends registry state and the current draw to every top frame and to the popup.
6. **Render.** The overlay shows itself while something is audible and for 5 minutes after (`src/lib/ui/presence.ts`), then draws the character through `src/lib/render/renderer.ts`.

Message types live in `src/lib/messages.ts`. The popup connects on its own port (`kobutai-view`), accepted only from extension URLs. It can send commands but not report media.

## Picking a character

`src/lib/gacha/engine.ts` and `src/lib/gacha/pool.ts`:

1. If a character is locked, stop: no draw, no tagging, no AI call.
2. If this content was drawn before (last 50 kept), restore that character.
3. If automatic matching is on, try the rule table (`src/lib/match/table.ts`). A slow download does not block: a pool draw happens now and `adopt()` swaps in the match when it arrives.
4. Tag the content, then draw uniformly at random from the pool.
5. The user may reroll once per content.

Pool order: packs of the genre, else packs of the content type (preferring a matching `vclass` for video), else packs with no tags, else all packs.

## Tagging

`src/lib/tagging/tagger.ts`:

```
on-device model ── confidence >= 0.9, or no AI configured ──> use it
       │ below 0.9 and AI configured
       ▼
cached AI answer ──> else ask the user's AI, wait up to 6 s ──> else use the model's answer
```

- The model lives in `src/lib/tagging/model/classifier.ts` (inference) and `local.ts` (loading, threshold, live hosts). Its files are in `public/model/`.
- Keyword rules (`src/lib/tagging/rules.ts`) are used only when the model fails to load.
- The AI call (`src/lib/tagging/ai.ts`) forces a `set_tags` tool with enumerated values. It sends the title, artist and hostname, nothing else.
- An answer below 0.9 carries `unsure`, which stops characters from saying anything specific about the content.

## Characters

| Source | Stored in | Loaded by |
|---|---|---|
| Built in (12) | `public/packs/` | `src/lib/pack/loader.ts` |
| Remote library | IndexedDB, metadata in `local:remotePacks` | `src/lib/librarySync.ts`, `src/lib/remote.ts` |
| Petdex or local import | IndexedDB, metadata in `local:userPacks` | `src/lib/importer.ts`, `src/lib/petdex.ts` |

`src/lib/pack/catalog.ts` merges them in that order and removes the ones the user deleted. `src/lib/pack/validate.ts` checks every manifest. Large assets are referenced as `hdblob:<key>`; content scripts cannot read the extension's IndexedDB, so they ask the background with a `get-blob` message.

Extension-packaged art is drawn as a CSS background. Anything else is fetched and painted to a canvas, which avoids the page's content security policy.

## Bubbles and lines

`src/components/Bubble.svelte` shows an emoji, a kaomoji or a spoken line.

- `src/lib/emoji/pick.ts` picks the emoji, and `encore.ts` schedules repeats during long plays.
- `src/lib/dialogue/dialogue.ts` picks a line for an event and mood. Only built-in characters speak, and every line is pre-written.

## Optional AI providers

`src/lib/llm/` wraps `@earendil-works/pi-ai`. That library expects Node, so `wxt.config.ts` aliases `node:http` and `node:crypto` to browser shims in `src/lib/llm/shims/`. OAuth sign-in captures the redirect to `localhost` from the sign-in tab instead of running a server. Credentials stay in `chrome.storage.local`, and Web Locks prevent two contexts refreshing the same token.

## Windows app

```mermaid
flowchart LR
  W["Windows media sessions"] --> MR["media.rs"]
  MR -- "event media://sessions" --> S["desktop/ui/sessions.ts"]
  S -- "one PortLike per session" --> C["desktop/ui/core.ts: Hub, engine, model"]
  C --> OV["Overlay.svelte"]
  C -- "command media_command" --> MR
  OV --> HR["hitRegions.ts"] -- "command set_hit_regions" --> OR["overlay.rs"]
  OR -- "event overlay://cursor" --> OV
```

- The Rust side is thin. Testable logic sits in the library target `kobutai_core` (`desktop/src-tauri/src/lib.rs`, `logic.rs`, `payload.rs`).
- The Rust to TypeScript contract is section 4 of [DESKTOP.md](../development/DESKTOP.md). Change that section first, then both sides.
- `desktop/vite.config.ts` maps `@` to `src/` and `#imports` to `desktop/ui/shims/imports.ts`, so shared code runs without changes.
- `sessions.ts` maps app IDs to pseudo-sites (Spotify becomes `open.spotify.com`) so the classifier's site rules still work.
- `core.ts` duplicates the wiring in `background.ts` without AI, library sync, Petdex and alarms. **A change to the engine wiring usually has to be made in both files.**

## Main dependencies

| Package | Why |
|---|---|
| `wxt`, `@wxt-dev/module-svelte` | Extension build, manifest and storage API |
| `svelte` 5 | All UI |
| `@earendil-works/pi-ai` | AI providers; the bulk of the 2.1 MB `background.js` |
| `@tauri-apps/api`, `@tauri-apps/cli` | Desktop app |
| `vitest`, `happy-dom`, `@playwright/test` | Tests |
| `tauri`, `windows` and two Tauri plugins (Rust) | See `desktop/src-tauri/Cargo.toml` |

## Security and privacy boundaries

- Permissions are `storage` and `alarms`. Host access is optional and requested for one origin at a time.
- Content scripts run on all sites but read only media state.
- Packaged art uses `use_dynamic_url`, so pages cannot detect the extension by probing URLs. An end-to-end test guards this.
- Library assets must be HTTPS raster images or WebM, at most 8 MB each and 100 packs per library. SVG is refused.
- [PRIVACY.md](../../PRIVACY.md) must match the actual data flow. Update it, and `site/privacy.html`, with any new network request or stored data.
