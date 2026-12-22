---
name: github-qa-loop
description: Test a GitHub issue with Wopee.io and put the verdict back on the issue. Use when asked to test, verify or QA a GitHub issue (for example "test Wopee-io/github-qa-loop#11", "run QA on this issue", "is this issue ready"), or to post Wopee.io results to GitHub.
---

# GitHub QA loop

Takes one GitHub issue with acceptance criteria to a verdict on the same issue: a results comment, labels, a Project status and, for each defect found, one bug sub-issue that lists the criteria it fails, with the run links. A person still decides what happens next.

Needs two MCP servers:

- **GitHub MCP server** (`https://api.githubcopilot.com/mcp/`, token in the `Authorization` header): reads the issue, writes the comment and labels, files the bugs and links them as sub-issues. The Project status needs the `projects` toolset: send the header `X-MCP-Toolsets: default,projects`.
- **Wopee.io MCP server** (`wopee-mcp` 1.46.1 or newer, with write access): stores the tests you write, runs them in a real browser and returns the verdicts with the run links. It does not write to GitHub.

Tool names are as of 22 Dec 2026 (github-mcp-server v2.4.1). GitHub changes them: use the names your own tool list shows.

## Steps

1. **Read the issue.** `issue_read` with `method: get`, `owner`, `repo` and `issue_number`. Take the acceptance criteria and any test data from the body. If it has no acceptance criteria, stop and say so: there is nothing to verify against.
2. **Check the Wopee.io project.** `wopee_setup_check`. The App URL must be the app the issue is about. If it is another app, stop and ask.
3. **Write one test case per acceptance criterion.** `wopee_fetch_analysis_suites`, then `wopee_fetch_artifact` (`USER_STORIES`) for what is there. Look for a user story whose name starts with `GH-<number> ` (so that `GH-1` does not match `GH-12`). If more than one matches, stop and say so. If one matches and its test cases still carry the issue's current criteria and test data, keep it and go to step 4. Otherwise `wopee_update_artifact` with the issue as one user story named `GH-<number> <issue title>` and each criterion as a test case named `GH-<number> AC<n>: <title>`, where the title is 2 to 5 words. The update replaces the whole artifact, so keep every other user story in the content you send. In each test case give the objective (quote the criterion), the preconditions, the steps and the expected result, with the exact values from the issue. Write what the issue asks for, not what the app does today. Do not write a URL into a test case.
4. **Run.** `wopee_dispatch_agent` with the test cases of this issue's user story only, then `wopee_wait_for_execution` with `suiteUuid` set to the `analysisSuiteUuid` the dispatch returned and with its `executedTestCaseUuids`. Call it again with the same input until every run has a verdict. Never report a verdict before the run has one.
5. **Comment.** `issue_read` with `method: get_comments` and look for a comment that contains the marker line `<!-- wopee-results issue=<number> -->`. If there is none, `add_issue_comment`. If there is one, `update_issue_comment` with its `comment_id`: GitHub keeps the edit history. The comment starts with the marker, then one line with the count ("1 of 4 acceptance criteria passed"), where it was tested, then a table with the criterion, the verdict and one sentence on what the agent saw, then the run links (`runUrl`). Do not paste a `screenshotUrl`: it stops working after an hour. Write the comment and the bug text without em dashes or en dashes: use a comma, a colon or a plain hyphen.
6. **Labels.** `issue_read` with `method: get_labels`, then `issue_write` with `method: update` and the full list: every existing label, plus `wopee-passed` (all passed) or `wopee-failed` (anything else), without the other of the two. `issue_write` replaces the whole list.
7. **Project status.** `projects_write` with `method: update_project_item`, the project's `owner` and `project_number`, the issue (`item_owner`, `item_repo`, `issue_number`) and `updated_field: {"name": "Status", "value": "QA passed"}` or `"QA failed"`. If the issue is not on a Project or the option does not exist, leave the status as it is and say so in the comment.
8. **Bugs.** File one bug per defect, not one per failed test case. Group the test cases that did not pass by the defect that explains them (one wrong behaviour of the app, such as an expired code that is accepted, can fail several criteria). For each defect, `issue_write` with `method: create`, the label `bug`, a title that starts with `GH-<number>` and names the defect, and a body with the repro steps, every failed criterion it explains (quoted, with its `AC<n>`), expected versus actual for each, the run links (`runUrl`) and the screenshot references: the failing step each run shows (`failingStep`, `screenshotCaption`). Do not paste a `screenshotUrl`: it stops working after an hour, and the screenshot stays in the run. The same no-dash rule as the comment applies. The response gives the new issue's `id` and its URL (the number is the last part of the URL). Then `sub_issue_write` with `method: add`, the parent's `issue_number` and `sub_issue_id` set to that `id`, not the number. Before step 8, look at the sub-issues of the parent (`issue_read`, `method: get_sub_issues`): a defect that already has a bug there is not filed again. A run flagged by a verdict gate or ended `INCOMPLETE` is not a defect: report it in the comment and file no bug for it.

## Rules

- Do not close the issue or move it to Done. "QA passed" is the furthest this goes unless the user asks.
- A run that ended `INCOMPLETE`, or one a verdict gate flagged, is not a pass. Report it as it is. Do not overrule a flag from your own reading of a screenshot: only the user can, and the comment then names who checked.
- On a rerun, use the test cases of the issue's user story (step 3). Write them again only when the criteria or the test data changed.
- If a bug cannot be filed or linked, say so in the comment and keep the run link. Do not drop the verdict.
- Screenshots stay in the Wopee.io run: nothing on GitHub carries the picture. The comment and the bug are text, and in a public repository that text is public, including the failing step, the screenshot caption and the values the app showed. Use a demo app and synthetic data only.
- Lockdown mode of the GitHub MCP server hides issues and comments written by people without push access in public repositories. If `issue_read` returns an error or an empty comment list for that reason, tell the user and stop.

## Settings

| Variable | For |
| --- | --- |
| `WOPEE_API_KEY`, `WOPEE_PROJECT_UUID` | The Wopee.io project, only if you run the local Wopee.io server (Commander › More › Settings › API Keys). The remote server signs in in the browser |
| `GITHUB_PAT_TOKEN` | A fine-grained token for this repository only: Issues read and write, Projects read and write |

Keep them in a git-ignored `.env`. Never print them.

```text
> Test Wopee-io/github-qa-loop#11 with Wopee.io and post the result on the issue.
```

No Wopee.io project yet? Start at [wopee.io](https://wopee.io).
