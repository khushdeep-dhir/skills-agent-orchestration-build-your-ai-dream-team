# Agent team

The Mona's Project Pulse dashboard will be built by a coordinated custom agent team, orchestrated with GitHub Copilot CLI in a Codespace.

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| **Orchestrator** | Claude Opus 5.5 (copilot) | Coordinates the specialist agents, breaks work into phases, manages dependencies and file ownership, and verifies the integrated result. | `.github/agents/orchestrator.agent.md` |
| **Planner** | Claude Opus 5.5 (copilot) | Researches the repository and requirements, identifies risks and edge cases, and produces an ordered implementation plan with assignments and validation expectations. | `.github/agents/planner.agent.md` |
| **Coder** | GPT-5.5 (copilot) | Implements application logic, fixes bugs, creates assigned runnable-app support files, and validates deterministic, testable behavior. | `.github/agents/coder.agent.md` |
| **Designer** | Gemini 3.7 Flash (copilot) | Defines and implements the dashboard's UI/UX, accessibility, information hierarchy, interaction flow, responsive behavior, and visual clarity. | `.github/agents/designer.agent.md` |
