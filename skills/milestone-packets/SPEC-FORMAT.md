# Shared Spec format

Store at `docs/specs/<slug>.md` unless the repo documents another path.

Use the project's documentation language (for example ASD-STE100) when the
repo requires it.

## Template

```markdown
# <Title>

Status: draft | frozen
Slug: <slug>
Source: <PRD path or brief>
Related: <glossary / ADR links>

## Problem Statement

The problem from the user's perspective.

## Solution

The solution from the user's perspective.

## Frozen Decisions

Numbered list. Each item is a product or architectural choice agents must not
reopen without an amendment.

1. …

## User Stories

Numbered list in the form: As an <actor>, I want <feature>, so that <benefit>.

## Seams and Contracts

Modules or boundaries to change. Prefer interfaces, status transitions, and
API shapes over brittle file paths.

## Testing Decisions

What external behavior proves the feature. Prefer existing test seams.

## Out of Scope

Explicit non-goals for this effort.

## Milestones

| ID | Outcome | Depends on | Acceptance |
| --- | --- | --- | --- |
| M1 | … | — | … |

### M1 — <name>

- **Outcome:** …
- **Depends on:** …
- **Acceptance:** …
- **Out of scope for this slice:** …

## Amendment log

| Date | Change | Why |
| --- | --- | --- |
```

## Rules

- Status `frozen` means product decisions in **Frozen Decisions** are binding.
- Move hard-to-reverse choices that surprise future readers into ADRs via
  `grill-with-docs`; link them here.
- Keep the amendment log for every change after freeze.
