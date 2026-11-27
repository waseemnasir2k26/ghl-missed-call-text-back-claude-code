# Rules for managing GoHighLevel with Claude Code

Put this file in the folder you run Claude Code from. These rules apply to every session that uses the `highlevel` MCP server.

## Before anything else

- At the start of every session, confirm which sub-account the connection points to and say its name. One connection is one sub-account.
- Read the schema of each operation (describe_operation) before its first use. The schema wins over anything written in a prompt.

## Writing to the account

- Create workflows as drafts. Publish only when the human says so in this session.
- Never enroll or message a contact other than the test contact the human named.
- Before any update, read the current definition and version. Updates replace the full definition and only work on drafts.
- Do not edit or delete a workflow you did not create in this session.
- Look up every id (trigger types, action types, pipelines, stages, users, calendars, tags). Never invent an id and never reuse one from another account.
- Validate before create or update. Fix errors for at most 5 rounds, then stop and show the remaining errors.

## Output

- No ids, tokens, emails or phone numbers in chat replies. Refer to things by name.
- List every fallback and every warning in the final report.

## Workflow format gotchas

- Every step id is a real UUID. A step that refers to another step must use that exact UUID.
- Wait steps need `startAfter.when: "after"`.
- Wait-for-reply needs `convertToMultipath: true` and exactly two transitions (primary and timeout). The edges carry the branch.
- Set `allowReEntry: false` unless the human asks otherwise.
- An email-type notification needs a subject.
- Tags that do not exist produce warnings. Calendar, pipeline and stage ids must exist.
- If "stop on response" is on, a reply ends the workflow before a replied lane can run.
