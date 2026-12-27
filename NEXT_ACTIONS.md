# Next actions

**Resume at item 1** unless the owner asks for something else. Baseline and test results: [CURRENT_STATE.md](CURRENT_STATE.md). The order is the audit's recommendation. Remove items when done.

## P1: ready to start, no decision needed

### 1. Run checks on pull requests

- **Why:** nothing tests a change before it reaches `main`, and `main` deploys.
- **Files:** new `.github/workflows/ci.yml`. Use `release.yml` for the Node setup.
- **Do:** on `pull_request`, run `npm ci`, `npm run check`, `npm run desktop:check` and `python3 scripts/lines2json.py --check`. Add a job that installs Chromium and runs `npm run e2e`.
- **Depends on:** nothing.
- **Done when:** a test pull request shows every job passing, a deliberate type error fails it, and the workflow has read-only permissions and no secrets.

### 2. Fix the release link, social tags and stale documents

- **Files:** `.github/workflows/release.yml`, `site/index.html:11`, `site/README.md`, `docs/product/GOAL.md`, `docs/development/DESKTOP.md`, `docs/product/DESIGN.md`, `docs/marketing/store/listing.md`.
- **Do:** separate the URL from the text after `?lang=zh`. Use the full `https://kobutai.pages.dev/` address for `og:image`. Correct each row of [the mismatch table](docs/agent_handover/03_DEVELOPMENT_STATUS.md#documents-that-disagree-with-the-code).
- **Depends on:** the owner's agreement to merge, because `site/` deploys. The published `v0.2.0` notes do not have the broken link. Rerunning the release workflow by hand before this fix would add it.
- **Done when:** the notes template has a separated link, a social card checker shows the image, and no row of the table remains.

### 3. Update vulnerable dependencies

- **Files:** `package-lock.json`, and `package.json` if needed.
- **Do:** run `npm audit fix` without `--force`, and read the lockfile diff. Track the `linkedom` chain under `wxt`, which had no fix.
- **Depends on:** item 1 is helpful, not required.
- **Done when:** the `vite` and `ws` advisories are gone, and `npm run check`, `npm run e2e`, `npm run desktop:check` and `npm run desktop:e2e` pass.

## P2: needs the owner

### 4. Release a patch version

- **Why:** 0.2.0 was built before the Ko-fi link was added.
- **Files:** `package.json`, `package-lock.json`.
- **Do:** follow "Releases and deployment" in [05_ENVIRONMENT.md](docs/agent_handover/05_ENVIRONMENT.md#releases-and-deployment).
- **Depends on:** items 2 and 3, the owner's approval, and the owner's store uploads.
- **Done when:** the GitHub Release has four assets, both stores accept the zip, and the Settings page shows the Ko-fi card.

### 5. Decide on the placeholder library characters

- **Why:** DJ Neko and Idol Star reach every user and do not match the current style.
- **Files:** `library/index.json`, `library/dj-neko/`, `library/idol-star/`.
- **Depends on:** the owner's decision. Merging changes what users see.
- **Done when:** the decision is recorded. If they are removed, an install drops them on its next sync, and `library.spec.ts` still passes.

### 6. Test the Windows app on a real machine

- **Files:** checklist in `docs/development/DESKTOP.md` section 6; likely fixes in `desktop/src-tauri/src/overlay.rs` and `media.rs`.
- **Depends on:** Windows 11 and the installer from `v0.2.0`.
- **Done when:** each of the nine steps has a recorded result, including which players report no title.

### 7. Check what the audit could not reach

- **Do:** run `npm run match:check` and `PETDEX_LIVE=1 npm run e2e`. Open the site, its download links and both store pages. Play something on YouTube, YouTube Music, Bilibili and Spotify.
- **Files:** `src/lib/match/table.ts`, `src/lib/media/adapters/`, `site/`.
- **Depends on:** network access to `kobutai.pages.dev`, `assets.petdex.dev` and the media sites.
- **Done when:** results are in `CURRENT_STATE.md` and any failure is its own item.

## P3: improvements

### 8. Make community submissions easy to preview

- **Files:** `src/lib/importer.ts`, `src/entrypoints/options/Import.svelte`, `docs/characters/COMMUNITY-CHARACTERS.md`.
- **Do:** either read `pack.json` on local import using `validatePack`, or correct the instructions.
- **Done when:** importing an exported character folder keeps its name, tags and animations, with a test.

### 9. Detect Spotify podcasts

- **Files:** `src/lib/media/types.ts`, `src/lib/media/adapters/spotify.ts`, `src/lib/tagging/types.ts`, `src/lib/tagging/model/local.ts`. The classifier already accepts `platformCategory`.
- **Done when:** an episode is tagged `podcast` and a track `music` in unit tests.

### 10. Mention the Windows app in the privacy policy

- **Files:** `PRIVACY.md`, `site/privacy.html` in three languages.
- **Depends on:** the owner's review of the wording.
- **Done when:** both describe what the app reads and stores, checked against `desktop/ui/`.

### 11. Keep hand-added pack fields when regenerating art

- **Files:** `scripts/video2pack.py`, `art/roster.json`.
- **Do:** move `names` and `vclass` into the roster and write them out.
- **Depends on:** local art files to test in full.
- **Done when:** regenerated `pack.json` files keep both fields.

### 12. Add the hidden characters

- **Files:** `art/roster.json` for the triggers, `src/lib/gacha/engine.ts`, `src/components/Bubble.svelte`, `public/packs/`, `docs/characters/DIALOGUE.md`.
- **Depends on:** the finished sprite sheets, which are not in git.
- **Done when:** each trigger has a unit test, hidden characters never appear in normal draws, and the album handles them.

Larger work, such as Desktop D2 and D3, is in [07_ROADMAP.md](docs/agent_handover/07_ROADMAP.md).
