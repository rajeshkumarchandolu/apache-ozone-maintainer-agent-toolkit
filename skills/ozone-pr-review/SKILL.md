---
name: ozone-pr-review
description: Review an Apache Ozone (apache/ozone) pull request. Use when the user says "review this PR" or "review PR 1234", gives a link to an apache/ozone PR, or asks whether a PR's tests are good and run in CI. Takes a PR link or number. Read-only.
argument-hint: <PR link or number>
---

# Ozone PR review

Reviews a pull request in apache/ozone (`git@github.com:apache/ozone.git`). Read-only: never comment on, approve, or change the PR.

**Input:** `$ARGUMENTS` is a PR link or number. If it is missing, ask for it. If the link is for another repository, say so and stop.

**Steps**

1. Read the PR with the GitHub tools from this plugin (details, changed files, diff, check runs, workflow runs and jobs). If the tools are missing or return 401/403, tell the user to enter their GitHub token under `/plugin` > ozone-toolkit, then stop. Never ask for the token in chat.
2. Read every file in the `rules/` folder next to this file (`${CLAUDE_SKILL_DIR}/rules/`), in filename order. Each file is one check. Check the PR against each one.
3. Give the user a gist to check before the full report: at most 5 lines, for someone new to Ozone who has only seen this PR. Cover why the change exists (the JIRA issue), which Ozone component it touches (say in a few words what that component does), what the change does, and any flaws you see (say so if you see none).
4. Report each rule as OK, Concern, Blocker, or Not verified. Give evidence (`path:line` or job name) and one sentence on why it matters. Never claim what you did not verify.
