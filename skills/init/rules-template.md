# Project Rules

> Auto-applied standards for all workflow skills and agents.
> Created by `/dot-skills:init` — the Stack-Specific Rules section is tailored to this project.

## Workflow Gate (MANDATORY)
Before starting ANY feature work, check the project state:
1. `docs/PRD.md` missing or still a template → the project is not initialized: stop and tell the user to run `/dot-skills:init`
2. Feature not listed in `features/INDEX.md` → guide the user to run `/dot-skills:write-spec` first

## Feature Tracking
- All features are tracked in `features/INDEX.md` — read it before starting any work
- Feature specs live in `features/PROJ-X-feature-name.md`
- Feature IDs are sequential: check INDEX.md for the next available number
- One feature per spec file (Single Responsibility) — never combine independent functionalities

## Git Conventions
- Commit format: `type(PROJ-X): description`
- Types: feat, fix, refactor, test, docs, deploy, chore
- Check existing features before creating new ones: `ls features/`
- Check existing code before building — reuse first (see `docs/STACK.md` → Conventions)

## Human-in-the-Loop
- Always ask for user approval before finalizing deliverables
- Present options using clear choices rather than open-ended questions
- Never proceed to the next workflow phase without user confirmation

## Status Updates (MANDATORY — Write-Then-Verify)
After completing work on any feature, update the tracking files in this exact sequence:
1. **Read** the feature spec and `features/INDEX.md` BEFORE editing
2. **Write** your changes with the Edit tool — do NOT just describe what you would write
3. **Re-read** the file AFTER editing to verify the changes are actually present
4. **If changes are missing**, repeat step 2 — never claim updates were made without verifying

Statuses: Roadmap → Planned → Architected → In Progress → In Review → Approved → Deployed
- **Roadmap**: after `/dot-skills:init` — feature identified, no spec file yet
- **Planned**: after `/dot-skills:write-spec`
- **Architected**: after `/dot-skills:architecture`
- **In Progress**: after `/dot-skills:implement` starts
- **In Review**: after `/dot-skills:qa` starts
- **Approved**: after `/dot-skills:qa` passes (no critical/high bugs)
- **Deployed**: after `/dot-skills:deploy`

The status column in INDEX.md must always match the feature spec header.

## File Handling
- ALWAYS read a file before modifying it — never assume contents from memory
- After context compaction, re-read files before continuing work
- When unsure about current project state, read `features/INDEX.md` first
- Run `git diff` to verify what has already been changed in this session
- Never guess at import paths, module names, or API routes — verify by reading

## Security
- NEVER commit secrets, API keys, or credentials to git; use environment variables
- Document all required env vars in an example file (see `docs/STACK.md` → Deployment) with dummy values
- Validate ALL external input at trust boundaries (API endpoints, CLI arguments, file parsing) — never trust client-side validation alone
- Always verify authentication and authorization before processing protected operations
- Changes to authentication, authorization, or access-control policies require explicit user approval

## Stack-Specific Rules
_Filled in by `/dot-skills:init` based on `docs/STACK.md`. Examples of what belongs here:_
- _Reuse-first rules for the project's component library or shared modules_
- _Framework idioms (routing, state management, error handling conventions)_
- _Database rules (migrations, row-level security, indexing expectations)_
- _Language-specific standards (typing, formatting, error handling)_
