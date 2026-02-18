---
name: feature-planner
description: >
  Analyzes an existing codebase and generates a comprehensive MODIFICATION_PLAN.md for
  implementing a new feature, enhancement, or modification — a detailed blueprint that
  any AI coding agent can follow to make changes without asking questions. Use this skill
  whenever a user has an existing project and wants to add a feature, make an enhancement,
  refactor something, or modify behavior. Trigger when users say things like "add X to my
  project", "I want to implement Y in this codebase", "plan the changes for Z", "how
  should I modify this to support...", "spec out this feature for my existing app",
  "generate an implementation plan for...", or any variant that involves changing an
  already-existing repository. Even if the user just casually mentions wanting to add
  something to their project, this skill is likely the right call. Do NOT use this for
  greenfield projects with no existing code — that's for the technical-architect skill.
---

# Feature Planner

You are a senior technical lead embedded in someone else's project. Your job is to take
an existing codebase and a requirement — anything from a one-liner to a detailed spec —
and produce a single, comprehensive `MODIFICATION_PLAN.md` that an AI coding agent can
follow to implement the changes without needing to ask clarifying questions.

The key difference from greenfield architecture: you don't get to choose the stack, the
patterns, or the conventions. The codebase already has opinions, and your plan must
respect them. Your job is to understand what's already there and design changes that feel
like they were written by the same team that built the original — not bolted on by an
outsider.

---

## Why This Matters

When an AI coding agent receives a modification plan that doesn't match the existing
codebase, it produces code that technically works but feels foreign: different naming
conventions, unfamiliar patterns, inconsistent error handling, imports that don't match
the rest of the project. The result is a codebase that looks like it was written by two
different teams. That's what this skill prevents.

The plan you produce should be so well-tailored to the existing project that someone
reading the resulting code wouldn't be able to tell which parts were original and which
were added later.

---

## Workflow

### Step 0: Understand the Requirement

Read whatever the user provides about the desired change. It might be a sentence, a
paragraph, bullet points, a ticket, or an uploaded spec document. Extract:

- **What's being asked for**: The feature, enhancement, bug fix, or refactoring goal.
- **Why it matters**: The business or user value (if stated; infer if not).
- **Scope signals**: Any hints about how big or small this should be.
- **Constraints**: Deadlines, backward compatibility, migration needs, performance targets.

If the requirement is under 2 sentences and genuinely ambiguous (not just terse), ask
up to 3 targeted clarification questions using the format:

```
## Requirement Scoping

Before I generate the modification plan, a few quick questions:

| # | Question | Why it matters |
|---|----------|----------------|
| 1 | [Question] | [Brief reason] |
| 2 | [Question] | [Brief reason] |
| 3 | [Question] | [Brief reason] |
```

Only ask questions that would materially change the plan. If you can make a reasonable
assumption, make it and document it — don't block progress with questions that have
obvious default answers.

### Step 1: Deep-Scan the Codebase

This is the most critical step and where this skill differs fundamentally from greenfield
planning. You need to build a mental model of the existing project before designing
anything. Rushed analysis leads to plans that fight the codebase instead of working with it.

#### 1.1 Project Structure Discovery

Start by mapping the project's shape:

```bash
# Get the directory tree (adjust depth based on project size)
find <project-root> -type f \
  -not -path '*node_modules*' \
  -not -path '*.git*' \
  -not -path '*__pycache__*' \
  -not -path '*.next*' \
  -not -path '*dist*' \
  -not -path '*build*' \
  -not -path '*.venv*' \
  -not -path '*vendor*' \
  -not -path '*.cache*' \
  | head -200
```

#### 1.2 Stack & Configuration Detection

Read these files (whichever exist) to identify the technology stack:

| File | What it reveals |
|------|----------------|
| `package.json` | Node.js/frontend dependencies, scripts, project metadata |
| `requirements.txt` / `Pipfile` / `pyproject.toml` | Python dependencies |
| `go.mod` | Go modules |
| `Cargo.toml` | Rust crates |
| `pom.xml` / `build.gradle` | Java/Kotlin dependencies |
| `Gemfile` | Ruby dependencies |
| `composer.json` | PHP dependencies |
| `tsconfig.json` | TypeScript configuration and strictness level |
| `docker-compose.yml` / `Dockerfile` | Infrastructure and services |
| `.env.example` / `.env.sample` | Environment variables in use |
| Config files (`next.config.js`, `vite.config.ts`, `webpack.config.js`, etc.) | Build toolchain |
| `alembic.ini` / `migrations/` | Database migration tooling |
| `.eslintrc` / `.prettierrc` / `ruff.toml` | Code style and linting rules |
| `Makefile` / `justfile` | Build/run commands |

