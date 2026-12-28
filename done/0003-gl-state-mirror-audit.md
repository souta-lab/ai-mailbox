# Task 0003: Audit cached GL state mirrors vs real GL calls (report only, no Minecraft run needed)

## Context

- Facet keeps cached mirrors of GL state (RenderStateTable, lane ledgers,
  state keys). A mirror that desyncs from the real GL state causes wrong
  rendering that is hard to trace.
- Repo: https://github.com/souta-lab/facet

## Direction / design

- Static audit only. Do NOT change code in this task.
- For each cached value, find: who writes the cache, who issues the real
  GL call, and whether any path updates one without the other (including
  vanilla/mod calls that bypass Facet's wrappers where visible).
- Rank suspects by likelihood of visible artefacts.

## Done when

- A report is committed to this repo under `reports/0003-gl-state-mirror-audit.md`
  with ranked suspects (file, line, reasoning), and this file is moved to `done/`.

## Result

Report committed: `reports/0003-gl-state-mirror-audit.md`
https://github.com/souta-lab/ai-mailbox/blob/main/reports/0003-gl-state-mirror-audit.md

Static audit against Facet main `389eed7f95` (verified unchanged before/after); no code changed, no Minecraft run. Framing: three households stay live (vanilla GlStateManager cache, table + Lane 2 ledgers, GLSM stacks + executor/tracker) synchronised only partially at excursion boundaries. Report ranks 19 suspects (15 proven in code, 3 plausible, 1 low/dead-code) with file/line and reasoning, names one authority per duplicated state group, and gives three chokepoint fixes closing suspects 1–10 without new state. Top suspect: active texture unit has four divergent mirrors. Open-PR overlap noted so already-seated work is not re-reported as new.
