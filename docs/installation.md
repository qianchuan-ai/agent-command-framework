# Installation

This repository is a **skill**: a folder with `SKILL.md` at its root plus supporting files. Installation means placing the whole folder where your agent looks for skills.

## Claude Code

```bash
git clone https://github.com/qianchuan-ai/agent-command-framework.git ~/.claude/skills/agent-command-framework
```

Project-scoped alternative: clone into `.claude/skills/agent-command-framework` inside the repo you are working in.

## Codex

Codex reads skills from its skills directory. Clone the folder there:

```bash
git clone https://github.com/qianchuan-ai/agent-command-framework.git <your codex skills dir>/agent-command-framework
```

If your Codex setup only supports a custom instructions file, copy `SKILL.md` into it and point the agent at `references/casebook.md` when a case matters.

Tested on Codex CLI 0.171.0 (2027-01-01): the skill loads and answers with the five-block template when the prompt names it. Two provider notes from that run: Codex needs an endpoint that speaks the `/v1/responses` API (`wire_api = "responses"`), and it sends a `web_search` tool on every request. If your endpoint rejects that tool (`RESPONSES_FEATURE_NOT_SUPPORTED`), add `web_search = "disabled"` under your `~/.codex/config.toml`.

## Cursor, Qoder and other IDE agents

These agents read project rules rather than a skills folder. Copy the body of `SKILL.md` (below the frontmatter) into the rules file, and keep the `references/` folder inside the project so the rule can tell the agent to open it.

## Claude.ai and other chat apps that accept skill uploads

Upload the folder as a zip when the app supports skill upload. If it only supports project instructions, paste the body of `SKILL.md`.

## WorkBuddy, DeepSeek Harness and other desktop agents

```bash
git clone https://github.com/qianchuan-ai/agent-command-framework.git ~/.workbuddy/skills/agent-command-framework
```

If your version uses a different skills path, put the folder there; the entry file stays `SKILL.md`.

## Web build platforms (Lovable, Bolt.new, v0, Replit Agent, Trae SOLO)

There is no skills directory. Open the platform's project rules or custom instructions and paste the body of `SKILL.md` (everything after the frontmatter). The references cannot be auto-loaded there; when the agent needs a case, paste the relevant one from `references/casebook.md`.

## Verifying the install

1. Start a new session in the host.
2. Ask something that matches the description, for example: "my agent fixed A and broke B, how do I write the next instruction?"
3. The reply should use the vocabulary of the skill (lock-down clause, symptom-only report, regression checklist).
4. If it does not, the skill was not loaded — check the folder name and that `SKILL.md` sits at the folder root.

## Updating

```bash
cd ~/.claude/skills/agent-command-framework && git pull
```

After an update, check `CHANGELOG.md` for changes to the trigger description or the template.