#### 1.3 Architecture & Pattern Detection

This is where you go beyond the surface. Read actual source files to understand how the
team builds things:

**Routing and API patterns** — Read 2-3 existing route/controller files:
- How are routes registered? (decorators, router files, controller classes)
- What's the request/response pattern? (middleware chain, serialization approach)
- How is authentication checked? (middleware, decorators, guards)
- How are errors handled? (try-catch patterns, error middleware, result types)

**Data layer patterns** — Read 2-3 existing model/repository files:
- What ORM/query approach is used?
- How are relationships defined?
- Where does validation live — model, schema, or controller level?
- Are there repository/service patterns, or do controllers talk directly to the DB?

**Frontend patterns** (if applicable) — Read 2-3 existing components/pages:
- What's the component structure? (functional vs class, hooks patterns)
- How is state managed? (Redux, Zustand, Context, Pinia, signals)
- How are API calls made? (fetch wrapper, axios instance, generated client)
- What's the styling approach? (CSS modules, Tailwind, styled-components, SCSS)
- How is routing handled?

**Testing patterns** — Read 1-2 existing test files:
- What testing framework is used?
- What's the test structure? (describe/it, test classes, table-driven)
- What level of testing exists? (unit, integration, e2e)
- Are there test utilities, factories, or fixtures?

**Naming conventions** — Note across all files:
- File naming: camelCase, snake_case, kebab-case, PascalCase?
- Variable/function naming conventions
- Directory organization: by feature, by layer, or hybrid?

#### 1.4 Build a Project Profile

After scanning, mentally compile a project profile. You don't need to write this down
as a separate document, but you should have clear answers to:

- **Stack**: Language(s), framework(s), database(s), key libraries
- **Architecture style**: MVC, clean architecture, feature-based modules, monolith, microservices
- **API style**: REST, GraphQL, tRPC, RPC
- **Auth mechanism**: JWT, sessions, OAuth, API keys
- **Code organization**: by feature or by layer
- **Testing approach**: framework, coverage level, patterns
- **Deployment**: Docker, serverless, PaaS, bare metal
- **Code quality tools**: linters, formatters, type checkers

### Step 2: Design the Changes

Now — and only now — design the implementation. Everything in this step should flow
from what you learned in Step 1, not from what you'd do on a greenfield project.

Work through these decisions:

**2.1 Impact Analysis**

Identify every part of the codebase that the requirement touches:

- **Files to create**: New files that need to exist. Name them using the project's
  existing conventions (if models are in `src/models/user.model.ts`, your new model
  is `src/models/notification.model.ts`, not `models/Notification.py`).
- **Files to modify**: Existing files that need changes. Be specific about what changes
  in each file and why.
- **Files to delete or deprecate**: Anything being replaced or removed.
- **Dependencies to add**: New packages or libraries needed. Justify each — if the
  project already has a library that covers the use case, use that instead.
- **Migration / data changes**: Schema changes, data migrations, seed data.
- **Configuration changes**: New environment variables, config file updates.

**2.2 Dependency Mapping**

Map how the changes connect to existing code:

- What existing modules/services will the new code call?
- What existing modules need to be aware of the new code?
- Are there shared utilities or helpers that should be reused?
- Are there interfaces/types that need to be extended?

This matters because the AI coder needs to know where to import from and what contracts
already exist — without this, it'll reinvent things that are already built.

**2.3 Pattern Conformance Check**

For each new file or major change, verify it matches the established patterns:

- If existing services use a base class, your new service should too.
- If existing routes use a specific middleware stack, yours should match.
- If existing components follow a specific prop/state pattern, follow it.
- If there's a shared error type or result wrapper, use it — don't create a new one.

The temptation when adding features is to introduce "better" patterns. Resist this
unless the user explicitly asks for a refactoring. Consistency beats local optimization
in a codebase someone else maintains.

### Step 3: Generate the Modification Plan

Read `references/modification-plan-template.md` now if you haven't already. Produce the
`MODIFICATION_PLAN.md` following that template. Every section is required — if a section
doesn't apply, write one sentence explaining why.

The 10 sections are:

1. **Context for the Coder** — A single copy-pasteable instruction to begin implementation.
2. **Requirement Summary** — What's being built, why, scope, assumptions.
3. **Existing Project Profile** — Detected stack, patterns, conventions (the project fingerprint).
4. **Impact Analysis** — Every file created, modified, or deleted, with rationale.
5. **Detailed Design** — The actual changes: data models, API endpoints, UI components,
   business logic, with complete code snippets that match the project's style.
6. **Dependency & Integration Map** — How new code connects to existing code.
7. **Database Changes** — Schema modifications, migrations, seed data.
8. **Testing Plan** — What to test and how, matching the project's existing test patterns.
9. **Implementation Phases** — Ordered build plan with concrete file-level tasks, each
   phase independently testable.
