# Kobutai

A small animated character that reacts to the media you are playing and controls it. One TypeScript core in `src/` serves a Chrome and Edge extension (WXT, Svelte 5, Manifest V3) and a Windows app (Tauri 2, `desktop/`). An on-device classifier tags the content, and a character is drawn at random from the matching pool. No backend, accounts or analytics.

**New here?** Read [docs/agent_handover/00_START_HERE.md](docs/agent_handover/00_START_HERE.md), then [CURRENT_STATE.md](CURRENT_STATE.md) and [NEXT_ACTIONS.md](NEXT_ACTIONS.md).

## Where things are

- `src/entrypoints/background.ts`: service worker that wires everything together
- `src/entrypoints/content/index.ts`, `frame.content.ts`, `media-hook.content.ts`: page side
- `src/entrypoints/popup/`, `src/entrypoints/options/`: extension pages
- `src/components/Overlay.svelte`: the character on the page, also used by the desktop app
- `src/lib/`: `media/`, `gacha/`, `tagging/`, `match/`, `dialogue/`, `pack/`, `llm/`, `i18n/`, `settings.ts`
- `desktop/ui/core.ts`: desktop counterpart of `background.ts`; `desktop/src-tauri/src/`: Rust
- `public/packs/`, `public/model/`: built-in characters and classifier files
- `library/`: remote characters, **live to all users from `main`**
- `site/`: landing page, **deployed from `main`**

## Commands

```bash
npm ci                    # Node 22
npm run dev               # Chrome with hot reload
npm run check             # types, unit tests, build
npm run e2e               # Playwright against a fresh test build
npm run desktop:check     # desktop types and unit tests, any OS
npm run desktop:e2e       # desktop page with Tauri stubbed
npm run zip               # store package in .output/
npx vitest run src/lib/gacha                 # part of the unit tests
python3 scripts/lines2json.py --check        # character lines
```

Running or packaging the desktop app needs Windows (`npm run desktop:dev`, `npm run desktop:build`).

## Rules

- **Get the owner's approval before** pushing to `main`, touching `library/`, releasing, or adding permissions, network requests or paid features. Pushing `library/` reaches every install within about 12 hours. A new `package.json` version on `main` publishes a release.
- **Do not rename `happydesk` identifiers.** The IndexedDB name holds users' characters.
- **Do not hand-edit generated files**: `src/lib/dialogue/lines.json` (source: `docs/characters/lines/*.md`), `src/lib/emoji/sheets.gen.ts`, `public/model/*`.
- Interface text goes in `zh.ts`, `en.ts` and `ja.ts` together, or the type check fails.
- Character lines are written and reviewed by people. AI may only choose a tag or mood.
- Draws stay uniform: no rarity, nothing paid.
- Changes in `src/` also affect the desktop app. Engine wiring exists twice: `background.ts` and `desktop/ui/core.ts`.
- The Rust and TypeScript contract is `docs/development/DESKTOP.md` section 4. Change it there first.
- Keep `PRIVACY.md` and `site/privacy.html` true when data or network use changes.
- Agreed product decisions are in `docs/product/DESIGN.md`. Changing them needs the owner's confirmation.
- The repository is public: no secrets, private notes or user data. Never log `llmCredentials`.
- Report only checks you ran.

## Priorities and risks

1. No checks run on pull requests, and `main` is unprotected.
2. The Windows app has no recorded test on a real machine, and its installers are unsigned.
3. Data and art licensing must be settled before any paid offering.
4. `docs/product/GOAL.md` stops at 2026-10-03; use `CURRENT_STATE.md` for status.

## More

[Architecture](docs/agent_handover/01_ARCHITECTURE.md) · [Codebase map](docs/agent_handover/02_CODEBASE_MAP.md) · [Status and known issues](docs/agent_handover/03_DEVELOPMENT_STATUS.md) · [Decisions](docs/agent_handover/04_TECHNICAL_DECISIONS.md) · [Environment](docs/agent_handover/05_ENVIRONMENT.md) · [Data and validation](docs/agent_handover/06_DATA_AND_VALIDATION.md) · [Roadmap](docs/agent_handover/07_ROADMAP.md) · [Agent context](docs/agent_handover/08_AGENT_CONTEXT.md) · [Original docs, mostly Chinese](docs/README.md)
