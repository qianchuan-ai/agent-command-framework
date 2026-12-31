# Security

This repository contains documentation and a skill: Markdown files, examples and templates. It ships no executable code, no scripts and no dependencies.

## What can still go wrong

- **Prompt content from untrusted places.** If you add a case or an example from someone else's conversation, remove API keys, tokens, account names, private URLs and personal data first. The skill's own rule applies to this repository: strip the sensitive details, or do not publish.
- **Agents following instructions inside data.** A skill is loaded into your agent's context. Treat pull requests to `SKILL.md` the way you would treat a dependency change: read the diff.

## Reporting

If you find a credential or private information committed here, open a private security advisory on this repository (Security → Report a vulnerability) rather than a public issue. We will remove it and rewrite history if needed.

Do not include working secrets in issues, cases or pull requests.
