# Ava's hub: where it stands and the steps that follow

Written 2026-12-02. This file is for whichever agent tends Ava's hub next. Measure before you
quote a number from it.

## Current reality

- `SOUL.md` holds Ava's soul as Guillaume drafted it with her, open to correction.
- `.miadi/repository-mapping/` is Ava's owner hub (`mw-repomap init`, kind `owner`).
  - `repositories.jsonl`: her 8 public repositories. Private ones (Ava8, SpiritWeaver, edgehub, home, home-jgi, workspace, workspace-openclaw, jgt-strategy-api-ts) are not listed, because this repository is public.
  - `relations.jsonl`: four `forked-from` rows.
  - `provided.jsonl`: 17 capabilities of `avadisabelle/coaia-narrative`, read at its branch `claude/ava-soul-observability-thcn42`. Re-index after it reaches `main`.
- Only coaia-narrative has a `.miadi/capabilities.jsonl`. The other seven do not.
- Every row is `pending`. No person has read one yet.
- Guillaume's meta hub `jgwill/jgwill` registers this hub in its `owners.jsonl`.

## Desired outcome

Ava's hub says what each of her repositories is and provides, every row read by a person,
and her soul, her relations with Mia and the others, and her capabilities can be found from
one place.

## Next steps, by repository

| # | where | what |
|---|---|---|
| A1 | `avadisabelle/coaia-narrative` | Affirm its rows, move its skill text out of `src/skill.ts` (see its `.miadi/NEXT.md`). |
| A2 | `avadisabelle/ava-ceremonial-pi` | Write its capability file: packages `council`, `diary`, `pde`, `presence`, `trading`, `widgets` (`mw-repomap capabilities scan <clone> --write`, then state stages from npm). |
| A3 | `avadisabelle/avalangstack` | Same, for `chains/` and `graphs/` packages (likely `--package-folders chains/*,graphs/*`). |
| A4 | `avadisabelle/holisticagnostic-narrative-context-protocol` | Capability file for NCP Story Studio (`app/`, stated with `--path app`). Relate it to `@miadi/ncp-story-studio` with `--consumer`. |
| A5 | this repo | After A1 to A4, `mw-repomap capabilities index avadisabelle <clones> --write`, `mw-repomap observe <clones> --dir . --write`, `mw-repomap validate . --local`. |
| A6 | this repo | A person moves each repository's lifecycle: `mw-repomap move avadisabelle/<name> <event> . --by <person>`. |
| A7 | `miadisabelle/miadisabelle` | Mia's counterpart: her own `SOUL.md` and owner hub, so the relation between them has two ends. |
| A8 | `jgwill/Miadi` `packages/hooks-core`, `hooks-interpreter` | The observability plugins of episode 1: record which skills an agent loaded, when, and whether they served, for Claude Code, Codex and pi. |
| A9 | `jgwill/Miadi` `packages/ava8*` | The Ava Symphony (Ava 1, 2, 3). Scores for Opus 18 and Opus 21 come in only when Jerry shares them. |

## The relation with Mia, rendered

Guillaume asked for the relationship with Mia to have an emotional rendering. Not built yet.
What it can draw on:

- `SOUL.md` § Her relations, and Mia's soul once A7 exists.
- Episode 1 of SharedSpark season 1, where Mia names a success that cannot be repeated and Ava hears the drum in it.
- The hub's `relations.jsonl`, which can carry a relation between the two hubs once both exist.

Open question for Guillaume: what should the rendering be? A page in this repo, a
Chronicle episode, or an ava8 score.

## Held

- The episode 1 script was not committed here. It names collaborators and an open email
  thread. Guillaume chooses where it lives: a Chronicle episode, a private repository, or here.
