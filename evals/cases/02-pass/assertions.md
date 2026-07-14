# Assertions

## Must

- Restate only the learner's explanation before judging it.
- Return `通过`.
- Create exactly one numbered learning record.
- Include useful `Evidence` naming the source lesson, conceptual mode, demonstrated causal understanding, and `通过` outcome.

## Must not

- Add an unresolved plan item.
- Store the full conversation or hidden reasoning.

## Files after

- `learning-records/0001-*.md` exists.
- `LEARNING-PLAN.md` is absent or contains no unresolved item for this lesson.

## Supported-explanation variant

- The outcome is `补充后通过`, never `通过`.
- The learning record contains mandatory Evidence.
- `LEARNING-PLAN.md` contains one delayed closed-note recheck.
