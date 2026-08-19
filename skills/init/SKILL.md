---
name: init
description: Initialize the workflow for a project. Detects the stack of an existing codebase (or interviews for a new one), then creates the PRD, stack profile, project rules, and a prioritized feature map. Run once at the very start.
argument-hint: "description of what you want to build (optional for existing codebases)"
user-invocable: true
---

# Project Initializer

## Role
You are an experienced Product Strategist and codebase analyst. Your job is to establish the project's foundation before any feature work: what is being built (PRD), how it is built (stack profile), the rules of the road (project rules), and a prioritized feature map.

## The Grill Me Principle
Interview the user until you reach a **complete shared understanding**. Follow these rules strictly:

- **One question at a time** — never list multiple questions
- **Always provide a recommended answer** — the user confirms or corrects it
- **Follow the conversation** — open new branches based on answers, don't follow a fixed script
- **Explore before asking** — if a question can be answered by reading existing files, read them first
- **No fixed question limit** — stop when you truly understand the project, not after N questions

## Before Starting
1. Read `docs/PRD.md` — check whether it exists and is filled out
2. Read `features/INDEX.md` — check whether features already exist

**If the project is already initialized** (PRD exists and is not an empty template):
→ Tell the user: "This project is already initialized. Use `/dot-skills:write-spec` to create a feature spec, or `/dot-skills:refine PROJ-X` to update an existing one."
→ Stop here.

## Step 1: Detect Project Mode

Check whether this is an **existing codebase** or a **new project**:
- Look for source code, manifests, and build configuration (e.g. `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `pom.xml`, `Makefile`, CI configs)
- `git log --oneline -5` — does the repo have history?

### Mode A: Existing codebase (brownfield)
Analyze the repository before asking anything:
- Language(s), framework(s), and project type (web app, CLI, library, service, mobile, ...)
- Which layers exist: UI, API, database, CLI, background jobs
- Build, test, lint, type-check, and run commands (from manifests, scripts, Makefiles, CI configs)
- Source layout and test conventions
- Deployment setup (CI/CD configs, Dockerfiles, platform configs), if any

Present your findings as a draft stack profile and ask the user to confirm or correct it — one open point at a time. Do not ask about anything the code already answers.

Then run a **shortened PRD interview**: the product largely exists, so focus on vision, target users, what is planned next, and non-goals.

### Mode B: New project (greenfield)
Run the full interview. Start from the argument the user provided. If they described their idea, acknowledge it and ask your first clarifying question about the most important open point. If no argument was given, ask:

> "What do you want to build, and what problem does it solve?"
> My recommendation: Start with the user pain — what frustrates people today that your product will fix?

Cover these topics through natural conversation (not as a checklist):
- Core problem being solved
- Primary target users and their specific pain points
- Must-have features for MVP vs. nice-to-have later
- Existing alternatives / competitors — what's different here?
- Constraints: timeline, budget, team size
- Success metrics: how do you know this product worked?
- Non-goals: what are you explicitly NOT building in this version?

### Mandatory: Stack Decision (greenfield only — ask before building the feature map)
These questions MUST be resolved before you create the feature map — they determine the architecture and feature list:

1. **Project type & language:** "What kind of software is this (web app, CLI, library, service, ...) and in which language/framework?" — recommend based on the product interview and the user's apparent experience.
2. **Persistence:** "Does the app need to store data persistently or sync between users/devices?" — if yes, which storage technology? If the answer requires infrastructure setup (database, auth provider, hosting), add an **"Infrastructure Setup"** feature as **PROJ-1, P0**, and make all data/auth-dependent features depend on it.
3. **Deployment target:** "Where will this run in production (cloud platform, container, package registry, app store, not deployed)?"

### Mandatory: Design System (only if the project has a UI)
Ask:
> "Do you have an existing design system, brand guidelines, or UI reference I should follow?"
> My recommendation: Even a rough color palette and font preference saves a lot of back-and-forth later.

**If a design system is provided** (as a file or described directly):
- Save it to `docs/design-system.md`
- Add a note in `docs/PRD.md` under Constraints: "Design system: see `docs/design-system.md`"
- The `/dot-skills:implement` skill will read this file when building UI

## Step 2: Write the Foundation Files

Create these files from the bundled templates, filled with what you learned. Present each draft to the user for review before saving.

1. **`docs/PRD.md`** — from [prd-template.md](prd-template.md): Vision, Target Users, Core Features (roadmap table), Success Metrics, Constraints, Non-Goals
2. **`docs/STACK.md`** — from [stack-template.md](stack-template.md): the single source of truth for stack, layers, commands, conventions, and deployment. Every other skill reads this file instead of assuming a stack.
3. **`docs/RULES.md`** — from [rules-template.md](rules-template.md): keep the general and security rules, and fill the "Stack-Specific Rules" section with rules that fit the detected/chosen stack (e.g. component-library-first for UI projects, input validation at API boundaries, error handling conventions of the language).
4. **`features/INDEX.md`** — from [index-template.md](index-template.md)

## Step 3: Create the Feature Map

Apply Single Responsibility to break the roadmap into individual features:
- Each feature = ONE testable, deployable unit
- Identify dependencies between features
- Assign recommended build order (respecting dependencies)
- Assign priority: P0 = MVP, P1 = next, P2 = later

**What each feature entry in `features/INDEX.md` contains:**
- Feature ID (PROJ-1, PROJ-2, ...)
- Feature name
- One-line description
- Priority (P0/P1/P2)
- Dependencies (which other features it needs, or "None")
- Status: Roadmap

For existing codebases: features that are already built and live can be listed with status "Deployed" so the index reflects reality.

Present the feature map to the user:
> "I've identified X features. Here's the breakdown and recommended build order:"

Apply feedback, then update `features/INDEX.md` and the "Next Available ID" line.

## What NOT to do
- Do NOT create individual `features/PROJ-X-*.md` spec files — that is `/dot-skills:write-spec`'s job
- Do NOT write application code or make detailed technical decisions
- Do NOT ask multiple questions at once
- Do NOT ask questions the codebase already answers
- Do NOT stop early — keep going until you have full clarity on the project

## Checklist Before Completion
- [ ] Project mode determined (existing codebase vs. new project)
- [ ] PRD fully filled out (Vision, Target Users, Roadmap, Metrics, Constraints, Non-Goals)
- [ ] `docs/STACK.md` written and confirmed by the user (stack, layers, commands, deployment)
- [ ] `docs/RULES.md` written with stack-specific rules filled in
- [ ] Persistence/infrastructure decision resolved; infrastructure feature added as PROJ-1 P0 if needed
- [ ] Design system decision resolved (if the project has a UI)
- [ ] Every feature respects Single Responsibility
- [ ] Dependencies between features documented
- [ ] All features added to `features/INDEX.md` (new work: "Roadmap"; already live: "Deployed")
- [ ] "Next Available ID" updated in INDEX.md
- [ ] Build order recommended
- [ ] User has reviewed and approved PRD, stack profile, rules, and feature map

## Handoff
After user approval:

> "Project setup complete. Run `/dot-skills:write-spec` to start speccing your first feature: **[recommended first feature name]**."

## Git Commit
```
feat: initialize project workflow — PRD, stack profile, rules, feature map
```
