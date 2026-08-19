# Stack Profile

> Single source of truth for how this project is built, tested, and shipped.
> Every workflow skill reads this file instead of assuming a stack.
> Created by `/dot-skills:init` — keep it up to date when the stack changes.

## Overview
- **Project type:** _web app | CLI | library | service | mobile | ..._
- **Language(s):** _e.g. TypeScript, Python, Go_
- **Framework(s):** _e.g. Next.js, FastAPI, none_

## Layers
_Which of these exist in this project? Delete the ones that don't apply._
- **UI:** _yes/no — framework, component library, styling approach_
- **API:** _yes/no — style (REST, GraphQL, RPC), where routes live_
- **Database:** _yes/no — technology, migration approach, access-control model_
- **CLI:** _yes/no — entry point, argument parsing_
- **Background jobs:** _yes/no_

## Commands
| Purpose | Command |
|---------|---------|
| Install dependencies | _e.g. `npm install`_ |
| Run locally | _e.g. `npm run dev` (localhost:3000)_ |
| Build | _e.g. `npm run build`_ |
| Lint | _e.g. `npm run lint`_ |
| Type check | _e.g. `npm run typecheck` or part of build_ |
| Unit/integration tests | _e.g. `npm test`_ |
| E2E tests | _e.g. `npm run test:e2e`, or "none"_ |

## Conventions
- **Source layout:** _where code lives, how modules are organized_
- **Test placement:** _e.g. co-located `*.test.ts` next to source; E2E in `tests/`_
- **Reuse-first:** _existing component library / shared modules that must be used instead of reimplementing (e.g. "shadcn/ui components in `src/components/ui/` — never recreate")_

## Deployment
- **Target:** _e.g. Vercel, Docker + VPS, package registry, app store, "not deployed"_
- **Method:** _how a deploy/release happens (auto-deploy on push, manual command, CI pipeline)_
- **Environment variables:** _where they are documented (e.g. `.env.example`) and where they are set in production_
