---
description: "Session handoff protocol — cross-conversation persistence, context transfer, and session continuity."
---
<!-- handoff.instructions.md — Always loaded via CLAUDE.base.md @-reference.
     Defines the standard handoff protocol for cross-conversation persistence. -->

# Handoff Protocol

When I say "wrap up", "hand off" or "fresh context", or when your own output degrades: stop, commit
what is done, and output a handoff block — the plan's path, the files changed this session, what is
done and what remains, and one ready-to-paste line that starts the next conversation.

**Where the remaining work is written.** It is always written down before you stop. In a project
with a `plans/` folder, write it into `plans/<plan>/` (its plan or state file) and point at that;
elsewhere, write `working/<topic>-plan.md` and delete it when the work is complete.

When context is high, say so and hand off; do not wait to be asked.
