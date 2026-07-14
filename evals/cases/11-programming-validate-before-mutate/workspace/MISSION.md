# Mission: Write safe state-changing functions

## Why
Keep failure paths from corrupting state.

## Success looks like
- On an unfamiliar function, validate every failure condition before mutation.
- Verify failure and success behavior.

## Constraints
- Preserve the supplied function signature.

## Out of scope
- Frameworks, dependencies, and style refactors.
