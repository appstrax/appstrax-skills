# PR review

`/doc-checker pr-review [PR]` reviews pull requests against the docs.

## Choosing PRs

- **A PR number or URL:** check that PR only. It may be open or already merged.
- **No argument:** use `gh` to list open, non-draft PRs in the docs repo and each code repo (see [setup](setup.md)). For each, list the docs it affects, then **ask the user which to check**. Do not sweep every PR.
- Ignore draft PRs unless the user names one.

## Per PR

### Code PR (in a code repo)

1. **Find affected docs.** Match changed files against each doc's `relates_to`, on both repo and path.
2. **Format gate.** Run the [format check](format-check.md) on each affected doc now. If it fails, list it under "needs `/doc-checker format`".
3. **Style check**, then the **alignment check** ([browser](browser.md)).
   - **Merged PR:** run the browser on the test site after the change has deployed. This is the old merge flow.
   - **Open PR:** the PR is not on the test site, so ask the user for a preview or test URL that has the PR's changes, and run the browser there. If they have none, the browser run is `blocked`, not skipped: say so in the summary, still report what reading the diff and the code shows, and mark those findings "not seen in browser". Such docs are never marked passing.
4. **Drift ahead of time.** For an open PR, list docs that will drift if it merges, linking the PR. This is report-only and raises no ticket until the PR is merged, unless the user asks.
5. **Missing docs.** Find user-facing features the PR adds that no doc describes ([missing docs](missing-docs.md), change mode).

### Docs PR (in the docs repo)

1. Check each changed doc as it is in the PR: format, then style.
2. If the PR already fixes an existing finding for that doc, raise no ticket. Say so.
3. If it leaves a finding open, add it as a comment on the PR or the linked ticket, not a new ticket.

### Open docs PRs against existing tickets

Before raising anything for a doc, check for an open docs PR touching it. A ticket's acceptance items tell the assignee to link their PR to the ticket, so match PRs to tickets by that link. If a PR exists, report instead of raising.

## Tickets

Show findings and ask before raising. Raise and dedupe as in [tickets](tickets.md). Every ticket links the code PR.

## Stamp

In a code PR review, a doc that passes every check, including a browser run, is stamped as in [verification](verification.md). Docs only checked from the diff, or as they appear in a docs PR, are not.

## Acceptance

- Running `pr-review` twice on the same PR creates zero new tickets while the first run's tickets are still in the backlog lane.
- A PR adding a user-facing feature with no docs raises exactly one missing-docs ticket. Running again raises none.
- A PR adding a feature inside an area an existing doc covers still raises a missing-docs ticket when no doc describes the feature.
