# Learning Plan Format

`LEARNING-PLAN.md` is the current queue of unresolved learning gaps and delayed rechecks. It is not a history log. Create it lazily only when the first plan item is needed.

## Template

```md
# Learning Plan

## Next session

- [ ] {Specific concept to strengthen}
  - From: {relative link to the source lesson}
  - Gap: {one concrete omission, confusion, causal break, or transfer failure}
  - Next practice: {one short retrieval or application exercise}
  - Success check: {observable evidence required in a later Feynman check}
```

## Rules

- Keep one item per specific gap.
- Update an existing matching item instead of adding a duplicate.
- If the same gap recurs in a later check, keep one item and make `Next practice` more focused based on the repeated evidence; do not append attempt logs or dates.
- Record only the missing part when the learner understands the rest.
- For `补充后通过`, schedule one lightweight delayed unassisted recheck that matches the evidence mode: closed-note retrieval for conceptual evidence, or a new input or task for productive evidence.
- Address unresolved items before unrelated new material.
- Including an item in a lesson does not resolve it.
- Remove an item only after a later successful `fm` check provides unassisted evidence that explicitly satisfies its `Success check`.
- Preserve mastery history in `learning-records/` rather than keeping completed plan items forever.
- Use relative links and write all state in the current teaching workspace.
