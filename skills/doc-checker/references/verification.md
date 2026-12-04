# Verification stamp

The doc's own frontmatter is the record of when it was last checked. The skill keeps no other state.

## Fields

| Field | Value |
|---|---|
| `last_verified` | The date of the run, `YYYY-MM-DD`. |
| `verified_commit` | The head commit of the code repo that was checked. If the doc's `relates_to` names several repos, a list of `<owner/name>@<commit>` entries, one per repo. |

## When to write

Only when a doc **passes every check in this run**: format, style, alignment, and a browser run that came back `pass`. Never when:

- any check failed, or a ticket was raised or updated for the doc
- the browser run was `blocked` or `not_run`
- the doc was checked only as it appears in a docs PR (it isn't on disk to edit)
- the command was `format` alone, since format is not a verification

A doc that fails is not stamped, so its old date stays and it shows as stale until it passes.

## How to write

1. After the run, list the docs that qualify and **ask the user once** before writing any.
2. Edit only those two frontmatter fields in the doc file under the docs repo (`DOC_CHECKER_DOCS_REPO`). Add them if missing, update them if present. Change nothing else in the file.
3. Leave the edits uncommitted in the working tree. Never commit, branch, push or open a PR. Tell the user which files changed so they can commit them.

## Where the stamp is read

- `status` lists docs with no `last_verified`, or one more than 14 days old, as stale.
- `audit --stale` selects those same docs.
- A ticket's acceptance items still tell whoever resolves it to update both fields after the fix merges, for docs that failed.
