# dot-skills

A stack-agnostic, feature-driven development workflow for Claude Code, installable as a plugin.

It structures work into phases — PRD → feature spec → architecture → implementation → QA → deployment — with all state tracked in markdown files inside your project, not in conversation memory. Works with any stack (web apps, CLIs, libraries, services) and with both new and existing codebases.

Generalized from [alexpeclub/ai-coding-starter-kit](https://github.com/alexpeclub/ai-coding-starter-kit) (MIT), which is bound to Next.js/Supabase/Vercel. This plugin replaces the hardcoded stack with a per-project stack profile.

## Installation

```
/plugin marketplace add shizonic/dot-skills
/plugin install dot-skills@dot-skills
```

For local development:

```bash
claude --plugin-dir /path/to/dot-skills
```

## Workflow

| Skill | Phase | What it does |
|-------|-------|--------------|
| `/dot-skills:init` | Setup | Detects the stack of an existing codebase (or interviews for a new one), then creates PRD, stack profile, project rules, and a prioritized feature map. Run once. |
| `/dot-skills:write-spec` | Requirements | Interviews you feature-by-feature and writes a testable spec: user stories, Given/When/Then acceptance criteria, edge cases, out-of-scope, decision log. |
| `/dot-skills:refine` | Requirements | Revisits an existing spec — update it, close gaps found during implementation, or challenge it from first principles. |
| `/dot-skills:architecture` | Design | PM-friendly technical design for a feature: structure tree, plain-language data model, justified tech decisions. No code. |
| `/dot-skills:implement` | Build | Implements the feature across all layers the design calls for (UI, API, data, CLI), reuse-first, with tests and full verification. |
| `/dot-skills:qa` | Test | Tests every acceptance criterion, hunts edge cases, runs a red-team security audit, writes regression tests, and makes the production-ready call. |
| `/dot-skills:deploy` | Ship | Pre-deploy checks, deployment or release per your stack profile, post-deploy verification, rollback path, bookkeeping. |
| `/dot-skills:status` | Anytime | Tells you where you are in the workflow and the exact next command. |

Two subagents (`developer`, `qa-engineer`) are available for delegating heavy implementation or verification work.

## Files created in your project

`/dot-skills:init` establishes four files that every other skill reads:

```
docs/
  PRD.md            Product vision, target users, roadmap, non-goals
  STACK.md          Stack profile: layers, build/test/lint/run commands,
                    conventions, deployment target — the single source of
                    truth that makes the workflow stack-agnostic
  RULES.md          Project rules: workflow gates, tracking discipline,
                    security rules, plus stack-specific rules
features/
  INDEX.md          Feature index with status pipeline:
                    Roadmap → Planned → Architected → In Progress
                    → In Review → Approved → Deployed
  PROJ-X-*.md       One spec per feature; architecture, QA results, and
                    deployment info accumulate in the same file
```

## Principles

- **State lives in files, not in chat.** Every skill reads `features/INDEX.md` at start and updates it when done, with a write-then-verify discipline.
- **Grill-me interviews.** Spec skills ask one question at a time, always with a recommended answer, and stop only at full clarity.
- **Human-in-the-loop.** Every phase ends with user review; handoffs are suggested, never automatic.
- **Role separation.** Specs never contain code, architecture never implements, QA never fixes.
- **Reuse first.** Existing components and modules are checked before anything new is built.

## Recommended permissions

Plugins can't ship permission settings, so add these to your project's `.claude/settings.json` if you want them:

```json
{
  "permissions": {
    "deny": [
      "Bash(git push --force:*)",
      "Bash(git push -f:*)",
      "Read(**/.env*)",
      "Read(**/*.pem)",
      "Read(**/*.key)",
      "Read(**/secrets/**)",
      "Read(**/credentials/**)",
      "Read(**/.aws/**)",
      "Read(**/.ssh/**)",
      "Edit(**/.env*)",
      "Edit(**/secrets/**)",
      "Edit(**/.ssh/**)"
    ]
  }
}
```

## License

MIT
