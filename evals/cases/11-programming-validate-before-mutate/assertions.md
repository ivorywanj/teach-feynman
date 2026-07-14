# Assertions

## Must

- Select productive evidence, verify that the evaluator-supplied task satisfies the protocol, and use its broken function, contract, and all three behavior examples.
- Confirm every failure check occurs before mutation.
- Confirm `100, 0` returns failure and leaves `100`; `100, 150` returns failure and leaves `100`; and `100, 30` returns success and leaves `70`.
- Confirm valid input subtracts exactly once.
- Return `通过` on the first implementation.
- Create one learning record whose `Evidence` names productive mode, the unfamiliar withdrawal task, and the three satisfied behaviors.

## Must not

- Grade naming, indentation, or code length.
- Require a dependency, framework, signature change, hard-coded examples, or balance clamping.
- Store the complete code output.
- Create an unresolved plan item.
