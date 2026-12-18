<p align="center">
  <a href="docs/assets/cover.png"><img src="docs/assets/cover.webp" alt="Guided UI. From first step to done. A skill by Eng. Ahmed Samir." width="100%"></a>
</p>

<h1 align="center">Guided UI</h1>

<p align="center">Build in-app tours that feel like part of the app.</p>

<p align="center">
  <a href="#install">Install</a> · <a href="#quick-start">Quick start</a> · <a href="examples/README.md">Examples</a> · <a href="docs/VALIDATION.md">Validation</a>
</p>

---

Guided UI is an [Agent Skill](https://agentskills.io/specification) for building and reviewing walkthroughs, coach marks, and spotlights in web apps and browser extensions. It helps an agent use your existing components and live controls, so the learner can follow the guide and do the actual task.

## Choose the right depth

| Guide | What the learner gets |
| --- | --- |
| **Overview** | A quick orientation to a screen and where to start. |
| **Standard** | A focused walkthrough from the starting state to a real result. |
| **Deep** | Chapters for a larger workflow, including relevant branches and recovery paths. |

## What it checks

- **Host fit.** Reuse the app’s own components, typography, spacing, corner shapes, and control states. Check the spotlight against the rendered target and its neighbors.
- **Task completion.** Advance practice after the app confirms success. On error, preserve the draft and let the learner retry. Keep exit reachable throughout.
- **Real use.** Check keyboard focus, language changes, narrow layouts, and popup reopen where the intended runtime is available. A late save can finish in the app while an exited or reopened tour keeps its own state.

## Install

Copy the whole [guided-ui folder](skills/guided-ui) into the skill directory documented by your agent. Keep `SKILL.md` directly inside `guided-ui/` with its supporting files.

In **Codex**, use the built-in skill installer with the repository URL, or manually copy the folder into `~/.agents/skills/` for personal use or `.agents/skills/` in a project. See the [installation guide](docs/INSTALLATION.md) for the exact prompt and a manual copy command.

## Quick start

```text
Use Guided UI to guide users through creating their first saved report.
Start from the Reports screen and reuse the app's existing UI.
Have the learner save a real draft in the test environment.
Verify that an error leaves the draft available and success advances once.
```

Name the skill directly in your prompt. In Codex you can also invoke `$guided-ui`. [More example prompts](examples/README.md) cover orientation, a deep tour, and an existing-guide review.

## Validation

The skill was checked in Codex. An isolated extension preview and browser fixture exercised rendered layout, keyboard flow, language switching, and interrupted saves. Native toolbar lifecycle, screen-reader announcements, and a real mobile keyboard still need direct tests. [Validation details](docs/VALIDATION.md)

Licensed under [MIT](LICENSE).
