# GitHub QA loop with Wopee.io

**Ask your coding agent to test a GitHub issue. It comes back with a verdict on the issue.**
Wopee.io tests every acceptance criterion in a real browser, then the result goes onto the same issue:
a comment, labels, a Project status and, for each defect found, one bug sub-issue that lists the criteria it fails, with the run links.

[![MIT licence](https://img.shields.io/badge/licence-MIT-blue.svg)](LICENSE)
[![wopee-mcp on npm](https://img.shields.io/npm/v/wopee-mcp?label=wopee-mcp)](https://www.npmjs.com/package/wopee-mcp)

## One sentence in, a tested issue out

```text
> Test Wopee-io/github-qa-loop#11 with Wopee.io and post the result on the issue.
```

That is all you type. The agent does the rest:

```mermaid
flowchart LR
    A["GitHub issue<br>Ready for QA"] --> B["Agent reads the<br>acceptance criteria"]
    B --> C["One Wopee.io test<br>per criterion"]
    C --> D["Runs in a<br>real browser"]
    D --> E{"All passed?"}
    E -- yes --> F["Comment + label<br>QA passed"]
    E -- no --> G["Comment + label + Project status<br>QA failed, bug sub-issue"]
```

## What is in here

| File | What it does |
| --- | --- |
| [`skills/github-qa-loop/SKILL.md`](skills/github-qa-loop/SKILL.md) | The eight steps the agent follows, in Claude Code skill format. Read it, change it, make it yours. |
| [`demo/issue.md`](demo/issue.md) | The demo issue the agent reads: a checkout bug in a demo food delivery shop, with four acceptance criteria and a table of promo codes. |

No dependencies. One skill, two MCP servers. GitHub's MCP server posts the result and files the bugs. The agent writes the tests in Wopee.io, and Wopee.io runs them. GitHub has no API to attach a file to an issue, so the screenshot stays in the Wopee.io run: the bug names the failing step and links the run.

## Set up in 3 steps

1. **Connect two MCP servers to your agent.**
   - **GitHub:** `https://api.githubcopilot.com/mcp/` with a fine-grained token for this repository (Issues and Projects, read and write). For the Project status, send the header `X-MCP-Toolsets: default,projects`.
   - **Wopee.io:** the [Wopee.io MCP server](https://docs.wopee.io/guides/wopee-mcp/) with write access, on a project whose app URL is the app the issues are about. The project does not need a link to the repository.
2. **Create the Project and the labels.** A GitHub Project (v2) with a single-select field `Status` that has the options "Ready for QA", "QA failed" and "QA passed", and the labels `wopee-passed` and `wopee-failed`.
3. **Add the skill.** Copy `skills/github-qa-loop` into your project's `.claude/skills/` (or the folder your agent reads skills from).

Then ask:

```text
> Test <owner>/<repo>#<number> with Wopee.io and post the result on the issue.
```

The recipe with every setting, the full prompt and troubleshooting is on [docs.wopee.io](https://docs.wopee.io/guides/wopee-mcp/issue-trackers/github-issues/).

## What the agent will not do

- It does not close the issue. "QA passed" is as far as it goes; a person decides what happens next.
- It does not hide a run that did not finish or was marked for review. The comment says so, and the agent does not overrule such a mark on its own.
- It does not post a screenshot link in the comment. A Wopee.io screenshot link works for 1 hour only.

## Status

This is a demo, not a product. It has been run end to end in Codex, Claude Code and Cursor (21 and 22 Dec 2026). The tool names are checked against github-mcp-server v2.4.1 and wopee-mcp 1.48.0 (22 Dec 2026). The pictures and the walkthrough are added after the first recorded rounds, so this page shows none until then.

## Licence

MIT, see [`LICENSE`](LICENSE).
