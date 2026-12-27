# 08 Agent context

What a new agent would otherwise have to learn by asking or by breaking something.

## Vocabulary

| Term | Meaning |
|---|---|
| Pack | One character: a `pack.json` and its assets |
| Draw | Picking a character for a piece of content |
| 换一次, reroll | The one allowed redraw per content |
| 图鉴, album | The collection of characters drawn so far |
| Encore | A repeat bubble or action during long playback |
| Primary | The media the overlay shows and controls |
| Library | Remote characters served from `library/` |
| Petdex | Third-party site of community pets whose format we import |
| HappyDesk | The project's old name, still used in internal identifiers |

## Rules

### Never without the owner's explicit approval

- Push to `main`, or merge anything that touches `library/`, `site/` or the version number.
- Change `library/index.json`. Users receive it automatically.
- Publish a release or upload to a store.
- Add a permission, a network request, analytics or paid randomness.
- Change a decision recorded in `docs/product/DESIGN.md`.
- Delete characters, art files or branches.

### Always

- Keep `happydesk` identifiers: database name, port name, element names, `data-happydesk-*`, test IDs.
- Write interface text in `zh.ts`, `en.ts` and `ja.ts` together. Then consider rerunning `scripts/subset-font.py`; a missing glyph falls back to another font.
- Edit character lines in `docs/characters/lines/*.md`, then run `python3 scripts/lines2json.py`. New lines need the owner's review.
- Keep `PRIVACY.md` and `site/privacy.html` true.
- When you change engine wiring in `background.ts`, check `desktop/ui/core.ts`.
- When you change the Rust contract, change `docs/development/DESKTOP.md` section 4 first.
- Validate anything read from the network or from stored packs. Older stored packs may lack newer fields.

## Conventions seen in the code

- TypeScript, two-space indent, single quotes, semicolons, lines up to about 140 characters. No linter or formatter is configured for TypeScript; match the file around you.
- `rustfmt.toml` applies to Rust, and `cargo fmt --check` passed.
- Comments are in English and explain why. Interface source strings and most documents are in Chinese.
- Core classes take their dependencies as arguments (`GachaEngine`, `Tagger`, `AutoMatcher`), so tests need no browser.
- Tests sit beside the code. Behaviour users can see also gets an end-to-end test.
- Extension code uses the `@/` alias for `src/`. Shared code that runs in both hosts imports storage from `#imports`.
- Commit titles are short English sentences describing the result, for example "Lines: say something specific only when the model is sure".
- Work happens on a topic branch and is merged by pull request.

## Traps

| Trap | Detail |
|---|---|
| Service worker restarts | Memory is lost at any time. Persist state, and expect ports to reconnect |
| Locked character | Stops tagging as well as draws, so lines about the content also stop |
| Test build | `.output-e2e` has broader permissions. Never zip or upload it |
| `npm run e2e` rebuilds first | `npx playwright test` alone uses the last build and can test old code |
| Host page CSP | Third-party images must go through the canvas path |
| Shadow DOM | Overlay styles cannot come from the page, and key events are isolated from it |
| `src/` changes | They also change the desktop app. Run `npm run desktop:check` |
| Two classifier versions | The public Hugging Face model is not the one shipped here |
| `art/` looks empty | The large media files are ignored by git and exist only on the owner's machine |
| `NO_ACTIVATE` | If clicks or seeking fail on Windows, `DESKTOP.md` section 6 suggests testing with it set to `false` |

## Assumptions made in this package

- The code at `5854018` is what the project intends to keep. Uncommitted work elsewhere is UNKNOWN.
- Dates come from commit and workflow timestamps.
- Statements about training and research come from project notes unless marked as measured in the audit.
- Nothing was checked against the store listings, live media sites, live AI providers or a Windows machine.

## Finishing a piece of work

1. `npm run check`, plus `npm run desktop:check` if `src/`, `public/` or `desktop/` changed, plus `npm run e2e` if behaviour changed.
2. Update [CURRENT_STATE.md](../../CURRENT_STATE.md) with what changed and which checks you actually ran.
3. Update [NEXT_ACTIONS.md](../../NEXT_ACTIONS.md).
4. Correct any handover page your change made wrong.
5. Open a pull request. Say what you did not test.
