# my-skills

Agent skills for going from a fuzzy idea to shipped code: get to a shared understanding, record it, hand it off, then implement it.

| Skill | What it does | Invocation |
| --- | --- | --- |
| [`grill-me`](./skills/grill-me/SKILL.md) | Interviews you about a plan as a design tree, one round of questions at a time, each with a recommended answer. | Explicit or implicit |
| [`grill-with-docs`](./skills/grill-with-docs/SKILL.md) | Runs `grill-me`, then, once you confirm shared understanding, writes the agreed terms to `GLOSSARY.md` and hard-to-reverse decisions to ADRs. | Explicit only |
| [`milestone-packets`](./skills/milestone-packets/SKILL.md) | Turns a grilled shared understanding into a durable shared spec, milestones, and multi-agent work packets with handoff contracts. Does not implement. | Explicit only |
| [`handoff`](./skills/handoff/SKILL.md) | Compacts the current conversation into a handoff doc in the OS temp dir for a fresh agent. | Explicit only |
| [`implement-shared-understanding`](./skills/implement-shared-understanding/SKILL.md) | Executes an agreed design with a goal, a resumable `TODO.md`, focused commits, and the requested PR workflow. | Explicit only |

## Workflow

```
grill-me / grill-with-docs
  -> milestone-packets   # shared spec + milestones + work packets
  -> (handoff)
  -> implement-shared-understanding
```

## Dependencies

`grill-with-docs` runs the `grill-me` procedure, so install them together.

`milestone-packets` expects a confirmed grill (or an explicit confirmation that the conversation already holds a shared understanding). Install it with the grill skills when you plan multi-agent or multi-milestone work.

## Install

```sh
npx skills add <your-github-user>/my-skills
```

Or copy any folder from `skills/` into `~/.agents/skills/` (or a project's `.agents/skills/`).

## Credits and license

`grill-me`, `grill-with-docs` and `handoff` are adapted from [mattpocock/skills](https://github.com/mattpocock/skills) (MIT). Released under the [MIT License](./LICENSE), which keeps the upstream copyright notice.
