# Feature Planner

Analyzes an existing codebase and generates a comprehensive `MODIFICATION_PLAN.md` for implementing a new feature, enhancement, or modification — a detailed blueprint that any AI coding agent can follow to make changes without asking questions.

## 🚀 Overview

Feature Planner is a specialized AI skill designed to act as a senior technical lead embedded in your project. It understands that existing codebases have opinions, patterns, and conventions that must be respected. This skill ensures that new additions feel like they were written by the original team, not bolted on by an outsider.

## ✨ Key Features

- **Deep Codebase Analysis**: Scans your project structure, tech stack, and architectural patterns to understand how things are built.
- **Pattern Matching**: Detects naming conventions, API styles, data layer patterns, and testing approaches to ensure consistency.
- **Detailed Impact Analysis**: Identifies exactly which files need to be created, modified, or deleted.
- **Actionable Blueprints**: Generates a 10-section `MODIFICATION_PLAN.md` with copy-pasteable snippets and phased implementation steps.
- **AI-Coder Optimized**: Specifically designed for AI agents, providing unambiguous instructions and context.

## 🔄 Workflow

Feature Planner follows a rigorous 4-step process:

1.  **Understand the Requirement**: Scopes the desired change, extracting goals, constraints, and business value.
2.  **Deep-Scan the Codebase**: Discovers the project's shape, stack, configuration, and underlying patterns (Routing, DB, UI, Testing).
3.  **Design the Changes**: Performs impact analysis and dependency mapping while ensuring strict pattern conformance.
4.  **Generate the Modification Plan**: Produces the final `MODIFICATION_PLAN.md` with complete technical specifications and phased tasks.

## 📜 Core Principles

- **Respect the Codebase**: Adapts to the project's style. If it uses class components, Feature Planner won't introduce hooks without being asked.
- **Minimal Footprint**: Adds only the necessary code. No "over-engineering" for future use cases unless explicitly requested.
- **Evidence-Based Design**: Every decision references existing code patterns for maximum consistency.
- **Security by Default**: Maintains or improves the project's current security posture.

## 📁 Repository Structure

- `SKILL.md`: The core implementation logic and instructions for the AI agent.
- `references/`: Contains critical templates like `modification-plan-template.md`.
- `scripts/`: Helper utilities for codebase analysis.
- `assets/`: Supporting files and examples.

## 🛠️ Usage

Trigger this skill whenever you want to:
- Add a new feature to an existing project.
- Implement an enhancement or refactor existing logic.
- Spec out changes for a complex bug fix.
- Integrate a new external service.

---
*Created with Feature Planner - Bridging requirements and implementation with precision.*
