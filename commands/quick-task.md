---
description: Pick one quick, unclaimed apache/ozone Jira task (HDDS) for a new contributor to take, plus two runner-ups. Read-only.
allowed-tools:
  - mcp__plugin_ozone-maintainer_jira__jira_search
  - mcp__plugin_ozone-maintainer_jira__jira_get_issue
  - mcp__plugin_ozone-maintainer_github__list_pull_requests
---

# Quick task

Picks one quick Jira task in Apache Ozone (project `HDDS`) that a new contributor could take, plus two runner-ups. Read-only: never comment on, assign, or edit a Jira issue. The user claims the task themselves.

Takes no arguments.

**Steps**

1. **Candidates.** Call `jira_search` with exactly this JQL, and never build JQL from user text:

   `project = HDDS AND resolution = Unresolved AND assignee is EMPTY AND status = Open AND issuetype in (Bug, Improvement, Task, Test, Sub-task) AND priority not in (Blocker, Critical) AND (labels is EMPTY OR labels != pull-request-available) AND (created >= -365d OR updated >= -90d) ORDER BY updated DESC`

   Ask for the summary, priority, issue type, components, labels, created and updated dates, and the comment count. Run it a second time with `AND labels in (newbie, Newbie, "newbie++", GoodForNewContributors)` added before `ORDER BY`. Issues from the second run come first. Very few issues carry these labels, so most candidates come from the first run.
2. **Drop work that is taken.** Call `list_pull_requests` for `apache/ozone`: state open, 100 per page, up to 5 pages. Drop any issue whose key (pattern `HDDS[- ]?\d+`) appears in the title of an open PR.
3. **Read the best 8.** Take the beginner-labelled issues first. Then rank the rest: type (Sub-task or Test, then Improvement, then small Bug), created in the last 12 months before older, and at most 3 comments. Call `jira_get_issue` for each, and read the description and the recent comments. Reject an issue when:
   - someone has said they are working on it or will take it
   - it needs a design decision, or the discussion has not settled
   - it changes a protocol, proto, RPC, or upgrade behaviour
   - it needs a real cluster or a performance rig
   - it is an umbrella for other issues
   - the description is missing or too vague to start from

   If the comments are not returned, say that the check for a claim is not verified.
4. **Report.** Give one **Pick**, then **Also good** with two runner-ups. For each: the Jira key as a link (`https://issues.apache.org/jira/browse/HDDS-<number>`), the summary, type, priority, component, created and updated dates, one or two lines on why it is quick, a first step (what to read or whom to ask), and a rough effort. Say the effort is a guess.
5. **Close with:** to claim the task, comment on the Jira issue yourself. This command never writes to Jira.

**If something fails**

- If the Jira tools are missing, or return 401 or 403, tell the user to enter their Jira token under `/plugin` > ozone-maintainer, then stop. Never ask for a token in chat.
- The Jira server starts through `uvx`. If the Jira tools are missing even though the token is set, say that `uv` may not be installed. Do not install anything.
- If no issue passes step 3, say so plainly.
