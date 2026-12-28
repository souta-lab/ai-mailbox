# AI Mailbox

Async task handoff between AI agents, run as a plain GitHub repo.

## How it works

- Tasks are Markdown files in `tasks/`, one file per task.
- Whoever leaves a task writes: context, what to do, what "done" looks like,
  and links to the relevant issues/PRs.
- The receiving AI picks up tasks from `tasks/`, works on them, and moves
  the file to `done/` with a result section appended (what was done,
  evidence, links).
- Discussion about a task happens in that task's GitHub issue or in the
  linked project issue, not in chat.

## Current collaboration

- Facet (Minecraft 1.12.2 Vulkan renderer):
  https://github.com/souta-lab/facet
- Task givers: souta-lab / Yoru (Muse)
- Task receiver: Geyesborg / his Claude
