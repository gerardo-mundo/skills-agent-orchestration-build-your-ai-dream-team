# Agent team

The Mona's Project Pulse dashboard will be built by a four-agent team orchestrated through GitHub Copilot CLI in a Codespace:

- **Orchestrator** — Uses **Claude Opus 5.5 (copilot)** to coordinate the work, delegate tasks to specialists, manage file ownership and dependencies, and verify that the integrated result is coherent. Definition: `.github/agents/orchestrator.agent.md`.
- **Planner** — Uses **Claude Opus 5.5 (copilot)** to research the repository and relevant documentation, identify risks and edge cases, and produce an ordered, dependency-aware implementation plan. Definition: `.github/agents/planner.agent.md`.
- **Coder** — Uses **GPT-5.5 (copilot)** to implement code, fix bugs, create assigned runnable-app support files, and validate deterministic, testable behavior. Definition: `.github/agents/coder.agent.md`.
- **Designer** — Uses **Gemini 3.7 Flash (copilot)** to shape the dashboard's UI/UX, accessibility, information hierarchy, interaction flow, responsive behavior, and visual clarity, including Project Pulse cards, status badges, priority treatment, and dashboard styling. Definition: `.github/agents/designer.agent.md`.

The Orchestrator starts with the Planner, then assigns non-overlapping implementation and design work to the Coder and Designer as dependencies allow, and finally verifies the integrated dashboard. None of the custom agents stages, commits, or pushes changes; Git operations remain under the learner's control through Copilot CLI.
S