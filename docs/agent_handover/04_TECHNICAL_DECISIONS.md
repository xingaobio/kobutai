# 04 Technical decisions

Sources are given so you can check each one. "Agreed" means recorded as confirmed by the owner in [DESIGN.md](../product/DESIGN.md), which says changes to it need the owner's confirmation.

## Product

| Decision | Reason | Source |
|---|---|---|
| Draws are uniform. No rarity and nothing paid | Agreed product principle | `docs/product/DESIGN.md` section 5, `src/lib/gacha/pool.ts` |
| No accounts, backend or analytics | Privacy is a selling point; no running cost | `PRIVACY.md` |
| Show the character only while media is audible, plus 5 minutes | Stays out of the way | `src/lib/ui/presence.ts` |
| The on-page control bar stays plain; only our own pages use the sticker-notebook style | It covers other people's sites | `docs/product/DESIGN.md`, last section |
| Chinese, English and Japanese always ship together | Main audiences; missing keys fail the type check | `src/lib/i18n/core.ts` |

## Recognition

| Decision | Reason | Source |
|---|---|---|
| Embedded classifier is the default | Works offline, with no key and no data leaving the device | `docs/development/CLASSIFIER.md` |
| Ask the user's AI only below 0.9 confidence | About a third of titles; gives nearly all the gain of asking every time | `src/lib/tagging/model/local.ts:12-16` |
| Users bring their own AI; no shared key or proxy | Anything shipped in an extension can be extracted | `docs/product/DESIGN.md` section 5 |
| Keyword rules stay as a fallback for a failed model load | A broken file should not stop draws | `src/lib/tagging/tagger.ts` |
| Automatic title-to-character matching is off by default | It downloads third-party art that may contain commercial IP or real people | `src/lib/match/table.ts`, `docs/development/SOURCES.md` |

## Characters and lines

| Decision | Reason | Source |
|---|---|---|
| Every line is written and reviewed by a person. AI returns only a mood tag | No unpredictable output | `docs/characters/DIALOGUE.md` section 1 |
| Say nothing specific when the model is unsure | Wrong mood lines on real titles fell from 43 of 332 to 6 of 222 | `src/lib/tagging/model/local.test.ts` |
| Only built-in characters talk | Avoids putting words in other people's characters | `docs/characters/DIALOGUE.md` |
| Petdex art is never bundled | Copyright; users fetch it themselves | `docs/product/DESIGN.md` section 4 |
| Sprite sheets and transparent video behind a `Renderer` interface | Leaves room for other formats without Live2D now | `src/lib/render/renderer.ts` |

## Engineering

| Decision | Reason | Source |
|---|---|---|
| Keep internal `happydesk` names | Renaming the database loses installed users' characters | `docs/development/DEVELOPMENT.md`, top note |
| Reuse `src/` through Vite aliases; no monorepo | Zero risk to the extension. Revisit for a Mac version | `docs/development/DESKTOP.md` section 2 |
| Tauri 2 rather than a bundled browser | Small installer and memory use, reuses the Svelte code | same |
| Read Windows media sessions, not audio | One interface for all apps, no recording, no permission | same |
| One overlay window over the work area, with click-through switched by cursor polling (33 ms) | A click-through page gets no mouse events, so the system layer must decide | same |
| `WS_EX_NOACTIVATE` on the overlay | Clicking the character must not take typing focus | `desktop/src-tauri/src/overlay.rs` |
| Canvas for non-packaged art, CSS for packaged art | Page CSP blocks external images | `src/lib/render/renderer.ts` |
| Album in local storage, not sync | Sync allows 8 KB per item, about 160 characters | `docs/product/DESIGN.md` section 6 |
| AI library bundled into `background.js` | A classic service worker cannot use dynamic `import()` | same, section 5 |

## Rejected or deferred

| Approach | Outcome | Why |
|---|---|---|
| Claude Pro or Max subscription sign-in | Rejected | Provider terms, as recorded in `DESIGN.md`. Claude works through an API key |
| Amazon Bedrock and Google Vertex | Not offered | Need local credential files a browser cannot read |
| AI writing dialogue | Rejected | See the first row under Characters |
| Live2D | Not now | Renderer interface left open |
| AI-generated characters | Deferred | Cost. Design kept in `docs/product/AI-HATCH.md` |
| Splitting out `packages/core` | Deferred | See the engineering table |
| Training a larger classifier, or distilling from an LLM | Tried and dropped | No accuracy gain. Comes from training notes outside this repository, so not verifiable here |

## Constraints to respect

- **Licences.** Code is MIT. Built-in characters are "All rights reserved". Model files are CC BY-NC 4.0 (`public/model/LICENSE.md`). Emoji are CC BY 4.0. Fonts are SIL OFL 1.1. Community characters are CC BY 4.0.
- **Minimal permissions.** A new permission triggers store review and a prompt for users.
- **Manifest V3.** The service worker can stop at any time. State that matters must be in `chrome.storage.session` or local storage.
- **The contract in `DESKTOP.md` section 4** binds the Rust and TypeScript sides.
