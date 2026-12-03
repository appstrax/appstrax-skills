# Reference spec

A reference lists facts the reader looks up: endpoints, fields, options, limits. Generated from code where possible. No steps.

Every check is mechanical: a field or heading is there with the exact text below, or it isn't. Only **required** items fail the format check. **Optional** items are never checked when missing.

## Frontmatter

Same fields as the [how-to spec](how-to.md), with `doc_type: reference`. Required: `doc_type`, `slug`, `title`, `relates_to`. Optional: `description`, `requires_role`, `last_verified`, `verified_commit`.

## Sections (in order)

| # | Section | Required | Check |
|---|---|---|---|
| 1 | `#` title | required | Exactly one `#` heading, first after the frontmatter. |
| 2 | Description | required | At least one paragraph between the title and the first `##`. |
| 3 | `## Overview` | optional | Heading present. |
| 4 | Subject sections | required | At least one `##` section, any name (such as `## Create` or `## Record shape`). |
| 5 | `## Examples` | optional | Heading present. |
| 6 | `## Related` | optional | If present, at least one item. |

Any `##` heading between Overview and Examples counts as a subject section. `###` headings and anything inside a section are not checked.

## Template

````md
---
doc_type: reference
slug: top-up-amounts-api
title: Top-up amounts API
relates_to:
  - repo: org/app
    paths:
      - src/top-up-amounts/**
---

# Top-up amounts API

Endpoints for the top-up presets shown on the loyalty page.

## Create

`POST /admin/top-up-amounts` with `amount` and, optionally, `bonus`. Returns the created record.

## Examples

```http
POST /admin/top-up-amounts
{ "amount": 500, "bonus": 50 }
```

## Related

- [Add a loyalty amount](add-a-loyalty-amount.md)
````

## Recommendations

None yet.
