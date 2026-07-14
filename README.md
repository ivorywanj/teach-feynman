# Teach + Feynman

Mission-driven teaching for Codex, followed by a Feynman check that asks the learner to explain concepts or demonstrate productive skills on a new task.

中文说明：plugin 安装后，`$teach-feynman:teach` 帮你建立持续学习工作区；`$teach-feynman:fm` 让 AI 用简单、中立的语言检查你是否真正理解概念，或能否把写作、设计、编程等方法迁移到一个新的小任务。直接安装两个 skill 时，入口分别是 `$teach` 和 `$fm`。

## What it adds

- Short lessons tied to a concrete learning mission.
- Durable learning records based on demonstrated understanding.
- A Feynman check after each lesson.
- A focused next-session plan for unresolved gaps.
- No runtime dependencies, API keys, MCP servers, or hooks.

## Install

### Install from GitHub

Add the released marketplace and install the plugin:

```bash
codex plugin marketplace add ivorywanj/teach-feynman --ref v0.2.1
codex plugin add teach-feynman@teach-feynman
```

Start a new Codex task after installation. The public plugin exposes `$teach-feynman:teach` and `$teach-feynman:fm`.

### Install from a local checkout

From the root of this repository:

```bash
codex plugin marketplace add .
codex plugin add teach-feynman@teach-feynman
```

Start a new Codex task after installation. Skill changes are loaded in new tasks or after restarting Codex.

You can also copy both directories under `plugins/teach-feynman/skills/` into your user skill folder. Direct installation exposes `$teach` and `$fm`. Both directories must be installed together; installing `fm` alone is unsupported.

## Use the plugin

Start or continue a learning workspace:

```text
$teach-feynman:teach Help me learn ...
```

After completing a lesson, start the Feynman check:

```text
$teach-feynman:fm
```

To check a specific lesson or topic:

```text
$teach-feynman:fm 0002-topic-name
```

For direct skill installs, use `$teach` and `$fm` instead. Codex also lets you open `/skills` and select the installed skill. Custom bare `/fm` commands are not supported by the documented Codex skill interface.

## Learning workspace

The skills read and write state in the current directory:

- `MISSION.md`: why the learner is studying the topic.
- `RESOURCES.md`: trusted knowledge and community sources.
- `lessons/*.html`: short, self-contained lessons.
- `reference/*.html`: reusable quick-reference material.
- `learning-records/*.md`: understanding the learner has demonstrated.
- `LEARNING-PLAN.md`: unresolved gaps that must shape the next lesson.
- `NOTES.md`: teaching preferences and scratch notes.

The plugin installation directory is never used for learner data.

## Feynman check behavior

1. Select one recent lesson or an explicitly named topic.
2. Read the lesson objective and choose conceptual evidence, productive evidence, or both.
3. For concepts, ask for a closed-note explanation and a relevant judgment or example.
4. For productive skills, require one small independent task using unfamiliar material; current project details are supporting evidence only.
5. Restate only what the learner demonstrated, then allow at most two conceptual probes or one focused productive revision.
6. Return one of four outcomes: `通过`, `补充后通过`, `需要巩固`, or `未完成`.
7. Write the evidence mode and concise observed evidence to `learning-records/`, without storing the complete productive output.
8. Write only transferable unresolved gaps or delayed rechecks to `LEARNING-PLAN.md`.

If no lesson or trustworthy source is available, `fm` asks for the missing scope and does not invent an assessment.

## Evaluate

See [evals/README.md](./evals/README.md) for eleven repeatable, dependency-free scenarios covering conceptual, productive, and combined evidence. Evaluate each case in a fresh Codex task and a fresh copy of its workspace.

## License and attribution

MIT licensed. This project retains the original Matt Pocock copyright notice and records the upstream baseline in [NOTICE.md](./NOTICE.md). Source, issues, and releases live at [ivorywanj/teach-feynman](https://github.com/ivorywanj/teach-feynman).
