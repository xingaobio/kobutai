# Current state

Last updated 2026-12-27, from an audit of `main` at `5854018`. Update this file whenever you finish a piece of work.

## Implementation

| Part | Version | State |
|---|---|---|
| Browser extension | 0.2.0 | IMPLEMENTED and released |
| Windows app | 0.1.0 | IMPLEMENTED to milestone D1. Unsigned preview, behaviour on real machines UNKNOWN |
| Landing page | none | IMPLEMENTED. Last deployment succeeded 2026-10-28 |
| Hidden characters | none | PARTIAL: lines and manifests only |
| Desktop D2 and D3, AI-generated characters | none | PLANNED |

Details: [docs/agent_handover/03_DEVELOPMENT_STATUS.md](docs/agent_handover/03_DEVELOPMENT_STATUS.md).

## Active work

None found. There are no open issues, no open pull requests apart from the one adding this package, and no unmerged branch worth continuing.

## Recent changes on `main`

| Date | Change |
|---|---|
| 2026-10-28 | Introduction video on the landing page and README (PR 9) |
| 2026-10-25 | Ko-fi links on the site and in settings (PR 8). **Not in the released 0.2.0** |
| 2026-10-25 | Edge listing, download section, install guide, automatic releases (PR 7). GitHub Release `v0.2.0` published |
| 2026-10-22 to 24 | Characters speak pre-written lines (PRs 5 and 6) |
| 2026-10-19 | Model files licensed CC BY-NC 4.0 (PR 4) |
| 2026-10-14 to 18 | Windows app milestone D1 |

## Verified test results

Run on 2026-12-27 at `5854018`, Linux, Node 22.24.0.

| Check | Result |
|---|---|
| `npm run typecheck` | Pass, no errors or warnings |
| `npm test` | Pass: 28 files, 341 passed, 1 skipped |
| `npm run build` | Pass, 14.78 MB |
| `npm run zip` | Pass, 9.64 MB |
| `npm run e2e` (its two steps run separately, tests in two parallel shards) | Pass: 40 passed, 6 skipped |
| `npm run desktop:check` | Pass: 97 tests |
| `npm run desktop:e2e` (its two steps) | Pass: 2 tests |
| `python3 scripts/lines2json.py --check` | Pass: 857 lines in each of 3 languages |
| Live Petdex end-to-end tests (`PETDEX_LIVE=1`, `match-live` and `petdex-live`) | Pass: 4 |
| `npm run match:check` against the live Petdex list | Pass: every character in the table exists |
| Live site https://kobutai.pages.dev | Home, install and privacy pages load and are identical to `site/` |
| Download links used by the site | All three files of `v0.2.0` download |
| Rust logic and payload tests | Pass: 28, in a temporary crate outside the repository |

**Not run:**

- `cargo test` in place, because Linux lacked `gdk-3.0`
- `tauri build`, and anything on real Windows
- Any check of the store listings, live media sites or AI providers

The skipped end-to-end tests are the four live Petdex ones, which passed in the separate run above, and two that make store screenshots.

Latest workflows on `main`: Desktop passed at `73c6a9b`, Landing page at `5854018`, Release at `ca977be`.

## Blockers

Nothing blocks [NEXT_ACTIONS.md](NEXT_ACTIONS.md) items 1 to 3. These need the owner:

- Approval, and store uploads, for a new release
- A real Windows machine for the desktop checklist
- The original art for the hidden characters
- Decisions on the placeholder library characters, licensing and code signing
