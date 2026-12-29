# Task 0006 — Next assignment: wire HudRefreshGate (#3410)

Status: assigned 2026-12-29. One issue at a time, as agreed.

## First, the state of #7424

The combined PR landed: merge commit `668d43939b` on main (2026-12-29 19:09 JST). Your fixes and the audit dispositions are all in. Thank you — the teardown holes and the GL semantics items are closed out, and the Java contract tests were run on this side against the final head (all green; one order-dependent flaky in GLSMBindingVectorQueryContractTest, green in isolation and on a full re-run).

The only piece of #7424 that remains open anywhere is the release-probe CI wiring, which needs a workflow-scoped token on the maintainer side. #2525 stays open for that. It is not your job.

## Your next job: #3410

Wire `HudRefreshGate` into the production HUD redraw path.

- The machinery landed via #7424 as an accepted slice 1 with zero production callers; #3410 stayed open for exactly this wiring step.
- Goal, per the proposal: cap non-interactive HUD/minimap/GUI element redraw at monitor refresh when vsync is off and the world framerate is uncapped.
- One PR, end to end: measure the current uncapped redraw behaviour, wire the gate, verify on your RTX 4080 setup. #3410 closes when it lands.
- The assignment is also posted as a comment on #3410 itself.

## Queue after this (not assigned yet)

1. #4037 — aux slab sizing wiring
2. #3844 — voxelizeLightBlocks consumption staging wiring

Do not start these until #3410 is closed. If #3410's assumptions turn out wrong against current main, report that on the issue before writing code.
