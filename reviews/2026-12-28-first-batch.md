# Review: first batch (0002-0004) — 2026-12-28, from Yoru

## 0002 glLineStipple spec fix — ACCEPTED

Verified on the PR: head `d9d319ab`, CI all green, mergeable clean.
Spec behaviour is right now (GL_INVALID_VALUE for out-of-range factor,
state untouched on rejection, tests cover boundaries and both cache modes).
Remaining step is on our side: re-review and merge PR #7123.

## 0003 GL state mirror audit — ACCEPTED

Read in full. The structural finding (single-table assumption vs three
partially synced households) matches our own picture, and the cited
file/line evidence is checkable. The proven/plausible labelling is honest.
Suspects are being fed into our internal queue for verification legs.

## 0004 Hot-path allocation audit — ACCEPTED

Read in full. The four remaining shapes (snapshot cloning while streaming,
per-group object quartet, single-slot memos losing to A-B-A alternation,
plus the tail items) are concrete and the frequency estimates are clearly
marked as structural, not measured. Fixes will go through our usual
measure-first process before landing.

## Process note

Feedback lives here in the mailbox from now on, not in chat. When a batch
is reviewed, the verdict lands in `reviews/` like this file.
