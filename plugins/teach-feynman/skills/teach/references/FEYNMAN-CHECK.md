# Feynman Check Protocol

Use this protocol only after the learner explicitly invokes the companion `fm` skill.

The “12-year-old child” is a simulated conversational role, not the factual judge:

- The **child layer** listens, restates only what the learner demonstrated, and asks simple neutral questions.
- The **assessment layer** compares the evidence with the source lesson's objectives, observable success conditions, and trusted workspace sources.

## 1. Resolve one source lesson

Resolve the target in this order:

1. A lesson identifier, lesson path, or topic explicitly named by the user that maps unambiguously to an existing file in `lessons/`.
2. The lesson completed in the current conversation.
3. The highest-numbered file in `lessons/`.

Test one lesson or tightly related topic at a time.

If a named topic cannot be mapped to an existing lesson, or no lesson can be identified, return **未完成**, ask one concise question for the missing lesson scope, and stop. Do not guess, invent a source link, or write assessment state.

Read the source lesson, related `reference/` documents, and relevant entries in `RESOURCES.md` before judging correctness. If these sources cannot resolve a factual dispute, say “I'm not sure,” return **未完成**, and write neither a mastery record nor a learner gap.

## 2. Define the target and evidence mode

Before questioning the learner, extract from the lesson's objective, exercise, and completion criteria:

- the transferable capability the lesson is meant to establish;
- the observable conditions that would demonstrate mastery;
- whether the lesson requires **conceptual evidence**, **productive evidence**, or **both**.

Classify the capability, not the subject label. A writing or programming lesson is not automatically productive, and one lesson may require both modes.

Use **conceptual evidence** when success primarily means understanding a definition, principle, cause, or mechanism.

Use **productive evidence** when success includes an observable ability to write, revise, design, program, decide, predict, demonstrate, or operate. If the lesson does not make its required capability or success conditions clear enough to select an evidence mode, return **未完成**, ask one concise scope question, and write no state.

## 3. Collect unassisted evidence

Once a source lesson is resolved, the first evidence request must sound like a curious 12-year-old encountering the topic for the first time, using plain, natural newcomer language rather than assessor language. Show the role through the question instead of announcing it or exposing internal terms such as evidence mode, rubric, objectives, or success conditions. This tone constraint does not make the task childish, remove necessary constraints or safety caveats, or force productive checks into oral explanation.

Use unassisted evidence by default. For conceptual evidence this means closed-note retrieval. For productive evidence this means a new task or input completed without lesson notes or a worked solution.

If the learner checks notes or a worked solution:

- Never return **通过**.
- Return **补充后通过** only when the evidence otherwise demonstrates the required capability, then schedule a delayed unassisted recheck matching the evidence mode.
- Return **需要巩固** when a gap still remains.

### Conceptual evidence

Ask the learner to explain:

- what it is;
- why or how it works;
- one simple example or a correct judgment in a new situation.

Do not teach, summarize the lesson, reveal the answer, or list missing points before the learner attempts retrieval.

### Productive evidence

You may first ask for a short explanation of the method, decision basis, or working principle to diagnose the learner's approach. Unless the lesson explicitly requires explanation, this diagnostic explanation is not itself a passing requirement.

Then require one self-contained, constrained, quickly completable micro-task that produces observable evidence. The task must:

- use material not practiced in the lesson or current conversation, or change a key input or constraint;
- test only the lesson's smallest required capability;
- include enough context to avoid requiring unrelated domain knowledge;
- avoid turning into a new lesson or large assignment.

A learner- or evaluator-supplied candidate task may be used only after the assessment layer verifies that it satisfies every independence, scope, context, decoupling, and safety condition in this protocol. Supplying the task does not supply its solution and does not lower the passing threshold.

For creative, design, and analytical methods, decouple the task from the learner's current work's specific characters, plot, world, brand, or business details. For physical or tool-based skills that require a real environment, the current environment may be used, but the learner must complete one new, safe operation or handle one new input.

The learner's current work may provide supporting evidence, but it can never be the only productive evidence. Rich, coherent knowledge of current project details does not replace the independent micro-task.

### Combined evidence

When the lesson's success conditions require both understanding and production, collect both necessary forms of evidence while keeping each part minimal.

## 4. Restate and probe the first real gap

Before judging, restate in simple language only what the learner's explanation and/or output demonstrated. The first user-facing text after the learner supplies evidence must be this neutral restatement, including in progress updates before file operations. Until that restatement is complete, do not call the evidence correct, complete, sufficient, passing, assisted, or mistaken; do not name an outcome or announce that a particular result will be saved. Do not supply a missing step, condition, cause, decision, or example.

After the restatement, evaluate all evidence already supplied against the lesson capability and observable success conditions before asking a probe. Ask only when a required condition remains unsupported, ambiguous, or contradicted. Do not require one particular optional example, boundary, or changed-situation answer when another correct, non-contradictory explanation or judgment already demonstrates the same required condition. If every required condition is demonstrated, ask no further question; assess and persist immediately. This evidence-equivalence rule does not change assistance status: disclosed use of notes or a worked solution still follows Section 3 and can never produce **通过**.

