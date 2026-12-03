# Explanation spec

An explanation helps the reader understand a topic: why it exists and how it works. No steps.

Every check is mechanical: a field or heading is there with the exact text below, or it isn't. Only **required** items fail the format check. **Optional** items are never checked when missing.

## Frontmatter

Same fields as the [how-to spec](how-to.md), with `doc_type: explanation`. Required: `doc_type`, `slug`, `title`, `relates_to`. Optional: `description`, `requires_role`, `last_verified`, `verified_commit`.

## Sections (in order)

| # | Section | Required | Check |
|---|---|---|---|
| 1 | `#` title | required | Exactly one `#` heading, first after the frontmatter. |
| 2 | Description | required | At least one paragraph between the title and the first `##`. |
| 3 | `## Overview` | optional | Heading present. |
| 4 | `## Why it matters` | required | Heading present. |
| 5 | `## How it works` | required | Heading present. |
| 6 | `## When to use it` | optional | Heading present. |
| 7 | `## Related` | optional | If present, at least one item. |

No other `##` sections. `###` headings and anything inside a section are not checked.

## Template

````md
---
doc_type: explanation
slug: admin-roles
title: Admin and manager roles
relates_to:
  - repo: org/app
    paths:
      - src/auth/**
---

# Admin and manager roles

Admins can change settings; managers can only view them.

## Why it matters

The portal shows financial settings. Splitting roles lets managers watch without changing them.

## How it works

The role is read at sign-in. Some pages redirect managers; others hide the edit controls.

## Related

- [Role permissions](role-permissions.md)
````

## Recommendations

None yet.
