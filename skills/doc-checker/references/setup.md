# Setup

`/doc-checker setup` verifies that everything the other commands need is in place. The skill keeps no config or state files, and writes nothing to any repo. Settings come from environment variables, the command itself, or a question to the user.

## Environment variables

| Variable | Required | Meaning |
|---|---|---|
| `DOC_CHECKER_DOCS_REPO` | **yes** | Local path of the docs repo. |
| `DOC_CHECKER_DOCS_ROOT` | no | Folder of docs inside the docs repo. Default `docs`. |
| `DOC_CHECKER_TEST_URL` | no | The test site URL. Otherwise given in the command or asked for. |
| `DOC_CHECKER_CODE_REPOS` | no | Comma-separated `owner/name=/local/path` pairs for the code repos. Otherwise taken from the docs' `relates_to` repos, asking for each local path. |
| `DOC_CHECKER_CADENCE_PROJECT` | no | The Cadence project key. Otherwise chosen from the user's projects. |

Never put credentials, tokens or session contents in any of these.

## Setting the variables per project

The skill stores nothing, so each variable lives only in the environment the agent runs in. This works the same for any agent: it only needs the variables to be in the agent's process environment. A value in a shell profile (such as `~/.zshrc`) is global, so every project would use it. Keep projects separate with a per-project mechanism:

- **`direnv` or a project `.envrc` (any agent, recommended).** Export the variables in each project's `.envrc`, and start the agent from that project's directory so the environment loads.
- **A per-project shell session.** Export the variables in the terminal you launch the agent from, and use a separate terminal for each project.
- **The agent's own per-project settings, if it has them.** Some agents let a project define environment variables, for example an `env` block in Claude Code's project `.claude/settings.local.json`. Use that where available, but do not depend on it: the skill must work with plain environment variables.

If an agent cannot read environment variables, the user gives the value in the command or when asked, and the skill uses it for that conversation only.

Never put a global `DOC_CHECKER_DOCS_REPO` in a shell profile if you work on more than one project. The skill shows the resolved path and asks for confirmation before it first runs in a conversation, so a wrong value is caught early, but do not rely on that alone.

## Checks `setup` runs

1. **Docs repo.** `DOC_CHECKER_DOCS_REPO` is set, points at an existing directory, and that directory is a git repo. Show the path, `origin` remote name and branch, and ask the user to confirm it is the right project. If not, stop: ask the user to set it (for example in their shell profile or the agent's environment settings) and restart. Do not continue until it resolves.
2. **Docs root** exists and has docs. List the `doc_type` of each, and any doc missing one.
3. **Cadence (required, blocks everything).** MCP connected and `whoami` succeeds. Choose the project (from `DOC_CHECKER_CADENCE_PROJECT`, or ask) and confirm the backlog lane with the user, using the project's lanes. If Cadence is not connected, follow the `cadence` skill's own setup reference.
4. **Browser tool.** Claude in Chrome if the agent has it, else Playwright MCP as the backup. If neither is, warn that browser runs will be skipped and no doc can be marked passing, and ask the user to connect one.
5. **Test site.** Take the URL from the environment or ask for it, confirm the host is a test environment, and confirm it loads.
6. **`gh`.** Authenticated, with access to the docs repo and every code repo the docs name in `relates_to`.
7. **Code repos.** For each repo named in `relates_to`, find its local checkout (from `DOC_CHECKER_CODE_REPOS` or by asking) and confirm it exists.

Report what passed and what is missing. Do not continue to another command until the blockers (docs repo, Cadence) are cleared.

## Asked for during a run

These are asked when a command needs them, not stored:

- **Sign-in.** See [browser](browser.md).
- **User-facing and ignore path patterns** for the gap search, per code repo. See [missing docs](missing-docs.md).
- **Preview URL** for an open code PR. See [PR review](pr-review.md).
