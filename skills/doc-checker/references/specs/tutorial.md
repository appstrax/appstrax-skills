# Tutorial spec

A tutorial teaches a beginner by having them build something along one fixed path, in parts.

Every check is mechanical: a field or heading is there with the exact text below, or it isn't. Only **required** items fail the format check. **Optional** items are never checked when missing.

## Frontmatter

Same fields as the [how-to spec](how-to.md), with `doc_type: tutorial`. Required: `doc_type`, `slug`, `title`, `relates_to`. Optional: `description`, `requires_role`, `last_verified`, `verified_commit`.

## Sections (in order)

| # | Section | Required | Check |
|---|---|---|---|
| 1 | `#` title | required | Exactly one `#` heading, first after the frontmatter. |
| 2 | Description | required | At least one paragraph between the title and the first `##`. |
| 3 | `## What you will build` | required | Heading present. |
| 4 | `## Prerequisites` | required | Heading present. |
| 5 | `## Part N: <title>` | required | At least one. Numbered from 1 with no gaps, each followed by a numbered list. |
| 6 | `## Summary` | required | Heading present. |
| 7 | `## Next steps` | optional | If present, at least one link or item. |
| 8 | `## Troubleshooting` | optional | If present, at least one entry. |

No other `##` sections. `###` headings and anything inside a section are not checked.

## Template

````md
---
doc_type: tutorial
slug: first-sign-in-with-two-factor
title: First sign-in with two-factor
relates_to:
  - repo: org/app
    paths:
      - src/auth/**
---

# First sign-in with two-factor

Sign in to the admin portal for the first time and set up two-factor authentication.

## What you will build

A signed-in session with two-factor set up on your account.

## Prerequisites

- An admin account. Get your email and password from the provisioning team.
- An authenticator app on your phone. Any app that makes time-based codes works.

## Part 1: Sign in

1. Open the portal address you were given.
2. Enter your email and password, then select **Sign in**.

## Summary

You signed in and set up two-factor. Every sign-in now asks for a code.

## Next steps

- [Two-factor authentication](two-factor-authentication.md)
````

## Recommendations

Advisory only; never open tickets.

- Each part ends with what the reader should see at that point.
