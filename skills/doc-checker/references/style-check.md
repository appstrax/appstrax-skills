# Style check

Runs only after the format check passes, on the same doc. The rules are in [style-guide.md](style-guide.md). Every finding cites its rule ID. A project may extend the Terms and Avoid lists in its config (see [setup](setup.md)); treat those entries as part of the guide.

1. **Scope.** Check prose only. Skip code blocks, inline code, URLs, and UI labels quoted exactly as the product shows them.
2. **Error rules (S1 to S12).** Check each rule's test. Report each finding as rule ID, line, exact text and corrected text. Report at most one finding per rule per sentence.
3. **Warning rules (W1 to W7).** Check them, but only list them as notes on a ticket that already exists for another reason. A warning never raises a ticket on its own.
4. **Unsure means don't report.** If you cannot tell whether a sentence breaks a rule, leave it out. Never change a sentence's meaning to fix its style.
5. **Fix check.** Before proposing a fix, check the fixed text against every error rule. It must break none.
6. **Result.** `style_check` is `fail` if any error rule fails, otherwise `pass`. It is `not_run` when the format check failed.

## Ticket

If any error rule fails, run the dedupe check in [tickets](tickets.md) first. If a backlog ticket already exists for the doc, add the findings to it. Otherwise raise `[<slug>] Fix style errors`, type `task`. Only error findings go in its Description and acceptance criteria.
