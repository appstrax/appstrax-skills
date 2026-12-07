# Setup

`/doc-checker setup` verifies that everything the other commands need is in place. The skill keeps no results or state files. Its only settings file is `.doc-checker.env`, which `setup` creates in the folder the agent is working in, after asking. Settings come from the command, that file, environment variables, or a question to the user.

## Settings

Each setting is resolved in this order, first match wins:

1. The command itself (for example a path or URL given with it).
2. `.doc-checker.env` in the folder the agent is working in.
3. The process environment variable of the same name.
4. A question to the user, where the setting is not required.

| Setting | Required | Meaning |
|---|---|---|
| `DOC_CHECKER_DOCS_REPO` | **yes** | Local path of the docs repo. |
| `DOC_CHECKER_DOCS_ROOT` | no | Folder of docs inside the docs repo. Default `docs`. |
| `DOC_CHECKER_TEST_URL` | no | The test site URL. Otherwise given in the command or asked for. |
| `DOC_CHECKER_CODE_REPOS` | no | Comma-separated `owner/name=/local/path` pairs for the code repos. Otherwise taken from the docs' `relates_to` repos, asking for each local path. |
| `DOC_CHECKER_CADENCE_PROJECT` | no | The Cadence project key. Otherwise chosen from the user's projects. |

Never put credentials, tokens or session contents in any setting or in the settings file.

## The settings file: `.doc-checker.env`

`setup` creates `.doc-checker.env` **in the folder the agent is working in**, so each project has its own. It is a plain file of `KEY=value` lines, one per setting:

```text
DOC_CHECKER_DOCS_REPO=/Users/you/projects/project-b-docs
DOC_CHECKER_TEST_URL=https://test.example.com
```

- The skill reads it at the start of every command. It works the same for any agent, because the skill reads the file itself and does not depend on the agent's environment handling.
- **Ask before writing.** Show the user the file path and exact contents, and write it only after they confirm. If the file exists, show the differences and ask before changing it. Never overwrite silently.
- **It is never part of the codebase.** It exists only for this skill, and the values are paths on one person's machine. So:
  - Exclude it locally by adding `.doc-checker.env` to the working folder's `.git/info/exclude`, as part of the same confirmed write. That file is local to the checkout: it is never committed or shared. Do **not** edit the shared `.gitignore`, because that file is part of the codebase.
  - If the working folder is not a git repo, there is nothing to exclude.
  - Before using the file, check it is not tracked (`git ls-files --error-unmatch .doc-checker.env` succeeds only if it is). If it is tracked, stop and tell the user to untrack it. Never stage, commit or push it.
  - If the user would rather keep it out of the project folder entirely, they can set the values as environment variables instead (see below).
- A value in this file beats a global environment variable, which is what keeps two projects separate.
- The file holds settings only, never results or credentials.

Other ways to set a value still work, lower in the order above: a project `.envrc` with `direnv`, an export in the terminal that launched the agent, or an agent's own per-project environment settings. A global value in a shell profile is shared by every project, so do not rely on it if you work on more than one.

If nothing is set and the agent cannot write files, the user gives the value in the command, and the skill uses it for that conversation only.

## Checks `setup` runs

1. **Docs repo.** `DOC_CHECKER_DOCS_REPO` is set, points at an existing directory, and that directory is a git repo. Show the path, `origin` remote name and branch, and ask the user to confirm it is the right project. If it is not set anywhere, ask the user for the path, then offer to create `.doc-checker.env` in the working folder with it (see above). Do not continue until it resolves.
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
