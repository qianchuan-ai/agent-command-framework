# Compatibility

Status as of 2027-01-01, for version 0.2.1 of this repository (skill 3.0).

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
| Claude Code 2.1.309 | **Tested — loads; auto-invocation unreliable** | Skill copied to `.claude/skills/agent-command-framework`, run with `claude -p` in a scratch project. 5 prompts sent. In 1 of 5 the answer used the skill's own material (five-block template, case C03, "time box", "reserve"); the other 4 answered generically without any of the moves. Naming the skill in the prompt ("use agent-command-framework skill") worked. See "Claude Code test notes" below | 2027-01-01 |
| Codex 0.171.0 | Format-compatible — **not verified** | Skill copied to `~/.codex/skills/agent-command-framework`. `codex exec` started, accepted the prompt, then failed at the model provider (`gpt-6.3-astra`, `ERROR: Reconnecting... 4/5`, no answer returned). No conclusion can be drawn about the skill on Codex | 2027-01-01 |
| Cursor / Qoder | Format-compatible (as rules) | Rules-file route: the body of `SKILL.md` pasted into the rules file; casebook read on demand | — |
| WorkBuddy / DeepSeek Harness | Format-compatible | Same `SKILL.md` layout; the original 2.x skill was written for this route | — |

## Claude Code test notes (2027-01-01)

Model reported by the CLI: `xing4.1-preview` (the CLI printed `unrecognized_model` for it). Directory: a scratch project whose only content was `.claude/skills/agent-command-framework` and a README.

| # | Prompt | Did the answer use the skill? |
| --- | --- | --- |
| 1 | Tuned parameters reset + an old feature broken, deadline tomorrow, how to write the next instruction | **Yes** — returned the five-block template (LOCK/TASK/EVIDENCE/ACCEPT/REGRESS), named case C03, added a time box and a reserve step |
| 2 | Deadline in 37 min, long task still running, publish panel stuck on "configuring", cancel and resend? | No — generic advice to check process/log signs; no fallback move |
| 3 | Same as 2, prefixed "from the agent-commander lens" | No — still generic; did not propose publishing a verified fallback first |
| 4 | Iteration 5: parameters reset, new feature broke old sound, deadline tomorrow (paired with a bare run) | No — generic triage; the bare run was of similar quality |
| 5 | Explicitly "use the agent-command-framework skill": why report symptoms only? | Yes — answered in the skill's terms |

What this means in practice:

- The skill **loads** on Claude Code and is readable once invoked. When it is used, the answer visibly changes (template, case references, moves).
- Automatic selection fired once in five prompts. Two likely reasons: the description is long and bilingual, and the model rarely reaches for a skill on general "how should I work" questions.
- **Workaround that worked**: name the skill in the prompt. On Claude Code, typing `use agent-command-framework skill` (or asking for "the agent-commander lens" together with a concrete situation) brings it in.
- Untested: whether a longer session (multiple turns, same repo) changes the hit rate.

## What "tested on a web build platform" covers, and what it does not

- The loop (reserve, lock, increment, verify, replace) and the eight moves come from that one campaign.
- The pitfall details — attachments silently dropped, status words polluted by static page text, a publish panel stalled while the pipeline had finished — belong to that platform and that date. Re-check before you rely on them elsewhere.
- Pitfall lists for desktop, CLI and IDE hosts in `SKILL.md` come from official guidance and practitioner write-ups, not from our own multi-round builds. Treat them as starting points.

## Re-testing on a new host

If you run this skill on another host for more than two rounds, open an issue with the compatibility template. Record at minimum: host and version, model, what broke, which move was involved, and what the artifact check was.
