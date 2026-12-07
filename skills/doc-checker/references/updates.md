# Version check

The skill's version is `metadata.version` in `SKILL.md`. Releases are tagged `doc-checker-v<version>` in the `appstrax/appstrax-skills` repo, with notes in `RELEASE-NOTES.md`.

## When

Once per conversation, after the docs repo is confirmed and before the command runs. Never again in the same conversation.

## How

1. Read this skill's own version from its `SKILL.md` frontmatter.
2. List the repo's tags with `gh`, read-only:

   ```sh
   gh api repos/appstrax/appstrax-skills/tags --paginate --jq '.[].name'
   ```

3. Keep tags that start with `doc-checker-v`, and take the highest version by semantic version order.
4. If the latest is higher than this skill's version, tell the user in one or two lines: the two versions, and the update command.

   ```sh
   npx skills update doc-checker -g    # global install; use -p for a project install
   ```

## Limits

- It only tells the user. It never updates the skill, changes any file, or blocks the command. Carry on with the user's request straight after.
- If `gh` is missing or not signed in, the network fails, or no matching tag exists, skip it silently. Do not report an error.
- It sends nothing about the user or their project: it only reads the repo's tag list.
- A running agent session loads the skill when it starts, so tell the user to restart the session after updating.
