# small-spec

Records an agreed change as one short spec and a task list, for people on a small plan. If the work is
cut off, a new session reads those two files and goes on from there.

It only keeps the record. To settle what you want first, use
[`grill-change`](../grill-change/) or tell the agent yourself. How the code gets written is up to you.

It uses [OpenSpec](https://github.com/Fission-AI/OpenSpec)'s format and command line with fewer steps.
There is no proposal or design to write and read again, no subagents, and closing a change is one
command.

## Install

Copy this folder into your harness's skills folder, `.claude/skills/` in Claude Code. You need Node.
There is nothing to set up in the project.

## Use

1. Once you and the agent agree on a change, ask it to record it with small-spec. If something was
   never settled, it leaves it out and tells you.
2. While the work goes on, the agent checks the boxes in `tasks.md`.
3. If the session is cut, say "resume <change>" in a new one. `openspec list` shows how far each
   change got, without using the model.
4. When you like the result, ask the agent to push it to the main branch or to open the pull request.
   It closes the change by itself and updates the project's specs.
5. What you still have to check by hand does not hold the change back. This shows it:
   `grep -rF -- "- [ ]" openspec/changes/archive`

## Spend less

- Stay in the same session for a small change. A new one has to read the project again.
- Start a new session when the conversation is long, or after hitting your limit. The spec and the
  task list are all it needs.
- Do not ask for subagents. Each one reads the project again from zero.

## Credit

The spec format and the `openspec` command are from [OpenSpec](https://github.com/Fission-AI/OpenSpec)
by Fission AI. [minimalist](https://github.com/intent-driven-dev/openspec-schemas) and
[tinychange](https://github.com/speclib/openspec-tinychange-schema) reduced a change to a spec and a
task list before, as OpenSpec schemas.
