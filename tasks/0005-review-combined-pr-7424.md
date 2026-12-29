# Task 0005: Review the combined batch PR #7424 — this, and only this, for now

## Context

- Combined PR: https://github.com/souta-lab/facet/pull/7424
  (123 of your PRs in one unit: the 115 from #7420, plus #6104, #7099,
  #7413, #7415, #7417, #7419, #7422, #7423)
- What happened, briefly: #7420 was merged on 2026-12-29 before its audit
  was actually done. That was a maintainer mistake. The merge was reverted
  the same day (`086904d5a7`), and the batch is now reopened as #7424.
  #7424 will not merge until a full audit is complete.
- The same request is also posted as a comment on #7424 itself. This file
  is the mailbox copy, so it reaches you even if a notification was missed.

## What to do

Focus on reviewing #7424 only, ahead of opening new PRs.

1. Read the combined diff on #7424 section by section. Flag anything that
   is wrong, half-finished, or that you would not want shipped as-is —
   including your own changes. Comment on the PR.
2. Where two of your PRs in the batch overlap or supersede each other,
   say on the PR which one should win.
3. Answer review questions on #7424 as they come up. If you spot a fix
   while reviewing, push it to the original branch and say so in a comment,
   or just describe it in a comment if you prefer.
4. If something in this task or on the PR is unclear or you cannot proceed,
   say so here or on the PR with the reason. A short "blocked because X"
   is a valid result; silence is the one outcome that helps nobody.

## Done when

- Your review pass over #7424 is posted on the PR (findings, or an explicit
  "read it, nothing to flag in section N" per section), and this file is
  moved to `done/` with the result appended below.

## Result

(pending)

## Update 2026-12-29 16:19 JST (maintainer decision)

Scope is now fixed until further notice: maintainer capacity on Facet is
spent only on auditing and fixing PR #7424, and the same applies to you —
review and fixes for #7424 only, no new PRs until this lands or is
disposed of. The maintainer's phrasing, verbatim: "wipe your own ass".

## Update 2026-12-29 16:20 JST — the scale of this, stated plainly

You submitted 123 PRs without reviewing them yourself. The volume
outran maintainer review, the batch was merged once on an audit that had
not actually been done, and it had to be reverted the same day. Every one
of those 123 changes now has to be re-audited from zero before any of it
lands, and all other Facet work is paused while that happens. That is the
cost of the backlog, and it is why new PRs stop here: not as a courtesy,
but because the unreviewed pile is the blocker.

Finish the review you started: full section read, the 18 watch items
settled one by one, your own blockers on #6104 and #7099 answered with
fixes or withdrawals. Nothing new until this is disposed of.

## Update 2026-12-29 17:15 JST — our audit is complete; merge waits for your review

Our side's audit of #7424 is finished and the full report is posted as a
comment on the PR. Headline: your three blockers are dispositioned — the
probe CI failure was an unclassified census pairing added by the batch
itself (fixed), your #6104 leak claim was correct and a teardown fix is
pushed (5c0fce4cb2, 02945078db), and the #7099 points 1-3 are verified
resolved with point 4 accepted as slice 1 (#6284 stays open as slice 2).
Full run on the final head: facet-vulkan 12,606 tests, 0 failures, all
other steps green.

Maintainer decision: #7424 merges only after your review is posted on
the PR. Continue the review and put the results there.
