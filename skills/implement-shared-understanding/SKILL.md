---
name: implement-shared-understanding
description: Execute an agreed design after a grilling or planning session, with a goal, resumable TODO.md, focused commits, and the requested PR workflow.
disable-model-invocation: true
---

# Implement Shared Understanding

Use this skill only when the user has confirmed a shared understanding and asks
to implement it. Treat the confirmed design, ADRs, and glossary as the source
of truth. Do not reopen settled product decisions unless code facts conflict
with them.

## Start the implementation

1. Inspect the working trees and identify user-owned changes. Preserve them.
2. Create one goal for the agreed outcome. Do this before changing production
   code. Keep the goal active while useful work remains. Treat new user
   feedback as an addition unless it clearly replaces the agreed outcome.
3. Create or update `TODO.md` in the primary project root. If the file exists,
   preserve unrelated content and use a clearly named active-session section.
   Record the agreed outcome, linked decisions, work packets, status, checks,
   commits, blockers, and the exact next action. Update it at each meaningful
   checkpoint and before handing off.
4. Read repository instructions and relevant ADRs, glossary entries, and
   domain documentation before changing their owning areas.

## Work in reviewable batches

- Divide work by independently verifiable behavior. Keep each batch focused.
- Run the smallest relevant checks after each batch. Record their result in
  `TODO.md`.
- Commit agent-owned completed batches when useful for review or recovery.
  Do not include unrelated user changes. Use repository-required commit
  trailers and formatting.
- Use a stacked PR workflow only when the user asks for it. Give every stack
  layer one clear dependency and a separately reviewable result.

## Finish or resume

- Keep `TODO.md` current enough that another developer can continue from the
  next unchecked action without reconstructing the session.
- Before opening a PR, run the agreed final checks, review the complete diff,
  and update the TODO with the final verification and commit list.
- Open a PR only when the user asked for one in the current request or shared
  implementation agreement. Include the decision context, behavior changes,
  tests, migrations, and follow-ups. Use a stacked PR's parent branch when
  applicable.
- Mark the goal complete only after the agreed implementation and required PR
  workflow are complete. If work must stop, leave the goal active and make the
  TODO resume state complete.
