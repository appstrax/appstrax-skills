---
name: doc-checker
description: Check documentation against code. Use when the user runs /doc-checker to format-check docs, audit existing docs in a browser against a test site, check open pull requests for docs drift and missing docs, or set up and report on that process. Raises Cadence tickets; never edits docs or code.
argument-hint: "format [path] | audit [file/folder] | check [PR] | status | setup"
---

# Doc checker

Checks that documentation still matches the code. **Code is the source of truth**: never change code to match docs.

This skill reports. It never edits docs or code, never commits, never opens PRs. Every issue becomes a Cadence ticket with a proposed fix, and the ticket tells whoever picks it up to open the PR in the docs repo.

It runs only when the user starts it. It has no triggers of its own.

## Requirements

- **`DOC_CHECKER_DOCS_REPO`**: environment variable holding the local path of the docs repo. Required for every command, with no fallback. All config, state and docs are read from and written to that repo, whatever directory the skill is started in. If it is unset, or the path is not a git repo, stop and tell the user to set it. Never guess a path or fall back to the current directory.
- A browser tool: **Playwright MCP** (required), or Claude in Chrome as the fallback. Read text snapshots (accessibility tree), not screenshots. See [browser](references/browser.md).
- A **test site URL** provided by the user. See [browser](references/browser.md).
- **The `cadence` skill and its MCP server. Required for every command**, not only when raising tickets. Before any command, verify the Cadence MCP is connected and `whoami` succeeds. If not, stop and say so; do not run a report-only version. See [tickets](references/tickets.md).
- `gh` access to the docs and code repos, for `check`.
- Project config. See [setup](references/setup.md).

If config is missing, or a requirement is not met, say which one and run [setup](references/setup.md). Do not guess ids, URLs or paths.

## Route the request

| Command | Does | Read |
|---|---|---|
| `format [path]` | Format check on all docs, or the path. Report only. | [format check](references/format-check.md) |
| `audit [file/folder]` | For each existing doc in scope: format gate, style, alignment with code, browser run. Then a gap search for missing docs in that area. | [audit](references/audit.md) |
| `check [PR]` | The PR flow: docs that open code PRs will drift, docs PRs, and missing docs for new features. With no argument, list open PRs and ask which to check. | [PR check](references/pr-check.md) |
| `status` | Read-only report from the state file. No browser. | [state](references/state.md) |
| `setup` | Create or verify config, browser, `gh` and Cadence access. | [setup](references/setup.md) |

Natural-language requests with these meanings use the same routes. If the intended action is unclear, ask.

`/doc-checker ...` is recognised as user intent when it reaches the agent; this file does not register a slash command.

## Order of checks

Every doc goes through the same stages, in this order. A doc that fails a stage skips the rest.

1. **Format check.** Required before anything else. `audit` and `check` refuse a doc whose recorded format check is not `pass` under the current spec version, and tell the user to run `/doc-checker format`.
2. **Style check.** Only on a doc that passed format. See [style check](references/style-check.md).
3. **Alignment check and browser run.** Code against doc, then the documented steps in the browser on the test site. See [browser](references/browser.md).
4. **Ticket.** Only when a check failed or there is hard evidence. See [tickets](references/tickets.md).

## Rules that always apply

- Doc types are `tutorial`, `how-to`, `explanation`, `reference`. Specs are in `references/specs/`. The style guide is [style-guide.md](references/style-guide.md).
- **Unsure means don't report.** A ticket needs a failed check or hard evidence. "Could be better" is never enough. If no check fails, report the doc as passing and stop. Zero tickets is a normal result.
- Preserve a doc's identity in every proposed fix: keep its slug, goal and inbound links. Prefer targeted edits to rewrites.
- Before proposing a fix, apply it mentally and re-run the format and style error rules on the fixed text. It must pass both.
- Never edit `style-guide.md` to make a doc pass. If a rule seems wrong, say so on the ticket.
- Browser runs never submit anything that changes data. Cancel at the last step and take the result of saving from the code.
- Show findings and ask before raising tickets. Never raise tickets in bulk without confirmation.
- Keep token use low: text snapshots, one doc at a time, and a summary table at the end of any multi-doc run.

## Gaps and drift

- `audit` finds missing docs by **area**: features in the code or on the test site, within the area the audited docs cover, that none of them describe.
- `check` finds missing docs by **change**: user-facing features added in the PR that no doc describes.

Both use [missing docs](references/missing-docs.md).
