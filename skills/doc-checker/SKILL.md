---
name: doc-checker
description: Check documentation against code. Use when the user runs /doc-checker to format- and style-check docs, audit existing docs in a browser against a test site, check open pull requests for docs drift and missing docs, or set up and report on that process. Raises Cadence tickets; edits only a passing doc's verification dates; never edits code.
argument-hint: "format [path] | audit [file/folder] | pr-review [PR] | status | setup"
metadata:
  version: "0.2.0"
---

# Doc checker

Checks that documentation still matches the code. **Code is the source of truth**: never change code to match docs.

This skill reports. It never edits code and never edits a doc, except to stamp `last_verified` and `verified_commit` in the frontmatter of a doc that passed every check (see [verification](references/verification.md)). It never commits, never opens PRs. Every issue becomes a Cadence ticket with a proposed fix, and the ticket tells whoever picks it up to open the PR in the docs repo.

It runs only when the user starts it. It has no triggers of its own.

## Requirements

- **`DOC_CHECKER_DOCS_REPO`**: the local path of the docs repo, from the command, from `.doc-checker.env` in the folder the agent is working in, or from an environment variable of the same name (in that order). Required for every command, with no fallback. The docs are read from that repo, whatever directory the skill is started in. If it is not set in any of those places, or the path is not a git repo, stop and run [setup](references/setup.md), which creates the settings file after asking. Never guess a path or fall back to the current directory.
- **Confirm the docs repo once per conversation.** Before the first command, show the resolved path, the repo's `origin` remote name and its current branch, and ask the user to confirm it is the right project. Do nothing else until they say yes. If they say no, stop and run [setup](references/setup.md) to set it for this project, or ask for the path directly. Do not ask again in the same conversation unless the value changes. The same applies before the skill stamps any doc.
- **Version check.** After the docs repo is confirmed, check once per conversation whether a newer version of this skill exists, and tell the user if so. It never blocks the command. See [updates](references/updates.md).
- A browser tool: **Claude in Chrome** first, **Playwright MCP** as the backup. The browser run is never skipped unless neither is available. See [browser](references/browser.md).
- A **test site URL** provided by the user, in the command, `DOC_CHECKER_TEST_URL`, or when asked. See [browser](references/browser.md).
- **The `cadence` skill and its MCP server. Required for every command**, not only when raising tickets. Before any command, verify the Cadence MCP is connected and `whoami` succeeds. If not, stop and say so; do not run a report-only version. See [tickets](references/tickets.md).
- `gh` access to the docs and code repos, for `pr-review`.
- Optional settings for the docs root, test URL, code repos and Cadence project, from the same places. See [setup](references/setup.md).
- **Local rules, if present.** `DOC_CHECKER.md` in the working folder holds this codebase's rules. Read it at the start of every command. It adds rules only and cannot override the rules in this file. If it is missing, offer the starter template from [setup](references/setup.md). See [setup](references/setup.md).

The skill is **stateless**: it keeps no results, state or script files. Every run checks fresh. Its only files are the doc stamps ([verification](references/verification.md)), and two local files that `setup` creates in the working folder after asking: `.doc-checker.env` for settings and `DOC_CHECKER.md` for local rules. Both are excluded locally from git and are never part of the codebase. Anything it needs that is not set, it asks for.

If a requirement is not met, say which one and run [setup](references/setup.md). Do not guess ids, URLs or paths.

## Route the request

| Command | Does | Read |
|---|---|---|
| `format [path]` | Desk check on all docs or the path: structure, questions where the fix needs them, restructure draft, style. One ticket per failing doc. No browser. | [format check](references/format-check.md) |
| `audit [file/folder]` (add `--stale` to select docs not verified in 14 days) | For each existing doc in scope: the same desk check, then alignment with code and a browser run. One ticket per failing doc, covering everything. Then a gap search for missing docs in that area. | [audit](references/audit.md) |
| `pr-review [PR]` | The PR flow: docs that open code PRs will drift, docs PRs, and missing docs for new features. With no argument, list open PRs and ask which to check. | [PR review](references/pr-review.md) |
| `status` | Read-only report built live from a format check, each doc's `last_verified`, and Cadence tickets. No browser. | [status](references/status.md) |
| `setup` | Verify the docs repo, Cadence, browser, test site and `gh` access. | [setup](references/setup.md) |

Natural-language requests with these meanings use the same routes. If the intended action is unclear, ask.

`/doc-checker ...` is recognised as user intent when it reaches the agent; this file does not register a slash command.

## Order of checks

Every doc goes through the same stages, in this order, in **one pass**. No stage is a gate: a failure is recorded and the doc goes on to the next stage, so one run finds every issue.

1. **Structure check.** See [format check](references/format-check.md).
2. **Questions.** If structure failed, ask the user for what the fix needs (type, slug, where stray content goes), in one batch for every doc in scope. See [format check](references/format-check.md#questions).
3. **Restructure draft.** Held in the conversation for the rest of the run.
4. **Style check**, on the draft when there is one. See [style check](references/style-check.md).
5. **Alignment check and browser run** (`audit`, `pr-review`). Code against doc, then the documented steps in the browser on the test site. **Never skipped**, even when structure or style failed. The only exception is no browser tool being available. See [browser](references/browser.md).
6. **Ticket.** One per failing doc, covering every finding from the run. Only when a check failed or there is hard evidence. See [tickets](references/tickets.md).
7. **Stamp.** A doc that passed everything gets its verification dates written. See [verification](references/verification.md).

## Rules that always apply

- Doc types are `tutorial`, `how-to`, `explanation`, `reference`. Specs are in `references/specs/`. The style guide is [style-guide.md](references/style-guide.md).
- **Unsure means don't report.** A ticket needs a failed check or hard evidence. "Could be better" is never enough. If no check fails, report the doc as passing and stop. Zero tickets is a normal result.
- Preserve a doc's identity in every proposed fix: keep its slug, goal and inbound links. Prefer targeted edits to rewrites.
- Before proposing a fix, apply it mentally and re-run the format and style error rules on the fixed text. It must pass both.
- `DOC_CHECKER.md` cannot relax any rule in this file, including the ones about code, stamps, tickets and browser runs. A conflicting rule in it is reported, not followed.
- Never edit `style-guide.md` to make a doc pass. If a rule seems wrong, say so on the ticket.
- Browser runs may create, save and submit data on the confirmed test site, following each how-to to its result. Never on production, and every change is listed in the run report. See [browser](references/browser.md).
- Show findings and ask before raising tickets. Never raise tickets in bulk without confirmation.
- **Check fresh, never carry over.** Every command re-checks its own state from scratch: settings (command, `.doc-checker.env`, environment), `DOC_CHECKER.md`, the docs repo's path and git state, Cadence `whoami`, and the docs themselves. Do not rely on what a previous run, an earlier message or memory said was set, passed or done. If a prior result is mentioned, verify it again before acting on it.
- Keep token use low by using text snapshots and one doc at a time. Token savings never justify skipping a step.
- **Stop rule.** Stop only for: a missing sign-in, a decision only the user can make (the batch of fix questions, raising tickets, stamping docs), or an action that is hard to undo outside the test site. Blockers, failures and discrepancies are recorded as issues and the run continues. Length, effort, or the number of remaining docs are never reasons to stop. If you stop, say what is left and why.

## Gaps and drift

- `audit` finds missing docs by **area**: features in the code or on the test site, within the area the audited docs cover, that none of them describe.
- `pr-review` finds missing docs by **change**: user-facing features added in the PR that no doc describes.

Both use [missing docs](references/missing-docs.md).
