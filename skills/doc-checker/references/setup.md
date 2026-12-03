# Setup and configuration

`/doc-checker setup` creates or verifies everything the other commands need. Run it on first use, or whenever a command reports a missing requirement. Ask the user for each value; never guess.

## Project files

The docs repo is the local path in the `DOC_CHECKER_DOCS_REPO` environment variable (checked first, see below). These files live in it, under `docs-automation/`:

| File | Purpose |
|---|---|
| `config.yaml` | Project settings (below). |
| `state/doc-status.json` | Run state. See [state](state.md). |
| `coverage/user-facing.yaml` | Paths that count as user-facing, per code repo. |
| `coverage/docs-ignore.yaml` | Paths that never need docs, per code repo. |
| `scripts/` | Saved browser scripts. Created when the first one is saved. |

## `config.yaml`

```yaml
docs_root: docs                 # folder holding the docs
docs_repo: org/docs             # GitHub name of the docs repo
code_repos:
  - name: org/app               # GitHub name
    path: ../app                # local checkout
cadence:
  project_id: <id>
  backlog_lane_id: <id>
  backlog_lane_name: Sprint Backlog
test_url: https://test.example.com   # optional; can be given per command
sign_in: manual                  # manual | session | env
env_file: .env.doc-checker       # only when sign_in is env; variable names only
extra_terms: []                  # extends the style guide's Terms table
extra_avoid: []                  # extends the style guide's Avoid table
```

Never store credentials, tokens or session contents in this file.

## Checks `setup` runs

0. **Docs repo.** `DOC_CHECKER_DOCS_REPO` is set, points at an existing directory, and that directory is a git repo. If not, stop: ask the user to set it (for example in their shell profile or the agent's environment settings) and restart. Do not write anything until it resolves.
1. **Config exists** and has every field above that the commands need. Offer to create it.
2. **Docs root** exists and has docs; each has a `doc_type`.
3. **Browser tool:** Playwright MCP available, else Claude in Chrome. If neither, stop and say so.
4. **Test site:** ask for the URL if not set, confirm the host is a test environment, and confirm it loads.
5. **Sign-in method:** ask which of manual, session or env. Explain the rules in [browser](browser.md). If env, check the file is gitignored.
6. **`gh`:** authenticated, with access to the docs repo and every code repo.
7. **Cadence (required, blocks everything):** MCP connected and `whoami` succeeds. Confirm the project and the backlog lane with the user and record their ids. Follow the `cadence` skill's own setup reference if it is not connected.
8. **Coverage files:** if `user-facing.yaml` has no entry for a code repo, ask for the user-facing path patterns and write them. Without them `audit` runs the browser walk only (see [missing docs](missing-docs.md)).

Report what passed and what is still missing. Do not continue to another command until the blockers are cleared.

## Coverage file format

```yaml
repos:
  org/app:
    - src/pages/**
    - src/api/public/**
```

`docs-ignore.yaml` has the same shape. Ignore patterns win over user-facing patterns.
