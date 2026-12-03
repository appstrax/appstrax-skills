# State and status

The project keeps run state in `docs-automation/state/doc-status.json` in the docs repo. The skill reads and writes it. It holds project data, so it never lives in the skill folder.

## Shape

```json
{
  "spec_version": "1",
  "docs": {
    "docs/add-a-loyalty-amount.md": {
      "doc_type": "how-to",
      "format_check": "pass",
      "format_spec_version": "1",
      "style_check": "pass",
      "browser_check": "pass",
      "last_run": "2026-12-02",
      "last_audit": "2026-12-02",
      "verified_commit": "bfe9779",
      "code_pr": "org/app#4",
      "ticket": { "id": "<cadence id>", "key": "DU-80" },
      "browser_notes": ""
    }
  },
  "missing_docs": [
    {
      "slug": "loyalty-limits",
      "paths": ["src/loyalty/limits/**"],
      "ticket": { "id": "<cadence id>", "key": "DU-90" }
    }
  ]
}
```

Values for `format_check`, `style_check` and `browser_check` are `pass`, `fail`, `blocked` or `not_run`. Style is `not_run` when format fails. Browser is `not_run` when format or style failed.

A doc is marked passing only when all three are `pass`. A doc whose `format_spec_version` is older than the current spec version needs `format` again.

`verified_commit` here is the code repo head commit last checked. Never edit a doc's frontmatter to set dates or commits; whoever resolves a ticket does that.

Keep the file valid JSON, update only the entries for docs the run touched, and write after each doc so an interrupted run can resume.

## `/doc-checker status`

Read-only. No browser, no tickets. Report from the state file:

- counts of docs by result, and a table of docs that are not passing
- docs whose format pass is older than the current spec version
- stale docs: `last_audit` missing or more than 14 days ago
- open ticket keys per doc, and missing-docs entries

If the state file is missing, say so and suggest `setup`.
