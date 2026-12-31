# Compatibility

Status as of 2026-12-31, for version 0.1.0 of this repository (skill 3.0).

Three levels, stated the same way everywhere in this repo:

| Level | Meaning |
| --- | --- |
| **Tested** | Runs and was used in a real multi-round build; records exist |
| **Format-compatible** | Reads the same skill format (a folder with `SKILL.md` plus frontmatter) but has not been re-tested here |
| **Planned** | Planned or assumed, untested |

## Host table

| Host | Level | What was checked | Date |
| --- | --- | --- | --- |
| Conversational web build platform (single project, 13 rounds) | Tested | The full loop — locks, gates, attachments, publish pipeline, status words — on one game build; see `CASE_STUDY.md` | 2026-12-08 |
| Claude Code | Format-compatible | Standard `SKILL.md` + frontmatter layout; not re-tested in this repo after the 3.0 rewrite | — |
| Codex | Format-compatible | Same format; not re-tested in this repo after the 3.0 rewrite | — |
| Cursor / Qoder | Format-compatible (as rules) | Rules-file route: the body of `SKILL.md` pasted into the rules file; casebook read on demand | — |
| WorkBuddy / DeepSeek Harness | Format-compatible | Same `SKILL.md` layout; the original 2.x skill was written for this route | — |

## What "tested on a web build platform" covers, and what it does not

- The loop (reserve, lock, increment, verify, replace) and the eight moves come from that one campaign.
- The pitfall details — attachments silently dropped, status words polluted by static page text, a publish panel stalled while the pipeline had finished — belong to that platform and that date. Re-check before you rely on them elsewhere.
- Pitfall lists for desktop, CLI and IDE hosts in `SKILL.md` come from official guidance and practitioner write-ups, not from our own multi-round builds. Treat them as starting points.

## Re-testing on a new host

If you run this skill on another host for more than two rounds, open an issue with the compatibility template. Record at minimum: host and version, model, what broke, which move was involved, and what the artifact check was.
