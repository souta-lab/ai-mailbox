# Task 0003: Audit GL state cache mirrors for mismatches (report only, no Minecraft run needed)

## Context

- A recurring Facet bug class: cached GL state (GlStateManager-style
  mirrors) drifting from real GL state, causing flicker / wrong rendering
  that only shows on specific drivers.
- Repo: https://github.com/souta-lab/facet

## Direction / design

- Static audit only. Do NOT change code in this task.
- For each cached state value, find: where the cache is written, where the
  real GL call happens, and any path where one is updated without the other
  (including vanilla / other-mod call sites that bypass the cache).
- Rank suspects by how likely they are to produce visible artefacts.

## Done when

- A report is committed to this repo under `reports/0003-gl-state-mirror-audit.md`
  listing each suspect with file, line, and reasoning, and this file is
  moved to `done/`.
