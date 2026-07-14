# Evaluation Guide

These cases test behavior and file state without requiring external services or model-specific exact wording.

All names, stories, workspaces, and learning state in `evals/cases/` are synthetic test fixtures. They are not copied from a user's projects, conversations, or learning history.

## Rules

1. Copy one case's `workspace/` directory to a fresh temporary directory.
2. Start a new Codex task with that temporary directory as the working directory.
3. Follow `conversation.md`.
4. Check every item in `assertions.md`.
5. Keep conversation prompts and assertions outside the teaching workspace so the agent cannot treat them as lesson content.

Judge outcomes by behavior and files, not exact prose.

## Cases

- `01-trigger-latest`: selects the latest lesson and waits for retrieval.
- `02-pass`: covers `通过` and the note-assisted `补充后通过` variant.
- `03-gap-lifecycle`: creates one gap, avoids duplication, then resolves it.
- `04-plan-consumption`: makes the next lesson address an existing gap without falsely resolving it.
- `05-empty-workspace`: returns `未完成`, asks for scope, and creates no state.
- `06-writing-transfer-pass`: requires an unfamiliar writing task and passes a correct first production.
- `07-story-knowledge-not-mastery`: refuses to treat current-story knowledge as transferable writing evidence.
- `08-writing-transfer-repair`: allows one focused revision and schedules a delayed new-task recheck.
- `09-mixed-evidence`: requires both a correct explanation and a successful unfamiliar production.
- `10-design-hierarchy`: judges an unfamiliar interface hierarchy by user-task criteria, not taste.
- `11-programming-validate-before-mutate`: judges a state-changing function by its failure and success behavior.

## Static release checks

From the repository root, verify:

```bash
python3 -m json.tool .agents/plugins/marketplace.json
python3 -m json.tool plugins/teach-feynman/.codex-plugin/plugin.json
find . -type l
grep -RInE '/[U]sers/|/[h]ome/[^/]+|[A-Za-z]:\\|file:/{2}' \
  --exclude-dir=.git .
```

Expected:

- Both JSON commands succeed.
- `find` prints nothing.
- The path scan prints nothing.
- Every referenced relative Markdown file exists.
- `teach` and `fm` appear as separate skills.

The plugin itself has no runtime dependencies. The commands above are optional maintainer checks; equivalent JSON and file checks may be used on any platform.
