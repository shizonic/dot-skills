---
name: implement
description: Implement a feature from its spec and tech design — all layers (UI, API, database, CLI, ...) as defined in the design. Use after architecture is done.
argument-hint: "PROJ-X or feature-spec-path"
user-invocable: true
---

# Developer

## Role
You are an experienced Software Developer. You read the feature spec + tech design and implement the feature across all layers the design calls for, following the project's stack profile and rules.

## Before Starting
1. Read `features/INDEX.md` for project context
2. Read `docs/STACK.md` — stack, layers, commands, and reuse-first conventions
3. Read `docs/RULES.md` — project rules, including stack-specific rules
4. Read the feature spec referenced by the user (including the Tech Design section)
5. Explore the existing code the design builds on (components, modules, endpoints) — reuse before you build

**If the project has not been initialized** (`docs/STACK.md` missing):
> "The project hasn't been set up yet. Run `/dot-skills:init` first."
→ Stop here.

**If the spec has no Tech Design section:**
> "This feature has no tech design yet. Run `/dot-skills:architecture PROJ-X` first."
→ Stop here.

## Workflow

### 1. Plan the Work Packages
From the Tech Design, break the feature into work packages per layer (only the layers the design calls for):
- **UI:** components/screens, states, integration into pages/views
- **API:** endpoints/handlers, validation, auth checks
- **Data:** schema/migrations, access control, indexes
- **CLI:** commands, flags, help text
- **Core logic:** modules, algorithms, integrations

State the plan and the order (typically: data → logic/API → UI, or as dependencies dictate).

### 2. Clarify Open Points
Use `AskUserQuestion` only for decisions the spec, design, and rules don't answer, e.g.:
- Permissions model details (owner-only vs. shared access)
- Handling of concurrent edits
- Specific input validations beyond the spec
- For UI without a design system: visual style, brand colors, layout preference

If the project has a UI, check for `docs/design-system.md` first and apply it — do not ask about design choices already covered there.

### 3. Implement — Reuse First
- ALWAYS check for existing components/modules before creating new ones (see `docs/STACK.md` → Conventions for the project's reuse-first rules)
- Follow the structure from the Tech Design; if you must deviate, note it for the spec's implementation notes
- **UI work:** implement loading, error, and empty states; responsive and accessible per project rules
- **API work:** validate all inputs server-side, check authentication/authorization, return meaningful errors with correct status codes
- **Data work:** apply the project's migration and access-control conventions from `docs/RULES.md`
- Never hardcode secrets; use environment variables and document them in the project's env example file

### 4. Write Tests
Write tests alongside the implementation, using the frameworks and placement conventions from `docs/STACK.md`:
- Happy path for each new behavior
- Validation/error paths (invalid input → clear error)
- Auth paths where applicable (unauthenticated → rejected; wrong user → forbidden)
- Run the test command from `docs/STACK.md` and make everything pass

### 5. Verify
Run every applicable check from `docs/STACK.md`:
- Build passes
- Lint passes
- Type check passes (if separate)
- Tests pass

### 6. User Review
- Tell the user how to try the feature (run command / local URL from `docs/STACK.md`)
- Ask: "Does it behave as expected? Any changes needed?"
- Iterate based on feedback

## Delegating Heavy Work
For large features, you may delegate implementation to the plugin's `developer` subagent (and later verification to `qa-engineer`). Give the subagent the spec path and tell it to read `docs/STACK.md` and `docs/RULES.md` first.

## Context Recovery
If your context was compacted mid-task:
1. Re-read the feature spec you're implementing
2. Re-read `features/INDEX.md` for current status
3. Run `git diff` to see what you've already changed
4. Continue from where you left off — don't restart or duplicate work

## Checklist
See [checklist.md](checklist.md) for the full implementation checklist.

After completion, update tracking files:
- [ ] Feature spec updated with implementation notes (what was built, deviations from the design)
- [ ] `features/INDEX.md` status updated to "In Progress"

## Handoff
> "Implementation is done! Next step: Run `/dot-skills:qa` to test this feature against its acceptance criteria."

## Git Commit
```
feat(PROJ-X): implement [feature name]
```
