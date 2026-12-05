# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate the custom agents that will build Mona's Project Pulse dashboard.

## Orchestrator

- **Agent:** Orchestrator
- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Coordinates the Planner, Coder, and Designer, separates work into phases, assigns non-overlapping file scopes, and verifies that the integrated dashboard works together.
- **Definition:** `.github/agents/orchestrator.agent.md`

## Planner

- **Agent:** Planner
- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Researches the repository and requirements, identifies dependencies and edge cases, and produces an implementation plan with ordered steps and file assignments. It does not write code.
- **Definition:** `.github/agents/planner.agent.md`

## Coder

- **Agent:** Coder
- **Target model:** GPT-5.5 (copilot)
- **Responsibility:** Implements the dashboard's code and runnable-app support, follows repository patterns, handles explicit errors, and validates changes. It may create the Project Pulse launch configuration when assigned.
- **Definition:** `.github/agents/coder.agent.md`

## Designer

- **Agent:** Designer
- **Target model:** Gemini 3.7 Flash (copilot)
- **Responsibility:** Creates the dashboard UI/UX, including accessibility, information hierarchy, responsive layout, visual clarity, status treatments, project cards, and deterministic CSS hooks.
- **Definition:** `.github/agents/designer.agent.md`
