---
description: Pick the 2 apache/ozone PRs to review today, one on a Blocker or Critical Jira issue and one small and quick, to build a review track record. Shows a pick again until you review or comment on it. Read-only on GitHub and Jira.
argument-hint: "[skip <PR numbers>]"
allowed-tools:
  - mcp__plugin_ozone-maintainer_github__get_me
  - mcp__plugin_ozone-maintainer_github__list_pull_requests
  - mcp__plugin_ozone-maintainer_github__search_pull_requests
  - mcp__plugin_ozone-maintainer_github__pull_request_read
  - mcp__plugin_ozone-maintainer_jira__jira_search
---

# Review today

Picks the PRs in apache/ozone (`git@github.com:apache/ozone.git`) that the user should review today, so they can build a review track record. There are two slots:

- **High priority:** a PR that fixes a Blocker or Critical Jira issue.
- **Quick:** a small PR that can be reviewed in a few minutes.

Read-only on GitHub and Jira: never comment on, approve, or change a PR or an issue. The user posts their own review. The only thing this command writes is its history file.

**Input:** `$ARGUMENTS` is empty, or `skip` followed by PR numbers.

**History file:** `${CLAUDE_PLUGIN_DATA}/review-today-history.txt`. One line per event, separated by tabs: the date (`YYYY-MM-DD`), the PR number, and `high-priority`, `quick`, or `skipped`.

**Steps**

1. **History.** Read the history file. If it does not exist, the history is empty. If `$ARGUMENTS` starts with `skip`, note the PR numbers after it. They are saved as `skipped` in step 8, and are never picked or shown again.
2. **Who the user is.** Call `get_me` for their GitHub login. If the tool is missing, ask the user for their GitHub username. It is not a secret.
3. **What the user has acted on.** Call `search_pull_requests` twice: `repo:apache/ozone is:pr is:open reviewed-by:<login>` and `repo:apache/ozone is:pr is:open commenter:<login>`. Together these are "acted on". Being mentioned does not count. If the tool is missing, say so, and check the reviews and comments of each PR you are about to pick instead.
4. **Open PRs.** Call `list_pull_requests` for `apache/ozone`: state open, sorted by `updated`, descending, 100 per page. Read pages until the list ends. Stop at 5 pages with a warning.
5. **Show pending picks again first.** A PR in the history (`high-priority` or `quick`, not `skipped`) is pending when it is still in the open list, is not a draft, is not by the user, and is not in "acted on". Show each pending PR again in its original slot, marked "picked on <date>, no review or comment from you yet". If a PR from the history is no longer open, name it in one line ("No longer open: #123") and move on. A PR the user has acted on is finished, so do not show it.
6. **Fill each free slot with a new PR.** If both slots are pending, pick nothing new. A new PR must come from step 4 and must not be a draft, must be based on `master`, must not be by a bot (`user.type` is `Bot`) or by the user, must not have the `stale` label, must have been updated in the last 14 days, and must not be anywhere in the history, in "acted on", or in the skip list. Find the Jira key in the PR title with the pattern `HDDS[- ]?\d+` and write it as `HDDS-<number>`.
   - **High priority.** Call `jira_search` with exactly `project = HDDS AND resolution = Unresolved AND priority in (Blocker, Critical)`. Never build JQL from user text. Ask only for the summary and priority, and fetch every page. Take the candidates whose key is in the result, and call `pull_request_read` for at most 15 of them (details and reviews). A PR is eligible when it has no approval, no standing change request, at most 1 review, a mergeable state that is not `dirty` (conflict), and at most 1500 changed lines (additions plus deletions). Order by Blocker before Critical, then fewest reviews, then most recently updated, and take the first. If none is eligible, say so, and take instead the other candidate with the most changed lines that passes the same size, review, and conflict limits (look up at most 10). Label that pick "fallback: no eligible Blocker or Critical PR".
   - **Quick.** From the remaining candidates, newest update first, call `pull_request_read` for details in batches of 8. Make at most 24 lookups in the whole run. Take the first PR with at most 150 changed lines, at most 5 changed files, no review comments yet, and a mergeable state that is not `dirty`. Then check its file list for a changed `.java` file. If the details have no line counts, add them up from the file list. When there is a choice, prefer a component label that differs from the High priority pick.
7. **Report.** For each pick give: the slot, whether it is new or shown again, the Jira key with its priority and summary (if it has one), the link `https://github.com/apache/ozone/pull/<number>`, the title, the author, changed lines and files, the component labels, one line on why it was chosen (state only facts you checked, such as "no review yet" or "author active 2 days ago"), a rough review time, and the line `/ozone-maintainer:ozone-pr-review <number>`. Rough review time is a guess: about 15 minutes up to 100 changed lines, 45 up to 300, 90 up to 700, more beyond. Say it is a guess. If a slot could not be filled, say so and why.
8. **Save.** After the report, record only new picks (today's date, the PR number, the slot) and `skipped` numbers. Read the history file, add the lines, and write the whole file back to the same path with the Write tool. Do not write when there is nothing to record. If the write is declined or fails, say the history was not saved and the same PRs may come up again.

**If something fails**

- If the GitHub or Jira tools are missing, or return 401 or 403, tell the user to enter the matching token under `/plugin` > ozone-maintainer, then stop. Never ask for a token in chat.
- The Jira server starts through `uvx`. If the Jira tools are missing even though the token is set, say that `uv` may not be installed. Do not install anything.
- If a lookup fails for one PR, leave it out and say so. Never guess.
