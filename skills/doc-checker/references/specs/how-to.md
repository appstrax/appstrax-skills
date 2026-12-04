# How-to spec

A how-to takes a reader who already knows what they want to do to one goal. Task only: no teaching, no background.

Every check is mechanical: a field or heading is there with the exact text below, or it isn't. Only **required** items fail the format check. **Optional** items are never checked when missing.

## Frontmatter

| Field | Required | Notes |
|---|---|---|
| `doc_type` | required | Always `how-to`. |
| `slug` | required | The doc's stable identifier. Never changes once published. Ticket titles start with `[<slug>]`. |
| `title` | required | Same text as the `#` title. |
| `relates_to` | required | Repo and code paths this doc describes. |
| `description` | optional | One line. |
| `requires_role` | optional | The account role needed to run the doc in a browser, such as `admin`. |
| `last_verified` | optional | `YYYY-MM-DD`. Set by the checker when the doc passes every check, or by whoever resolves a ticket for it. See [verification](../verification.md). |
| `verified_commit` | optional | Code repo commit checked. Set the same way. |

## Sections (in order)

| # | Section | Required | Check |
|---|---|---|---|
| 1 | `#` title | required | Exactly one `#` heading, first after the frontmatter. |
| 2 | Description | required | At least one paragraph between the title and the first `##`. |
| 3 | `## Prerequisites` | required | Heading present. |
| 4 | `## Steps` | required | Heading present, followed by one numbered list. |
| 5 | `## Troubleshooting` | optional | If present, at least one entry. |
| 6 | `## Related` | optional | If present, at least one item. |

No other `##` sections. `###` headings and anything inside a section are not checked.

## Template

````md
---
doc_type: how-to
slug: add-a-loyalty-amount
title: Add a loyalty amount
relates_to:
  - repo: org/app
    paths:
      - src/loyalty/**
requires_role: admin
---

# Add a loyalty amount

Add a top-up preset so customers can pick it on the loyalty page.

## Prerequisites

- You are signed in to the admin portal as an admin. Managers cannot add presets.

## Steps

1. Select **Loyalty** in the sidebar.
2. Select **Add preset**.
3. Enter the **Amount** and, optionally, the **Bonus**.
4. Select **Add**. The toast "Top-up preset was added successfully" shows and the new row is in the table.

## Troubleshooting

### "Amount must be a whole number" shows

The amount has cents. Enter whole rands only.

## Related

- [Top-up amounts API](top-up-amounts-api.md)
````

## Recommendations

Advisory only; never open tickets.

- The last step ends with what the reader sees when the goal is reached.
