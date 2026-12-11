# Style check

Part of the desk check in [format check](format-check.md), used by `format`, `audit` and `pr-review`. It always runs, whether the structure check passed or not. When structure failed it reads the restructure draft, so its findings match the text the ticket will propose; otherwise it reads the doc as it is. The rules are in [style-guide.md](style-guide.md). Every finding cites its rule ID. If the user states extra terms or avoided words for the run, treat them as part of the guide for that run only.

1. **Scope.** Check prose only. Skip code blocks, inline code, URLs, and UI labels quoted exactly as the product shows them.
2. **Error rules (S1 to S12).** Check each rule's test. Report each finding as rule ID, location, exact text and corrected text. The location is the line when structure passed, and the draft's section when it failed. Report at most one finding per rule per sentence.
3. **Warning rules (W1 to W7).** Check them, but only list them as notes on a ticket that already exists for another reason. A warning never raises a ticket on its own.
4. **Unsure means don't report.** If you cannot tell whether a sentence breaks a rule, leave it out. Never change a sentence's meaning to fix its style.
5. **Ask only for meaning.** If a sentence clearly breaks a rule but the correct fix depends on meaning only the user knows (for example an ambiguous sentence that needs rewording), ask, with a suggested fix. In `audit`, add it to the batch of questions before the browser phase.
6. **Fix check.** Before proposing a fix, check the fixed text against every error rule. It must break none.
7. **Result.** `style_check` is `fail` if any error rule fails, otherwise `pass`.

## Ticket

Style findings never get a ticket of their own. They go in the doc's one ticket for the run, with the structure and content findings ([tickets](tickets.md)). Only error findings go in its Description and acceptance criteria.