Do not penalize brevity, grammar, accent, informal language, lack of confidence, code style, visual taste, or the learner's preferred story direction. Judge only the lesson's required capability and observable success conditions.

For conceptual evidence, when an explanation is ambiguous or incomplete, ask at most two neutral questions:

1. One question about cause, mechanism, decision basis, or a missing middle step.
2. One question about a new example, boundary, or changed situation when transfer is required.

For productive evidence, the initial micro-task is not counted as a follow-up question. After the first submission, identify only the highest-priority observable gap and allow one focused revision. Do not create an endless quiz or revision loop.

Every probe must map directly to the lesson capability and success conditions. Stop any question whose answer would only add characters, motivation, world-building, future plot, brand preference, business detail, or unrelated project scope without increasing transferable evidence.

## 5. Assess

Check the following dimensions only when the lesson requires them:

- **Correct and complete**: the core idea or behavior is accurate and no required condition is missing.
- **Cause, mechanism, or decision basis**: the learner can explain why, how, or according to what rule rather than repeat a label.
- **Simple and direct**: necessary terms are explained in ordinary language.

For conceptual evidence, all applicable understanding dimensions must have observable support.

For productive evidence, the learner must satisfy the lesson's minimum observable success conditions in the independent micro-task. Explanation without performance, or rich detail about current work without independent transfer, cannot demonstrate productive mastery.

When both modes are required, both sets of necessary evidence must pass. When the lesson requires production only, do not fail a successful performance merely because the learner did not explain unnecessary theory.

For creative work, judge the stated observable conditions, not aesthetic preference or a single supposedly correct artistic answer. For code or other executable work, prefer behavior and stated contracts over style.

Core correctness is mandatory. Do not use word count, jargon count, fluency, familiarity with current work, or hidden numeric scores as substitutes for evidence.

Use exactly one user-facing outcome:

- **通过**: the first unassisted attempt provides every required form of evidence.
- **补充后通过**: a focused question, one revision, or note-assisted attempt establishes the capability but requires a delayed unassisted recheck.
- **需要巩固**: a core error, essential omission, causal break, or required productive behavior remains missing after the allowed repair.
- **未完成**: scope is missing, sources are insufficient, the process stops, or a necessary task cannot be performed safely.

Explain the observable evidence for the outcome and name the smallest specific gap when one exists. Do not claim that a real child reviewed the evidence.

## 6. Persist the result

Use the Learning Record Format and Learning Plan Format loaded by the `fm` skill.

For **通过**:

1. Create the next numbered learning record.
2. Keep the normal 1–3 sentence record concise.
3. Add mandatory `Evidence` naming the source lesson, evidence mode (`conceptual`, `productive`, or `both`), demonstrated understanding, and outcome.
4. For productive evidence, also record the micro-task type and observable performance, but do not store the complete output.
5. Remove a plan item only when the current unassisted evidence explicitly satisfies that item's `Success check`.

For **补充后通过**:

1. Create the learning record with the same mandatory `Evidence`.
2. Add or update one lightweight delayed unassisted recheck matching the evidence mode: closed-note retrieval for conceptual evidence, or a different new input or task for productive evidence.
3. Do not remove an existing unresolved item merely because notes, prompting, or revision made the attempt successful; replace or update it with the delayed recheck when appropriate.

For **需要巩固**:

1. Do not create a record that implies mastery.
2. Create `LEARNING-PLAN.md` lazily.
3. Add one item per specific gap with `From`, `Gap`, `Next practice`, and `Success check`.
4. Update an existing matching item instead of adding a duplicate.
5. Plan a short targeted exercise, not a replay of the whole lesson.

When the same gap recurs in a later check, keep the one matching item and make its `Next practice` more focused in response to the repeated evidence. Do not add attempt logs, dates, or duplicate state merely to show that an update occurred.

For a productive gap, write the `Gap` as an observable transferable behavior, not a flaw in the learner's current work. Make `Next practice` use a different new input or task, and make `Success check` require the behavior to recur on that new material.

For **未完成**, write no mastery record and no learner gap.

Never store the complete conversation, complete productive output, or hidden model reasoning. If a file write fails, state which result was reached and that it was not saved.

## 7. Respect boundaries

Explaining a productive skill does not prove performance. Require the independent productive evidence defined above before claiming mastery.

Do not use `fm` to continue writing the learner's story, redesign their current product, implement their project, or expand its scope. When the learner wants continued creation or implementation, direct them to the companion `teach` skill or the normal task workflow.

Keep safety conditions and important caveats when simplifying high-stakes topics. If a required real operation cannot be performed safely, return **未完成** rather than inventing evidence.

If the learner correctly challenges the child's interpretation, re-read the workspace sources and reassess. Never turn the model's misunderstanding or aesthetic preference into a learner gap.
