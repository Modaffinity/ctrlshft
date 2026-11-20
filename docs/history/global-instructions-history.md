# global.instructions.md — the stories behind its rules

Moved out of the always-loaded file on 2026-11-20 (the plan-skill pod's rules cut, E-22 and E-23).
The rules themselves stay in `global.instructions.md`.

## Why the email rule is stated twice (`<outbound-email>`)

⚠️ **This block is here, in the always-loaded file, because the detailed workflow lives in
`instructions/_local/email-approval.instructions.md` — which is gitignored and therefore does NOT
exist on every machine.** It was also registered *task-triggered* until 2026-09-17, meaning a
session read it only if that session judged the task to match: the judgement corrupted by skipping
the rule was the same judgement deciding whether to read it. Both halves of that are fixed; this
paragraph records why the rule is stated twice and is not duplication to tidy away.

## How skill loading became mechanical (`<skill-context>`)

This rule became partly MECHANICAL on 2026-08-18, and that changes what it is asking of you. ~/dotfiles/skills/ is now a dormant LIBRARY — nothing scans it. ~/.claude/skills holds only the always-on core (ask-codex, atomic-commits, code-review, pr-preflight, review-pr-copilot, plan-archive, plus the superpowers plugin), and a CortexOS pod declares what else it loads in its own pod/skills.txt, materialised as links at session start. So "do not load skills irrelevant to this workspace" is now largely enforced by what is discoverable rather than by your judgement: in a pod, what you can see IS the declared set. The rule still binds where discovery cannot help — a non-pod project gets the core and the built-ins, and picking the wrong one of those is still your call. If a skill you expect is absent in a pod, it was not declared; say so rather than working around it, and the fix is a line in that pod's pod/skills.txt, never a hand-edit of .claude/skills/ (which is generated and rewritten).
