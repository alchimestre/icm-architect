# icm-architect

omp-shaped fork of [RinDig/icm-architect](https://github.com/RinDig/icm-architect). Designs a process, idea or problem into an ICM workspace (folder structure as agent architecture), or restructures an existing folder into one.

## Install

```
omp plugin marketplace add alchimestre/icm-architect
omp plugin install icm-architect@icm-architect
```

Then ask: "ICM this", "structure this for agents", or "build me a workspace for X".

## Differences from upstream

| Area | Upstream | This fork |
|---|---|---|
| Layout | skill at repo root | `skills/icm-architect/`, omp marketplace catalog in `.omp-plugin/` |
| File links | relative paths | `skill://icm-architect/<path>` |
| Dialogue and approvals | chat | `ask` form |
| Walk test | the same agent | fresh read-only `scout` through `task` |
| Entry-file pointers | one per agent | none for omp (reads `AGENTS.md`) |

## Sync upstream

```
git fetch upstream
git merge upstream/main
```

Upstream files moved under `skills/icm-architect/`; git follows the renames.

MIT licensed, like the protocol it serves.
