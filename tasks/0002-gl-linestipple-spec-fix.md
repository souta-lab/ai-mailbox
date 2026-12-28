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
