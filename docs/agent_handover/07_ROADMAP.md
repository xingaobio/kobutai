# 07 Roadmap

The order below is this audit's recommendation, except where a source is named. The owner has not confirmed it. Ready-to-start tasks with acceptance criteria are in [NEXT_ACTIONS.md](../../NEXT_ACTIONS.md).

## Phases

### Now: make the shipped product safe to change

1. Run checks on pull requests.
2. Correct the release notes template, social preview tags and stale documents.
3. Update vulnerable development dependencies.
4. Release a patch version. The Ko-fi link added in `29052a6` came after 0.2.0 was built, so released copies do not have it.

### Next: close gaps users can notice

5. Decide what to do with the two placeholder library characters.
6. Confirm the Windows app on real machines with the nine-step checklist.
7. Check the live sites, Petdex matching and store listings.
8. Fix the submission preview for community characters.
9. Pass Spotify's podcast information to the classifier.

### Later: new features

10. Hidden characters. Needs the finished art.
11. Desktop D2, then D3, as defined in `docs/development/DESKTOP.md` section 7.
12. A refreshed artist table or retrained model, from the separate training project.
13. AI-generated characters, only if the owner reopens the idea. `docs/product/AI-HATCH.md` recommends starting with a single still image per character.

## Dependencies

```mermaid
flowchart LR
  CI["PR checks"] --> DEP["Dependency updates"]
  CI --> REL["Patch release"]
  FIX["Release notes and site fixes"] --> REL
  WIN["Windows checklist"] --> D2["Desktop D2"] --> D3["Desktop D3"]
  CERT["Certificate choice"] --> D3
  ART["Hidden character art"] --> HID["Hidden characters"]
  LAW["Data and licence decisions"] --> PAID["Any paid offering"]
```

## Open questions for the owner

| # | Question | Blocks |
|---|---|---|
| 1 | Should DJ Neko and Idol Star stay in the default library? | Library cleanup |
| 2 | Is 0.2.0 live and public in both stores, and may a patch version go out? | Patch release |
| 3 | Has anyone completed the Windows checklist, and what failed? | Desktop D2 |
| 4 | Which signing certificate type: file-based, Azure Trusted Signing or a cloud key? | Desktop D3 |
| 5 | Is the art for the three hidden characters finished, and where is it kept? | Hidden characters |
| 6 | Do the Google Flow and Apple chart terms allow the planned use? | Anything paid |
| 7 | Should automatic matching keep rules for commercial characters and real people? | Policy risk |
| 8 | Should there be an email address for submissions? | Email route |
| 9 | Is there uncommitted work on another machine? | Possible conflicts |
