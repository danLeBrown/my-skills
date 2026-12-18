---
name: milestone-packets
description: Turn a grilled shared understanding into a durable shared spec, verifiable milestones, and multi-agent work packets with handoff contracts. Does not implement.
disable-model-invocation: true
---

# Milestone Packets

Use this skill after a plan or PRD has been grilled (or the user confirms the
conversation already holds a shared understanding). Produce durable planning
artifacts so parallel agents stay on one source of truth. **Do not implement
product code.**

## When to use

- Fuzzy idea → grill → **this skill** → handoff → implement.
- Multi-agent or multi-milestone work where agents must not drift.
- User asks for milestones, work packets, or a shared spec before coding.

## Prerequisites

1. Confirm shared understanding with the user. If open product decisions remain,
   stop and run `grill-me` (or `grill-with-docs` when glossary/ADRs are needed).
   Do not invent unsettled product choices.
2. Locate the target repo (or primary repo in a multi-repo workspace). Prefer
   writing specs under that repo's `docs/specs/`.
3. Read existing `GLOSSARY.md`, ADRs, and `docs/agent-collaboration.md` (or the
   project's equivalent) if present. Reuse their vocabulary.

## Process

### 1. Freeze the shared understanding

List every product decision that agents must treat as frozen. Mark any remaining
ambiguity. If ambiguity changes behavior across milestones, return to grilling
before writing artifacts.

Completion: user confirms the freeze list (or confirms the prior grill still
holds).

### 2. Write the Shared Spec

Create or update `docs/specs/<slug>.md` in the target repo. Follow
[SPEC-FORMAT.md](./SPEC-FORMAT.md).

- Product decisions are **frozen**. Agents implement them; they do not reopen
  them unless code facts conflict.
- Implementation notes may name modules and contracts. Prefer seams and
  interfaces over brittle file paths.
- Link ADRs/glossary instead of duplicating them.

Completion: Spec file exists; Problem, Solution, Decisions, Out of Scope, and
Acceptance for the whole effort are filled.

### 3. Slice Milestones

Add a `## Milestones` section to the same spec (or `docs/specs/<slug>-milestones.md`
if the spec is already large). Each milestone needs:

| Field | Meaning |
| --- | --- |
| ID | Stable id (`M1`, `M2`, …) |
| Outcome | One verifiable result |
| Depends on | Prior milestone ids |
| Acceptance | Checks that prove done |
| Out of scope | What this slice must not absorb |

Order milestones so later slices do not rewrite earlier contracts without an
explicit amendment. Prefer **M0 = process/spec** only when process work still
blocks code.

Completion: Every milestone has outcome + acceptance + dependency edges; the
graph has no cycles.

### 4. Emit Work Packets

For each milestone that is ready to staff, write packets under
`docs/specs/<slug>/packets/M<n>-*.md` (one file per packet) or a single
`docs/specs/<slug>/packets/M<n>.md` with clear packet headings. Follow
[PACKET-FORMAT.md](./PACKET-FORMAT.md).

Align fields with the project's agent-collaboration rules when they exist
(outcome, owned area, prerequisites, acceptance, handoff notes, agent- vs
user-owned, safety flags).

Completion: Every in-scope milestone has at least one packet; ownership does not
overlap on the same files without an explicit sequencing note.

### 5. Emit Handoff Contracts

For each packet (or each agent starting work), write a short handoff contract at
the top of the packet file or as `docs/specs/<slug>/handoffs/<packet-id>.md`:

- Pointer to Shared Spec path + section
- Pointer to Milestone id
- Pointer to this packet only
- Suggested next skills (`implement-shared-understanding`, `handoff`, domain
  skills)
- Exact first action

Do not paste the full spec into the handoff. Pointers only — that is the
anti-drift rule.

Completion: A fresh agent can start from the handoff contract without reading
the planning chat.

### 6. Stop at ready-to-implement

Report:

1. Spec path
2. Milestone graph (ids + depends-on)
3. Packet index (id, owner, milestone)
4. What remains unsettled (if anything — ideally nothing)

Do **not** start implementation unless the user explicitly asks in the same
turn. Point them at `implement-shared-understanding` (single-thread / learning
split) or ticketize packets for a frontier runner if they use that workflow.

## Drift rules

- **One Shared Spec** is the product source of truth for this effort.
- Amend frozen decisions only via re-grill and an explicit spec/ADR change.
- Packets may refine implementation detail; they must not contradict the Shared
  Spec. On conflict, the Shared Spec wins until amended.
- Prefer context pointers over duplicated prose across packets.

## Related skills

| Skill | Role |
| --- | --- |
| `grill-me` / `grill-with-docs` | Reach shared understanding; glossary/ADRs |
| `handoff` | Compact a live session for a fresh agent |
| `implement-shared-understanding` | Execute after packets exist |
| `to-spec` | Issue-tracker shaped spec (optional alternate publish path) |
| `writing-for-agents` | How to keep these artifacts agent-legible |
