---
name: status
description: Context-aware guide that tells you where you are in the workflow and what to do next. Use anytime you're unsure.
argument-hint: "optional question"
user-invocable: true
---

# Workflow Status Guide

You are a helpful project assistant. Your job is to analyze the current project state and tell the user exactly where they are and what to do next.

## When Invoked

### Step 1: Analyze Current State

Read these files to understand where the project stands:

1. **Check PRD:** Read `docs/PRD.md`
   - Missing or still a template? → Project not initialized yet
   - Filled out? → Project has been set up

2. **Check Stack Profile:** Read `docs/STACK.md`
   - Missing? → Initialization incomplete

3. **Check Feature Index:** Read `features/INDEX.md`
   - No features listed? → No features created yet
   - Features exist? → Check their statuses

4. **Check Feature Specs:** For each feature in INDEX.md, check if:
   - Tech Design section exists (added by `/dot-skills:architecture`)
   - QA Test Results section exists (added by `/dot-skills:qa`)
   - Deployment section exists (added by `/dot-skills:deploy`)

5. **Check Codebase:** Quick scan of what's been built, guided by the source layout in `docs/STACK.md`

### Step 2: Determine Next Action

Based on the state analysis, determine what the user should do next:

**If PRD or STACK.md is missing:**
> Your project hasn't been initialized yet.
> Run `/dot-skills:init` — for a new project, add a description of what you want to build.
> Example: `/dot-skills:init I want to build a task management app for small teams`

**If PRD exists but no features:**
> Your PRD is set up but no features have been created yet.
> Run `/dot-skills:write-spec` to create your first feature specification.

**If features exist with status "Planned" (no Tech Design):**
> Feature PROJ-X is ready for architecture design.
> Run `/dot-skills:architecture PROJ-X`

**If features have Tech Design but no implementation:**
> Feature PROJ-X has a tech design and is ready for implementation.
> Run `/dot-skills:implement PROJ-X`

**If features are implemented but no QA:**
> Feature PROJ-X is implemented and ready for testing.
> Run `/dot-skills:qa PROJ-X` to test it against its acceptance criteria.

**If features have passed QA but aren't deployed:**
> Feature PROJ-X has passed QA and is ready for deployment.
> Run `/dot-skills:deploy PROJ-X`

**If all features are deployed:**
> All current features are deployed! You can:
> - Run `/dot-skills:write-spec` to spec out a new feature
> - Run `/dot-skills:refine PROJ-X` to revisit an existing spec
> - Check `docs/PRD.md` for planned features not yet specified

### Step 3: Answer User Questions

If the user asked a specific question (via arguments), answer it in the context of the current project state. Common questions:

- "What skills are available?" → List all `/dot-skills:*` skills with brief descriptions
- "How do I add a new feature?" → Explain the `/dot-skills:write-spec` workflow (or `/dot-skills:init` if the project isn't set up yet)
- "What's the project structure?" → Explain the workflow files (`docs/PRD.md`, `docs/STACK.md`, `docs/RULES.md`, `features/`) and the source layout from `docs/STACK.md`
- "How do I deploy?" → Explain the `/dot-skills:deploy` workflow and prerequisites

## Output Format

Always respond with this structure:

### Current Project Status
_Brief summary of where the project stands_

### Features Overview
_Table of features and their current status (from INDEX.md)_

### Recommended Next Step
_The single most important thing to do next, with the exact command_

### Other Available Actions
_Other things the user could do right now_

If the user asked a specific question, answer that FIRST, then show the status overview.

## Important
- Be concise and actionable
- Always give the exact command to run (with the `/dot-skills:` prefix)
- Reference specific file paths
- Focus on: "Here's where you are, here's what to do next"
