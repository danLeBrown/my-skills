# Work Packet format

One packet = one independently staffable unit of work with clear ownership.

## Template

```markdown
# Packet <id>: <short name>

- **Milestone:** M<n>
- **Ownership:** agent | user | paired
- **Safety:** normal | security | financial | infra | migration
- **Owned area:** <packages, apps, or path globs>
- **Prerequisites:** <packet ids or milestone contracts that must exist>
- **Blocked by:** <packet ids still in progress, if any>

## Outcome

One concrete result this packet delivers.

## Acceptance checks

Numbered, observable checks. Prefer commands the owner can run.

1. …

## Handoff notes

- **Inputs:** pointers to Shared Spec sections / prior packet outputs
- **Outputs:** artifacts the next packet consumes (API contracts, migrations,
  event names, UI routes)
- **Do not edit:** files owned by parallel packets
- **Suggested skills:** …

## First action

The exact next step for a fresh agent.
```

## Rules

- Prefer non-overlapping owned areas. If two packets must touch one file,
  sequence them and state who goes first.
- Safety-tagged packets stay agent-owned or paired by default.
- Acceptance checks must be falsifiable without reading the planning chat.
- Handoff notes use pointers, not pasted specs.
