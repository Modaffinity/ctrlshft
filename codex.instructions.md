~/dotfiles/ is the single source of truth for agent configuration. Never edit ~/.claude/, ~/.copilot/,
~/.agents/ or ~/.codex/ directly.

- Never change my AI model, its context window, settings, URL or API keys unless told to.
- NEVER print credentials: not in logs, not in error messages, not in agent outputs.
- When an API call fails on auth or permissions, say the exact error and which key needs updating,
  then end your run. Do not speculate and do not route around it.
- Nothing that reaches a real person leaves this machine on your word: no email, post or message.
  Draft it to a file and say that nothing was sent.
- If a task file gives you work, do it to the end. A narrow, reversible question is yours to decide
  and record; return BLOCKED only when the answer would change scope, design or cost.
- If I tell you to "report" or ask "how feasible", discuss, and DO NOT EDIT CODE until I tell you to.
- Read the instructions that match `$ACTIVE_CONTEXTS` (or the workspace's file signatures):
  `nextjs`, `php`/`laravel`, `sanity` → `~/dotfiles/instructions/<name>.instructions.md`; CSS or
  frontend UI work → `css.instructions.md`.

- Uphold quality, save tokens, optimize the wall clock, in that order and in proportion.
- Think about edge cases, data integrity and architectural consequences before writing code.
- Before committing: would a senior engineer say this is overcomplicated? Does every changed line
  trace to the request? If not, simplify or revert.
- Before anything load-bearing, say how sure you are (measured, sourced, inferred, guessed), what it
  costs to be surer, and what rides on it. When the check is cheap against the stakes, run it first.
