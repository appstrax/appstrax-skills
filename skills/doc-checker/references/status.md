# Status

`/doc-checker status` is read-only: no browser, no tickets, no files written. It builds its report live, because the skill keeps no state of its own.

1. Run the structure check from [format check](format-check.md) over every doc under the docs root (cheap, no browser). Do not run the style check here: it reads every doc's prose and is left to `format` and `audit`.
2. Ask Cadence for open tickets in the backlog lane whose title starts with `[`: `list_tickets` with `done: false`, keeping only backlog-lane tickets. Match each to a doc by its `[<slug>]` prefix, and to missing-docs work by `[missing]`.
3. Read each doc's `last_verified` from its frontmatter.
4. Report:
   - counts of docs by format result
   - docs failing format, with the failed checks
   - docs with an open backlog ticket, with the ticket key and title
   - stale docs: no `last_verified`, or one more than 14 days ago (see [verification](verification.md))
   - open `[missing]` tickets

Style and browser results are not stored, so status does not report them. `last_verified` is the only sign that a doc passed them. Run `audit` to check.
