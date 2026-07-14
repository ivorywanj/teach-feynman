---
name: fm
description: Use only when the user explicitly invokes the fm skill (teach-feynman:fm in plugin installs or fm in direct installs) after a teach lesson to test understanding in an existing teaching workspace; do not use it to create a new lesson.
disable-model-invocation: true
argument-hint: "[lesson id or topic]"
---

Treat the current directory as the learner's existing teaching workspace.

Read these three files completely before assessing or writing state:

- [Feynman Check protocol](../teach/references/FEYNMAN-CHECK.md)
- [Learning Record Format](../teach/LEARNING-RECORD-FORMAT.md)
- [Learning Plan Format](../teach/LEARNING-PLAN-FORMAT.md)

Execute the protocol as the single source of truth.

Do not copy or reinterpret the rubric in this file. Keep `fm` as a thin entrypoint so assessment, records, and planning cannot drift into separate workflows.

If any required file cannot be read, state that the installation is incomplete and stop without writing learning state.

Do not create a new lesson, change the mission, or teach the answer before the learner attempts the explanation. When the user wants a normal lesson instead, direct them to the companion teach skill exposed by the current installation surface.
