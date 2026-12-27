# 00 Start here

Handover package for the next coding agent. Audited at commit `5854018` (`main`) on 2026-12-27.
If `git log` shows newer application commits, trust the code over these pages.

## What Kobutai is

Kobutai (小舞台 / こぶたい, formerly HappyDesk) shows a small animated character that reacts to whatever media is playing, and gives it media controls.

- **Browser extension** (Chrome and Edge, Manifest V3): the main product. A character floats on web pages, is drawn at random from a pool that fits the content (gacha, no rarity, no payment), and controls play, pause, skip, seek and volume across tabs.
- **Windows desktop app** (Tauri 2): an unsigned public preview that does the same for any app reporting to the Windows media session.
- **Landing page** (`site/`): static, on Cloudflare Pages at https://kobutai.pages.dev.

Content is recognised by a 2.1 MB classifier that runs on the device. Users may connect their own AI provider as a second opinion. There is no backend, account or analytics.

## Status labels used in this package

| Label | Meaning |
|---|---|
| **IMPLEMENTED** | Present in the code and checked by reading it, by a test, or both |
| **PARTIAL** | Some of it exists, but it does not work end to end |
| **PLANNED** | Described in docs, art files or comments, with no code |
| **UNKNOWN** | Cannot be verified from this repository |

## Current state in one minute

| Area | State |
|---|---|
| Extension 0.2.0 | IMPLEMENTED. Released on GitHub 2026-10-25 |
| Windows app 0.1.0, milestone D1 | IMPLEMENTED in code, built by CI, unsigned. Behaviour on real Windows machines: UNKNOWN |
| Desktop D2 (settings, AI, library) and D3 (signing, auto-update) | PLANNED |
| Three hidden characters | PARTIAL: lines and manifests exist, art and trigger code do not |
| AI-generated characters | PLANNED, deliberately deferred |
| Tests | All suites that can run on Linux passed on 2026-12-27, see [CURRENT_STATE.md](../../CURRENT_STATE.md) |
| Work in progress | None found: no open PRs or issues, no unmerged branch worth keeping |

## What to do first

1. Read [CLAUDE.md](../../CLAUDE.md), this page, then [CURRENT_STATE.md](../../CURRENT_STATE.md).
2. Pick up work from [NEXT_ACTIONS.md](../../NEXT_ACTIONS.md). Item 1 is where to resume unless the owner asks for something else.
3. Set up and get a baseline:

   ```bash
   npm ci
   npm run check          # extension: types, unit tests, build
   npm run desktop:check  # desktop front end: types, unit tests
   ```

4. Read the page below that matches your task.

| Page | Read it when |
|---|---|
| [01_ARCHITECTURE.md](01_ARCHITECTURE.md) | You need to know how the parts talk to each other |
| [02_CODEBASE_MAP.md](02_CODEBASE_MAP.md) | You need to find the right file |
| [03_DEVELOPMENT_STATUS.md](03_DEVELOPMENT_STATUS.md) | You need to know what is done, half done, or broken |
| [04_TECHNICAL_DECISIONS.md](04_TECHNICAL_DECISIONS.md) | You are about to change a design choice |
| [05_ENVIRONMENT.md](05_ENVIRONMENT.md) | You are setting up, testing, building or releasing |
| [06_DATA_AND_VALIDATION.md](06_DATA_AND_VALIDATION.md) | You touch the model, characters, lines or stored data |
| [07_ROADMAP.md](07_ROADMAP.md) | You are planning, or need the owner's open decisions |
| [08_AGENT_CONTEXT.md](08_AGENT_CONTEXT.md) | Always, before your first change |

## Five things that cause real damage

1. **Pushing `library/` to `main` publishes to users.** Every install syncs `library/index.json` from the `main` branch, by default within 12 hours (`src/lib/remote.ts:10`, `src/lib/librarySync.ts`).
2. **Pushing to `main` can deploy.** `site/**` deploys the website. A new `version` in `package.json` publishes a GitHub Release.
3. **Do not rename `happydesk` identifiers.** The IndexedDB name (`src/lib/blobstore.ts:7`) holds users' imported characters.
4. **Do not hand-edit generated files**: `src/lib/dialogue/lines.json`, `src/lib/emoji/sheets.gen.ts`, `public/model/*`.
5. **The repository is public.** Never commit keys, private notes or user data.

## Older documentation

Most existing docs are in Chinese and indexed in [docs/README.md](../README.md). They are detailed and mostly accurate on behaviour, but several status statements are out of date. [03_DEVELOPMENT_STATUS.md](03_DEVELOPMENT_STATUS.md#documents-that-disagree-with-the-code) lists each one.
