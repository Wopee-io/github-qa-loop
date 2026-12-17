<h1 align="center">GitHub QA loop with Wopee.io</h1>

<p align="center">
  <b>Ask your coding agent to test a GitHub issue. It comes back with a verdict on the issue.</b><br>
  Wopee.io tests every acceptance criterion in a real browser, then the result goes onto the same issue:<br>
  a comment, labels, a Project status and a bug sub-issue with the screenshot for every criterion that failed.
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/licence-MIT-blue.svg" alt="MIT licence"></a>
  <a href="https://www.npmjs.com/package/wopee-mcp"><img src="https://img.shields.io/npm/v/wopee-mcp?label=wopee-mcp" alt="wopee-mcp on npm"></a>
</p>

## One sentence in, a tested issue out

```text
> Test Wopee-io/github-qa-loop#12 with Wopee.io and post the result on the issue.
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

No dependencies. One skill, two MCP servers. GitHub has no API to attach a file to an issue, so the screenshot reaches GitHub through the bug that Wopee.io files for a failed criterion (`wopee_create_github_issue`), not through the results comment.

## Set up in 3 steps

1. **Connect two MCP servers to your agent.**
   - **GitHub:** `https://api.githubcopilot.com/mcp/` with a fine-grained token for this repository (Issues and Projects, read and write). For the Project status, send the header `X-MCP-Toolsets: default,projects`.
   - **Wopee.io:** the [Wopee.io MCP server](https://docs.wopee.io/guides/wopee-mcp/) with write access, on a project linked to this repository.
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

This is a demo, not a product, and it has not been run end to end yet. The tool names are checked against github-mcp-server v2.4.1 and wopee-mcp 1.47.0 (17 Dec 2026). The pictures and the walkthrough are added after the first recorded rounds, so this page shows none until then.

## Licence

MIT, see [`LICENSE`](LICENSE).
