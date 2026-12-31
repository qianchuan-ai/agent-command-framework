# Project constraints (rule-file template)

Paste into `AGENTS.md` / `CLAUDE.md` (CLI, IDE hosts) or into the platform's project rules / custom instructions (web build platforms). Keep it short: these are standing red lines, not a design doc. Per-round locks still go into the round itself — a rule file does not remove the need for them.

```markdown
# Project constraints

## What this project is
<one paragraph: what the product is, who uses it, what the current milestone is>

## Do not change without an explicit instruction
- <file / function / parameter that is already tuned, with its current value>
- <visual element or copy that has been signed off>

## Scope rules
- Only edit files under <path>. Do not create files outside it.
- Do not add dependencies without asking.
- Do not refactor code that the task does not touch.

## How "done" is shown
- Report the build version or timestamp.
- Paste test output, a git diff summary, or screenshots from the requested angles.
- Never report "done" without one of the above.

## Tooling
- Test command: <command>
- Build command: <command>
- Preview URL or run command: <command>
```

## Notes

- A ban has to be checkable. "Don't break things" cannot be enforced; "do not modify files outside `src/scene/`" can.
- Update this file after every incident, not before the first one. Each entry should come from something that actually went wrong.
- For web build platforms without a rule file, keep the same headings in a pinned message and repeat the relevant lines in each round.
