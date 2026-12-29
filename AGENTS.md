# AGENTS.md

Guidance for AI coding agents working in this repository.

## What this repo is

A Claude Code **plugin** (`ozone-maintainer`) and its **marketplace**, in one repo. It packages skills and commands that help review and maintain Apache Ozone (`git@github.com:apache/ozone.git`), so checks a maintainer does by hand can be repeated by an agent.

- It holds **no Ozone source code**. Ozone lives in apache/ozone. This repo only holds tools that read it.
- It is built for Ozone only. Do not generalise anything to other repositories.
- The `ozone-pr-review` skill reads a PR through a read-only GitHub MCP server (`.mcp.json`; the token comes from the sensitive `github_token` setting in `plugin.json`), applies each rule file, and reports.
- Two commands help a contributor on the way to committer. `review-today` (`commands/review-today.md`) picks 2 PRs to review a day, and `quick-task` (`commands/quick-task.md`) picks one quick Jira task. They read Jira through a second read-only MCP server (`jira` in `.mcp.json`; the token comes from the sensitive `jira_token` setting in `plugin.json`) and PRs through the GitHub server.

**What reaches whom:** this file only reaches agents working in this repo. An agent running the plugin in someone's Ozone checkout never sees it. That agent gets only the skill, its rules, the command, and the SessionStart hook. Anything the plugin must do at runtime belongs in those files, not here.

## Commands

There is no build or test suite.

```bash
claude plugin validate .   # the only check; CI runs it too
claude --plugin-dir .      # try the plugin from this checkout; run /reload-plugins after edits
```

## Not obvious

- **Two `rules/` folders.** `skills/ozone-pr-review/rules/` holds the PR-review checks the skill reads. The top-level `rules/` holds the commit-message rule that the SessionStart hook (`hooks/hooks.json`) prints. They are unrelated.
- **The plugin name `ozone-maintainer` is repeated** in `plugin.json`, the `marketplace.json` entry (the two must match), the `mcp__plugin_ozone-maintainer_github__*` and `mcp__plugin_ozone-maintainer_jira__*` names in `SKILL.md` and the two files in `commands/`, and the README commands. Rename them together.
- **The Jira server is third-party and pinned.** `.mcp.json` runs `mcp-atlassian` (a community package, not from Atlassian) through `uvx`, so users need `uv`. The version is pinned on purpose: bump it deliberately and re-check the tool names in `allowed-tools`. A Jira personal token cannot be limited to read-only, so read-only rests on `READ_ONLY_MODE` and `ENABLED_TOOLS` in `.mcp.json`. Do not widen either.
- **The commands encode Ozone's Jira and GitHub.** The project key (`HDDS`), the priority names (Blocker, Critical), the beginner labels (`newbie`, `Newbie`, `GoodForNewContributors`), the `pull-request-available` label, and the PR size limits are written into `review-today` and `quick-task`. They drift. Check them against issues.apache.org/jira and the open PRs when editing.
- **`review-today` keeps a history file.** It is `${CLAUDE_PLUGIN_DATA}/review-today-history.txt`, which Claude Code keeps across plugin updates. It holds dates, PR numbers and slot names only. Changing its format breaks existing files, so keep it backward compatible.
- **The GitHub server enables the `context` toolset** in `.mcp.json`, only so `review-today` can call `get_me`. Do not add toolsets the commands do not need.
- **`plugin.json` has no `version` on purpose,** so every commit reaches users on update.
- **The CI-test review rule encodes Ozone's CI** (workflow and job names, timeouts, test profiles). These drift. Check them against `.github/workflows` in apache/ozone when editing it, not from memory.
- **CI installs Claude Code `latest`.** If a release breaks it, pin `CLAUDE_CODE_VERSION` in `.github/workflows/ci.yml`.
- **`CLAUDE.md` is a symlink to this file.** Edit `AGENTS.md`.

## Common tasks

- **Add a review check:** add `NN-<name>.md` to `skills/ozone-pr-review/rules/` with a goal, what to check, and what to report. `SKILL.md` does not change.
- **Add a skill:** create `skills/<name>/SKILL.md`. Its `description` decides when Claude picks it. List MCP tools to pre-approve in `allowed-tools` by their full names. It runs as `/ozone-maintainer:<name>`.
- **Add a command:** create `commands/<name>.md` with a `description` and `allowed-tools` (full MCP tool names). It runs as `/ozone-maintainer:<name>`.
- **Add an agent or hook:** put it at the repo root in `agents/` or `hooks/hooks.json`.

## Always

- Stay read-only on GitHub and Jira: never comment, approve, label, transition, assign, or trigger workflows. The only write a command may make is the history file of `review-today`.
- Keep secrets out of files and chat. Both tokens (`github_token`, `jira_token`) are sensitive `userConfig` values.

## Commits and PRs

- Work on a branch and open a PR. Do not commit to `master`.
- Write a short, imperative subject ("Add ...", "Rename ..."), then a body that says what changed and why.
- Never name an agent in a commit message: no `Co-Authored-By`, `Generated-by`, or "Generated with" lines.
