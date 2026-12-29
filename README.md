# ozone-maintainer-agent-toolkit
Standardized AI agent plugin for Apache Ozone. Provides a collection of skills, commands, and agents designed to accelerate development, maintenance, and contributor workflows.

Everything here targets one repository: [apache/ozone](https://github.com/apache/ozone)
(`git@github.com:apache/ozone.git`). See [AGENTS.md](AGENTS.md).

## What's inside

This repository is a Claude Code plugin marketplace.

| Plugin | Skill | Invoke | What it does |
|---|---|---|---|
| `ozone-maintainer` | `ozone-pr-review` | `/ozone-maintainer:ozone-pr-review <PR>` | Reviews an apache/ozone PR: (1) is the changed code covered by tests, and what did the author do; (2) do the new tests actually run in Ozone's CI, and is anything slow |

The review is read-only. It never comments on or changes the PR.

## Install

In Claude Code:

```
/plugin marketplace add <path-to-this-repo or owner/repo>
/plugin install ozone-maintainer@ozone-maintainer-agent-toolkit
```

When the plugin is enabled, Claude Code asks for a **GitHub token**. It is stored as a sensitive
value (not in any file in this repo) and is used by the bundled GitHub MCP server, which is
configured read-only.

Create the token at https://github.com/settings/personal-access-tokens. Start with read-only access
to public repositories. If a call returns 403 (for example on workflow logs), widen the token only as
far as needed.

## Use

Say "review PR 1234" or paste a PR link, or invoke the skill directly with a PR link or number:

```
/ozone-maintainer:ozone-pr-review 1234
/ozone-maintainer:ozone-pr-review https://github.com/apache/ozone/pull/1234
```

## Extend

Each review check is one markdown file in `skills/ozone-pr-review/rules/`. To add a check, add a
file there (for example `03-<name>.md`). The skill reads every file in that folder, in filename
order, so `SKILL.md` never needs to change.

## Develop

```bash
claude plugin validate .
claude --plugin-dir .
```
