# Compatibility

Status as of 2027-01-01, for version 0.2.2 of this repository (skill 3.0).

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
| Codex CLI 0.171.0 | **Tested — loads when named; auto-invocation did not fire** | Skill copied to `~/.codex/skills/agent-command-framework`, model switched to `xing4.1-preview` through an OpenAI-compatible `/v1/responses` endpoint (web search disabled; the endpoint rejected the `web_search` tool). `codex exec --skip-git-repo-check` in a scratch project with only a README: 1 plain prompt answered generically; the same prompt prefixed "请使用 agent-command-framework skill" returned the five-block template, cited cases C01 and C03, and added a time box and a rollback step. See "Codex test notes" below | 2027-01-01 |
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

## Codex test notes (2027-01-01)

Host: Codex CLI 0.171.0 (`codex exec --skip-git-repo-check`, read-only sandbox, approval never). Model: `xing4.1-preview` behind a custom provider (`wire_api = "responses"`). Directory: a scratch project whose only content was a README; the skill sat in `~/.codex/skills/agent-command-framework`.

| # | Prompt | Did the answer use the skill? |
| --- | --- | --- |
| 1 | Tuned parameters reset + an old feature broken, deadline tomorrow, how to write the next instruction | No — generic advice (commit a snapshot, narrow scope, ask for a diff); no five-block template, no case reference |
| 2 | Same prompt prefixed "请使用 agent-command-framework skill" | **Yes** — returned the five-block template (LOCK/TASK/EVIDENCE/ACCEPT/REGRESS), named it as the C01 + C03 combination, added a time box and a rollback/backup step |

What this means in practice:

- On Codex the skill **loads** from the skills directory and changes the answer once invoked, the same way it does on Claude Code.
- The automatic selection did not fire on the one plain prompt tried. Naming the skill in the prompt (`使用 agent-command-framework skill`) worked.
- Codex sends a `web_search` tool on every Responses request. Endpoints that do not support it reject the request with `RESPONSES_FEATURE_NOT_SUPPORTED`; set `web_search = "disabled"` in `~/.codex/config.toml` to get answers. This is a provider limitation, not a skill issue.
- Untested: multi-turn Codex sessions, whether a different provider changes the trigger rate.

## What "tested on a web build platform" covers, and what it does not

- The loop (reserve, lock, increment, verify, replace) and the eight moves come from that one campaign.
- The pitfall details — attachments silently dropped, status words polluted by static page text, a publish panel stalled while the pipeline had finished — belong to that platform and that date. Re-check before you rely on them elsewhere.
- Pitfall lists for desktop, CLI and IDE hosts in `SKILL.md` come from official guidance and practitioner write-ups, not from our own multi-round builds. Treat them as starting points.

## Re-testing on a new host

If you run this skill on another host for more than two rounds, open an issue with the compatibility template. Record at minimum: host and version, model, what broke, which move was involved, and what the artifact check was.
