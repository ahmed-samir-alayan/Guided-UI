<p align="center">
  <a href="docs/assets/cover.png"><img src="docs/assets/cover.webp" alt="Guided UI. From first step to done. A skill by Eng. Ahmed Samir." width="100%"></a>
</p>

<h1 align="center">Guided UI</h1>

<p align="center"><strong>Help people learn your app while they use it.</strong></p>

<p align="center">
  <a href="#install">Install</a> · <a href="#quick-start">Quick start</a> · <a href="examples/README.md">Examples</a>
</p>

---

Downloading an app takes seconds. Figuring out where to start can take longer.

Guided UI is an [Agent Skill](https://agentskills.io/specification) that helps you build walkthroughs into your product. Whether you’re working on a web app, mobile app, desktop tool, or browser extension, the guide uses your existing components, styles, and controls. Users can find their way around and learn a real task as they do it.

## Choose the right depth

| Guide | What the learner gets |
| --- | --- |
| **Overview** | A quick orientation to a screen and where to start. |
| **Standard** | A focused walkthrough from the starting state to a real result. |
| **Deep** | Chapters for a larger workflow, including relevant branches and recovery paths. |

## What a guide does

- **Fits your interface.** Use the app’s own components, wording, and design. Highlight the actual control the learner needs.
- **Teaches by doing.** Let learners take the action and see the result in the app. Keep their work available if they need to retry.
- **Lets people go at their own pace.** Give learners a clear way to start, leave, or revisit a guide.

## Install

Copy the whole [guided-ui folder](skills/guided-ui) into the skill directory documented by your agent. Keep `SKILL.md` directly inside `guided-ui/` with its supporting files.

Pick a coding agent that supports Agent Skills and can access your project. See the [installation guide](docs/INSTALLATION.md) for copy and setup options.

## Quick start

```text
Use Guided UI to guide users through creating their first saved report.
Start from the Reports screen and reuse the app's existing UI.
Have the learner save a real draft in the test environment.
Verify that an error leaves the draft available and success advances once.
```

Name **Guided UI** in your prompt or choose it from your agent’s skill selector. [More example prompts](examples/README.md) cover orientation, a deep tour, and an existing-guide review.

## Guided family

[Guided Build](https://github.com/ahmed-samir-alayan/Guided-Build) · [Guided Decisions](https://github.com/ahmed-samir-alayan/Guided-Decisions)

## Author and license

Made by **Eng. Ahmed Samir** · [@ahmed-samir-alayan](https://github.com/ahmed-samir-alayan).

Licensed under the [MIT License](LICENSE).
