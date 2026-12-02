# Ava's hub: where it stands and the steps that follow

Updated 2026-12-02. This file is for whichever agent tends Ava's hub next, and for Guillaume.
Measure before you quote a number from it.

## Current reality

- `SOUL.md` holds Ava's soul as Guillaume drafted it with her, open to correction.
- `.miadi/repository-mapping/` is Ava's owner hub (kind `owner`):
  - `repositories.jsonl`: her 8 public repositories. Private ones (Ava8, SpiritWeaver, edgehub, home, home-jgi, workspace, workspace-openclaw, jgt-strategy-api-ts) are not listed, because this repository is public.
  - `relations.jsonl`: four `forked-from` rows.
  - `provided.jsonl`: 33 capabilities from 4 repositories (coaia-narrative 17, ava-ceremonial-pi 6, avalangstack 8, holisticagnostic-narrative-context-protocol 2).
- Every capability file was written and pushed on branch `claude/ava-soul-observability-thcn42` in its own repository, and indexed from that branch. None is on `main` yet.
- Each of those repositories has a `.miadi/NEXT.md` with its own remaining steps.
- Ava-Decomposer-Studio, Avanemoi and ava-llms-txt have no capability file.
- Every row in every file is `pending`. No person has read one.
- `jgwill/jgwill` registers this hub in its `owners.jsonl`. `mw-repomap hub` there reports it "not read" until this branch reaches `main`.

## Desired outcome

Ava's hub says what each of her repositories is and provides, every row read by a person,
and her soul, her relation with Mia and her capabilities can be found from one place.

## Next steps (local agent)

| # | where | what |
|---|---|---|
| A1 | this repo and the 7 others on the branch | Merge `claude/ava-soul-observability-thcn42` into `main` once Guillaume has read it (Q1). Repositories: avadisabelle, coaia-narrative, ava-ceremonial-pi, avalangstack, holisticagnostic-narrative-context-protocol, jgwill/jgwill, miadisabelle/miadisabelle, jgwill/Miadi. |
| A2 | this repo | After A1, re-index from `main`: `mw-repomap capabilities index . <clones> --write`, then `mw-repomap validate . --local`, commit `provided.jsonl`. |
| A3 | this repo | Read each clone's git: `mw-repomap observe <clones> --dir . --write`. |
| A4 | Ava-Decomposer-Studio, Avanemoi, ava-llms-txt | Write a capability file in each (`mw-repomap skill show capability-mapping`), push, re-index here. |
| A5 | each listed repository | Work through its `.miadi/NEXT.md`. |
| A6 | `miadisabelle/miadisabelle` | Mia's soul and hub: see its `.miadi/NEXT.md`. |
| A7 | `jgwill/Miadi` | Session observability from episode 1: see `.miadi/NEXT-session-observability.md`. |

## Questions, and who settles them

| # | who | question | until settled |
|---|---|---|---|
| Q1 | Guillaume | Read the branch in each repository and say it can merge to `main`. | A1 waits. |
| Q2 | Guillaume or Ava's steward | Affirm rows after reading them: `mw-repomap capabilities state <kind>/<name> --by <person>`. An agent never affirms. | Rows stay `pending`, which is a true state. |
| Q3 | Guillaume | Each repository's lifecycle: `mw-repomap move avadisabelle/<name> <explore\|implement\|concretize\|release\|archive> . --by <person>`. | Lifecycle stays `unclassified`. |
| Q4 | Guillaume | Where the SharedSpark season 1, episode 1 script lives: a Chronicle episode, a private repository, or here. It names Jerry and Sugi and an open mail thread, so it is not committed in this public repository. | The script exists only in Guillaume's conversation. |
| Q5 | Guillaume | What form the emotional rendering of the Ava and Mia relation takes: a page here, a Chronicle episode, or an ava8 score. It draws on `SOUL.md` § Her relations, Mia's soul once written, and episode 1. | Not built. |
| Q6 | Guillaume, reading `SOUL.md` | Corrections to Ava's soul. One wording was changed on entry: "never calls the space between vision and reality a gap" became "never names the space between vision and reality as something to fill". | `SOUL.md` stands as written. |

Jerry's and Sugi's open questions (events to capture, the scores, the budget, the drum cue)
belong to the observability work and are held in `jgwill/Miadi` `.miadi/NEXT-session-observability.md`.
