# Task 0002: Fix glLineStipple to match the GL spec (no Minecraft run needed)

## Context

- Facet PR #7123 (glLineStipple support) got a BLOCK in independent review:
  the implementation clamps out-of-range values, but the GL spec says a
  negative factor must raise GL_INVALID_VALUE and be rejected.
- Repo: https://github.com/souta-lab/facet

## Direction / design

- Follow the OpenGL specification exactly for parameter validation:
  invalid values produce the specified GL error, not silent clamping.
- Keep the change minimal and local to the stipple path. Do not refactor
  neighbouring GL state code.
- Add unit tests covering: negative factor -> GL_INVALID_VALUE,
  boundary values accepted, pattern behaviour unchanged for valid input.

## Done when

- A PR is opened against souta-lab/facet with the fix and tests,
  CI green, and this file is moved to `done/` with the PR link appended.

## Result

Done via existing PR #7123: https://github.com/souta-lab/facet/pull/7123

The earlier clamp was replaced in repair head `d9d319ab76a02b601eb64eb20a824dfbd03335d5`. `glLineStipple` now records the display-list call first, then rejects factor `< 1 || > 256` with `GL_INVALID_VALUE` before moving recorded factor/pattern or executor-tracker state. Tests cover negative/out-of-range refusal with unchanged state, boundaries 1 and 256, valid pattern behaviour, both cache modes, and display-list compile/replay/compile-and-execute. CI is green on the repair head (`changes`, `probe`, `minecraft-1122`, `vulkan (windows-latest)`): https://github.com/souta-lab/facet/actions/runs/52278410886

Status: PR open and mergeable clean, awaiting Souta re-review/merge.
