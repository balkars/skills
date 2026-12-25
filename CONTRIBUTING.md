# Contributing

## Report a wrong connection

Open an issue with a link to the repo, the two names, and what the line should be. If the repo is private, a small example that shows the same mistake is enough. Please don't paste private code or secrets.

## Add a skill

1. Make a folder `skills/<name>/` with a `SKILL.md`. The `name` at the top of the file must match the folder.
2. Add a row to the table in `AGENTS.md`, and an entry in `.claude-plugin/marketplace.json`.
3. Check it: `pip install skills-ref`, then `agentskills validate skills/<name>`.
