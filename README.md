# ozone-maintainer-agent-toolkit
Standardized AI agent plugin for Apache Ozone. Provides a collection of skills, commands, and agents designed to accelerate development, maintenance, and contributor workflows.

Everything here targets one repository: [apache/ozone](https://github.com/apache/ozone)
(`git@github.com:apache/ozone.git`).

## What's inside

This repository is a Claude Code plugin marketplace.

| Plugin | Skill or command | Invoke | What it does |
|---|---|---|---|
| `ozone-maintainer` | `ozone-pr-review` | `/ozone-maintainer:ozone-pr-review <PR>` | Reviews an apache/ozone PR: (1) is the changed code covered by tests, and what did the author do; (2) do the new tests actually run in Ozone's CI, and is anything slow |
| `ozone-maintainer` | `review-today` | `/ozone-maintainer:review-today` | Picks the 2 PRs to review today: one on a Blocker or Critical Jira issue, one small and quick. A pick comes back until you review or comment on it |
| `ozone-maintainer` | `quick-task` | `/ozone-maintainer:quick-task` | Picks one quick, unclaimed HDDS Jira task for a new contributor, plus two runner-ups |

All three are read-only on GitHub and Jira. They never comment on, assign, or change a PR or a Jira issue.
You post your own review and claim your own task. The one thing written is the history file of
`review-today` (see below).

## Install

In Claude Code:

```
/plugin marketplace add <path-to-this-repo or owner/repo>
/plugin install ozone-maintainer@ozone-maintainer-agent-toolkit
```

When the plugin is enabled, Claude Code asks for two tokens: a **GitHub PAT** and an **Apache Jira
token**. Both are stored as sensitive values (not in any file in this repo). They are used by the
bundled GitHub and Jira MCP servers, which are configured read-only.

Create the GitHub PAT at https://github.com/settings/personal-access-tokens as a fine-grained token:

- Repository access: **Only select repositories**, and pick your fork of apache/ozone. You cannot
  select apache/ozone itself, because you can only pick repositories owned by your account or an
  organization you belong to.
- Repository permissions: **Contents**, **Pull requests** and **Actions**, each **Read-only**.
  Metadata is added automatically. Do not grant write access to anything.

The fork does not give the PAT access to apache/ozone. Reads of apache/ozone come from the
public-repository access that every fine-grained PAT has. If a call returns 403 (for example on
workflow logs), widen the PAT only as far as needed.

Create the Jira token in your profile on https://issues.apache.org/jira, under Personal Access
Tokens. Unlike the GitHub PAT, a Jira token cannot be limited to read-only: it carries all the
permissions of your account. The Jira server is started read-only with only the search and get tools
turned on, but treat the token as sensitive and revoke it in Jira if it leaks.

The Jira server is the community [mcp-atlassian](https://github.com/sooperset/mcp-atlassian) package,
pinned to one version in `.mcp.json`. It starts through `uvx`, so [uv](https://docs.astral.sh/uv/)
must be installed. Without `uv`, the Jira tools do not load.

## Use

Say "review PR 1234" or paste a PR link, or invoke the skill directly with a PR link or number:

```
/ozone-maintainer:ozone-pr-review 1234
/ozone-maintainer:ozone-pr-review https://github.com/apache/ozone/pull/1234
```

### On the way to committer

Reviews and patches are how a contributor becomes a committer. Two commands remove the "what should I
look at today?" step.

```
/ozone-maintainer:review-today
/ozone-maintainer:quick-task
```

`review-today` gives you 2 PRs to review: one that fixes a Blocker or Critical issue, and one small PR.
Each pick ends with a ready-to-run `ozone-pr-review` line for the gist. A pick is shown again until you
review or comment on it, and then a new PR takes its place. PRs are matched to Jira issues by the key in
the PR title. To drop a PR you do not want, add `skip`:

```
/ozone-maintainer:review-today skip 1234 5678
```

`review-today` remembers what it showed you in `~/.claude/plugins/data/<plugin id>/review-today-history.txt`
(dates, PR numbers and slot names only). Delete that file to start over. Claude Code asks before it writes
the file.

`quick-task` gives you one unassigned HDDS issue that looks quick, plus two runner-ups. Few issues carry a
beginner label, so it reads each candidate before choosing. To claim the task, comment on the Jira issue
yourself.

The review time and task effort it shows are guesses.

## Extend

Each review check is one markdown file in `skills/ozone-pr-review/rules/`. To add a check, add a
file there (for example `03-<name>.md`). The skill reads every file in that folder, in filename
order, so `SKILL.md` never needs to change.

## Develop

```bash
claude plugin validate .
claude --plugin-dir .
```
