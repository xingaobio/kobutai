# 03 Development status

As of commit `5854018`, audited 2026-12-27. Labels are defined in [00_START_HERE.md](00_START_HERE.md#status-labels-used-in-this-package).

## Completed: IMPLEMENTED

| Feature | Evidence |
|---|---|
| Overlay: drag, resize, position per site, hidden in fullscreen | `src/components/Overlay.svelte`, `tests/e2e/overlay.spec.ts` |
| Media control across tabs and frames | `src/lib/hub.ts`, `src/lib/registry.ts`, their tests |
| Adapters for YouTube, YouTube Music, Bilibili, Spotify; generic path elsewhere | `src/lib/media/adapters/`. Tested with fixtures, not the live sites |
| Draws, one reroll, lock, album, delete and restore | `src/lib/gacha/`, `tests/e2e/gacha.spec.ts` |
| On-device classifier | `src/lib/tagging/model/`, exact match with 559 reference outputs |
| Optional user AI with keys, sign-in or custom endpoint | `src/lib/llm/`, `tests/e2e/models.spec.ts`. No live provider was contacted in the audit |
| Remote library, offline copy, 12-hour sync | `src/lib/librarySync.ts`, `tests/e2e/library.spec.ts` |
| Petdex search and import, local sheet import | `src/lib/petdex.ts`, `src/lib/importer.ts`. The live tests were not run |
| Automatic character matching, off by default | `src/lib/match/`. 73 rules, 162 characters. Live check not run |
| Emoji, kaomoji, encores, character lines | `src/components/Bubble.svelte`, `src/lib/dialogue/`, `src/lib/emoji/` |
| Picture-in-picture window, popup, options page | `tests/e2e/pip.spec.ts`, `popup.spec.ts` |
| Chinese, English and Japanese interface | `src/lib/i18n/`, `tests/e2e/i18n-share.spec.ts` |
| Character sharing: zip and pre-filled issue | `src/lib/share/`. The email route is off because `SUBMIT_EMAIL` is empty |
| Windows app, milestone D1 | `desktop/`. Rust logic tests and front-end tests pass; CI builds installers |
| Landing page, install guide, privacy page | `site/` |
| Automatic releases | `.github/workflows/release.yml`; `v0.2.0` has four assets |

## Partial

| Item | What exists | What is missing |
|---|---|---|
| Hidden characters Tsukishiro (late night), Nova (third repeat), Meimei (ten pokes) | Lines in all languages, `art/packs/*/pack.json`, triggers described in `art/roster.json` | Sprite sheets in git, and any trigger code |
| Code signing | A placeholder step in `desktop.yml` that only prints a warning | A certificate choice and the signing command |
| Spotify podcast detection | The classifier accepts `platformCategory` (`classifier.ts:38`) | No adapter supplies it |
| Community characters | Issue form, export, `scripts/add-character.mjs` | No submission has been accepted yet; `library/` holds two samples |
| Email submissions | Code path in `src/lib/share/submit.ts` | An address |

## Planned, no code

- **Desktop D2**: settings window, hide or change volume per app, AI, remote library, album art.
- **Desktop D3**: signed installers and automatic updates.
- **AI-generated characters**: `docs/product/AI-HATCH.md`. Deferred on cost.
- **Mac version**: mentioned only as a later possibility.
- **Local opt-in log of played titles** for a better test set: an idea from training notes, not agreed.

## Unknown

- Results of the nine-step Windows checklist in `docs/development/DESKTOP.md` section 6.
- Which version and visibility each store currently serves. Repository links point to both listings.
- Whether the live website and its download links work today. The audit environment could not reach the site.
- Whether live-site selectors still match YouTube, YouTube Music, Bilibili and Spotify.
- Whether `match/table.ts` still matches the live Petdex list.
- Whether any owner machine holds uncommitted work. Original art certainly exists only there.

## Known issues

### Bugs and defects

| # | Issue | Where | Confidence |
|---|---|---|---|
| 1 | The Chinese release notes join a URL to the next sentence (`?lang=zh安装包还没有签名`), so the link will probably break in the **next** release. The published v0.2.0 notes are not affected: they have different wording without this link | `.github/workflows/release.yml`, last line of the notes | High, read in the source |
| 2 | `og:image` and other social tags use a relative URL. Many sites need an absolute one, so previews may have no image | `site/index.html:11` | Medium, not tested live |
| 3 | Moderators are told to preview a submission by importing `pack.json`, but the importer reads only `pet.json`. The submitted name, author and tags are ignored (the character is named after the image file), and a sheet that is not on the Petdex grid is refused | `src/lib/importer.ts:49-62`, `docs/characters/COMMUNITY-CHARACTERS.md:21` | High, read in the source |
| 4 | Regenerating a built-in character with `video2pack.py` and copying the result into `public/packs/` would drop `names` (all twelve) and `tags.vclass` (Popo, Tingting), which were added by hand in `public/packs/` | `scripts/video2pack.py`, `art/roster.json` | High, by comparing files |
| 5 | A video switched inside a single-page site may be tagged with the previous duration | `docs/development/CLASSIFIER.md`, known limits | Documented, rare |

### Limits

- Two old placeholder characters in `library/` (DJ Neko, Idol Star) reach every user and do not match the current art style.
- YouTube live detection relies on an infinite duration and has not been confirmed on the live site.
- The desktop app covers the primary monitor only, does not hide for fullscreen video, and has no settings. Its talk rate is fixed at the default.
- The artist table ages: new artists are guessed from the title alone.
- The default library is hosted on `raw.githubusercontent.com`, which may be unreachable for users in mainland China.

### Technical debt

- No workflow checks pull requests, and `main` is unprotected. The end-to-end tests run only by hand.
- `desktop/ui/core.ts` repeats the wiring of `background.ts`.
- `npm audit` reports 11 advisories. With development packages left out, only `ws` remains; details are in [05_ENVIRONMENT.md](05_ENVIRONMENT.md#dependency-advisories).
- Several scripts need local art, fonts or network, so they cannot be fully reproduced from a clone.

### Policy risks to settle before earning money

These come from the pre-submission list in `docs/marketing/store/listing.md`, which is still unticked:

- Apple chart data was used in training, and its terms have not been checked.
- The model licence is non-commercial (CC BY-NC 4.0).
- The Google Flow plan used for the art must allow this use.
- The matching table includes commercial characters and real people.
- Neither `PRIVACY.md` nor `site/privacy.html` mentions the Windows app.

## Documents that disagree with the code

This audit was asked not to change these files, so they are listed, not fixed.

| Document | Says | Reality |
|---|---|---|
| `docs/product/GOAL.md` | Tracks progress; ends at M3 on 2026-10-03 | The classifier, lines, desktop app and releases came later |
| `docs/development/DESKTOP.md`, line 3 | D1 is in development | D1 is merged and publicly downloadable |
| `docs/development/DESKTOP.md`, section 7 | Website download belongs to D3 | Already live for the unsigned preview |
| `site/README.md` | Paste the store URL before launch | `STORE_URL` is set at `site/index.html:528` |
| `site/README.md` | `pages.yml` publishes to GitHub Pages | It deploys to Cloudflare Pages |
| `docs/marketing/store/listing.md` | Checklist before the first submission, all unticked | The site and release notes already link to a store listing |
| `docs/product/DESIGN.md`, section 7 | Asset licences are in `assets/LICENSE` | No such file. Licences sit beside each asset and in `pack.json` |
| `docs/product/DESIGN.md`, section 9 | When to open the repository is undecided | It is public |
| `docs/product/DESIGN.md` section 5, `DEVELOPMENT.md` | The options tab is called AI 模型 | The Chinese interface says AI 识别 (`src/lib/i18n/zh.ts:66`) |
| `docs/product/DESIGN.md`, section 5 | Two steps are both numbered 3 | Numbering slip only |
| `docs/development/CLASSIFIER.md` | Dropping Apple data costs about 2.5 points of genre accuracy | The project's later training notes report about 5 points overall, 84.9% to 79.9% |

## Branches and history

- 48 commits from 2026-10-02 to 2026-10-28. PRs 1, 2 and 4 to 9 are merged.
- PR 3 (`copilot/fix-failing-github-actions-job`) was closed unmerged. Commit `53b9dc7` on `main` fixes the same problem another way, so its branch is obsolete.
- Every other remote branch is fully merged. None was deleted during the audit.