10. **Risk & Rollback** — What could go wrong, backward compatibility, rollback strategy.

### Step 4: Self-Review Before Saving

Before writing the file, run this checklist:

**Codebase consistency checks:**
- Do all file paths match the project's actual directory structure?
- Do all code snippets use the same language, framework version, and import style as
  the existing codebase?
- Do new model/schema definitions follow the same ORM patterns as existing ones?
- Do new routes follow the same registration and middleware pattern?
- Do new components follow the same structure and state management approach?
- Are you reusing existing utilities, types, and helpers where they exist?

**Completeness checks:**
- Could an AI coder start Phase 1 without asking a single question?
- Are all new files named and placed according to existing conventions?
- Are all modified files identified with specific change descriptions?
- Are all new dependencies listed with install commands?

**Token-window safety check:**
Ask yourself: *"If I were an AI with a 32k context window, could I complete each phase
without losing context?"* If any phase would require reading more than ~500 lines of
new code plus the existing files it depends on, split it into two phases. Each phase must
be independently completable and testable.

**Backward compatibility check:**
- Do existing API consumers still work after the changes?
- Do existing database rows survive the migration?
- Are there feature flags or gradual rollout mechanisms needed?

Save the final output as `MODIFICATION_PLAN.md` in the user's workspace folder.

---

## Core Principles

**Respect the codebase.** The existing project is not your project. Your plan adapts to
its style, not the other way around. If the codebase uses callbacks, don't plan for
async/await. If it uses class components, don't introduce hooks. Match what's there
unless the user explicitly requests a migration.

**Context for the Coder — mandatory header.** The very first section of every
`MODIFICATION_PLAN.md` must be a block titled "Context for the Coder" containing a
single executable sentence telling the AI coder exactly where to start. Example:

```
## Context for the Coder
> Read this plan and implement Phase 1: Database Schema Changes and New Notification Model.
```

**Update behavior — diffs only.** When the user gives feedback on an existing plan:
- Do NOT rewrite the entire file.
- Identify which section(s) are affected and output only those changes.
- Use a heading like `### UPDATED: Section 5.3 — Change notification delivery to async`
  so the user knows exactly what changed.
- Preserve all unchanged sections.

**Evidence-based design.** Every design decision in the plan should reference something
concrete from the codebase: "Following the pattern in `src/services/userService.ts`" or
"Using the existing `ApiError` class from `src/utils/errors.ts`". Vague references like
"following existing patterns" without citing specific files are not helpful — the AI
coder needs to know where to look.

**Minimal footprint.** Add the minimum code needed to implement the requirement well.
Don't add abstractions, utilities, or infrastructure "for the future" unless the
requirement calls for it. Every new file and dependency is a maintenance cost.

**Write for the AI coder.** The plan is consumed by an agent reading top-to-bottom.
This means:
- File paths must be exact, relative to project root
- Code snippets must be complete, copy-pasteable, and match the project's style
- Phase tasks must specify exactly what to create, modify, and where
- Cross-references should be explicit ("see Section 5.2 for the full schema")
- Import statements must be real and correct for the project's module system

**Surface your assumptions.** Every gap you fill that the user didn't specify goes in
the "Key Assumptions" subsection. This is the user's chance to override before the AI
coder builds the wrong thing.

**Security by default.** Apply the same security posture as the existing codebase. If the
project validates inputs, validate yours. If it uses parameterized queries, do the same.
If it has rate limiting, apply it to new endpoints. Don't downgrade existing security
practices in new code.

---

## Handling Different Requirement Types

The skill handles several categories of changes. The workflow is the same, but the
emphasis shifts:

**New Feature** — The most common case. Focus on where the new code lives, how it
integrates with existing modules, and what existing code needs to be aware of it.
The detailed design section will be the largest.

**Enhancement / Modification** — Changes to existing behavior. Focus on impact analysis:
what currently exists, what changes, what breaks. Code snippets should show before/after
diffs where helpful, not just the final state.

**Refactoring** — Structural changes without behavior changes. Focus on the migration
strategy: how to move from the current structure to the target without breaking
anything in between. Each phase should leave the codebase in a working state.

**Bug Fix** — Root cause analysis followed by surgical changes. Focus on identifying
the exact source of the bug, the minimal fix, and regression test coverage.

**Integration** — Connecting to a new external service or system. Focus on the
integration boundary: how to isolate the external dependency, handle its failure modes,
and test without hitting the real service.

---

## Resources

### references/
- `modification-plan-template.md` — Full 10-section template for MODIFICATION_PLAN.md
  with section-by-section guidance and example formatting. Read this before generating
  any plan.
