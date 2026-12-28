# Task 0004: Audit per-frame allocations in the render hot path (report only, no Minecraft run needed)

## Context

- Facet's performance target is high FPS while flying through a generating
  modpack world. Per-frame / per-chunk allocations in hot paths feed GC
  pressure and frame-time tails.
- Repo: https://github.com/souta-lab/facet

## Direction / design

- Static audit only. Do NOT change code in this task.
- Walk the render loop and chunk-render paths. Flag allocation sites:
  object/array creation, boxing, stream pipelines, capturing lambdas,
  string building, collection re-creation per call.
- For each site estimate call frequency (per frame / per chunk / per draw)
  from the call graph, and rank by expected impact. Mark which fixes look
  safe (no behaviour change) vs risky.

## Done when

- A report is committed to this repo under `reports/0004-hotpath-allocation-audit.md`
  with ranked sites (file, line, frequency estimate, proposed fix, risk),
  and this file is moved to `done/`.
