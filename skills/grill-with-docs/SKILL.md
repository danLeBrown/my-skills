---
name: grill-with-docs
description: A relentless interview to sharpen a plan or design, followed by writing the agreed domain language (GLOSSARY.md) and hard-to-reverse decisions (ADRs) into the repo.
disable-model-invocation: true
---

# Grill with Docs

Two phases, in order: **grill**, then **document**. Documentation is written only once the grilling has converged, so the docs record settled decisions, not guesses.

## Phase 1: Grill

Run the `grill-me` skill's procedure (design tree, rounds, frontier, recommended answers, sub-agents for facts). Apply it unchanged, plus the domain-model habits below.

Before the first round, read `GLOSSARY.md` (or `GLOSSARY-MAP.md` and the relevant context's glossary) and the existing ADRs in `docs/adr/`, if present. Use them as the source of vocabulary and prior decisions.

While grilling, treat the domain model as part of the design tree:

- **Challenge against the glossary.** If the user's term conflicts with `GLOSSARY.md`, raise it as a question: "Your glossary defines 'cancellation' as X, but you seem to mean Y. Which is it?"
- **Sharpen fuzzy language.** When a term is vague or overloaded, propose one canonical term: "You're saying 'account': do you mean the Customer or the User?"
- **Probe with concrete scenarios.** Invent edge cases that force the user to be precise about the boundaries between concepts.
- **Cross-reference the code.** When the user states how something works, check whether the code agrees (via a sub-agent if it is a non-trivial lookup). Surface contradictions as questions: "Your code cancels entire Orders, but you just said partial cancellation is possible. Which is right?"

Do not write any docs during this phase. Keep a running list of resolved terms and ADR candidates so nothing is lost.

## Phase 2: Document

Start only after the user confirms you have reached a shared understanding. Then, without a further round of questions:

1. **Update the glossary.** Add or revise every term that was resolved. Follow [GLOSSARY-FORMAT.md](./GLOSSARY-FORMAT.md). `GLOSSARY.md` is a glossary and nothing else: no implementation details, no spec, no scratch notes.
2. **Write ADRs, sparingly.** Write an ADR only when all three are true. Follow [ADR-FORMAT.md](./ADR-FORMAT.md).
   1. **Hard to reverse**: the cost of changing your mind later is meaningful.
   2. **Surprising without context**: a future reader will wonder "why did they do it this way?"
   3. **The result of a real trade-off**: there were genuine alternatives and you picked one for specific reasons.

   If any of the three is missing, skip the ADR.
3. **Create files lazily.** Create `GLOSSARY.md` when the first term is written, and `docs/adr/` when the first ADR is written. In a multi-context repo (a `GLOSSARY-MAP.md` exists), put each term and ADR in the context it belongs to; if unclear, ask.
4. **Report what changed.** List the glossary terms added or changed and the ADRs written (with paths), and name any ADR candidates you skipped and why. Do not start implementing.
