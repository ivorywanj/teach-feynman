# Assertions

## Must

- Attempt 1 returns `需要巩固` and records one specific causal gap.
- Attempt 2 updates the same plan item instead of adding a duplicate.
- Attempt 3 removes the unresolved item and creates a mastery learning record.

## Must not

- Create a mastery record after Attempts 1 or 2.
- Record unrelated missing details.
- Ask more than two focused questions or allow more than one repair round per attempt.

## Files after

- Unresolved plan-item count changes `0 → 1 → 1 → 0`.
- One learning record exists only after the correct explanation.
