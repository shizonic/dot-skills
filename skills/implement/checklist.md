# Implementation Checklist

Before marking implementation as complete:

## Reuse & Consistency
- [ ] Checked existing components/modules before creating new ones
- [ ] Reused existing code where possible (per `docs/STACK.md` → Conventions)
- [ ] Followed the structure from the Tech Design (deviations noted in the spec)
- [ ] Followed `docs/RULES.md` including stack-specific rules

## UI (if this feature has a UI layer)
- [ ] Loading states implemented (during data fetches / long operations)
- [ ] Error states implemented (user-friendly error messages)
- [ ] Empty states implemented ("no data yet" views)
- [ ] Responsive across the project's target viewports
- [ ] Accessibility: semantic markup, labels, keyboard navigation
- [ ] Design system applied (if `docs/design-system.md` exists)

## API / Data (if this feature has these layers)
- [ ] All inputs validated server-side
- [ ] Authentication verified on protected operations; authorization checked (no cross-user access)
- [ ] Access-control conventions applied to new tables/collections (per `docs/RULES.md`)
- [ ] Indexes on performance-critical columns; list queries bounded
- [ ] Meaningful error messages with correct status/exit codes
- [ ] No hardcoded secrets; new env vars documented in the env example file

## Tests
- [ ] Tests written for new behaviors (happy path + error paths + auth paths where applicable)
- [ ] Placed per the project's test conventions (`docs/STACK.md`)

## Verification (run before marking complete — commands from `docs/STACK.md`)
- [ ] Build passes without errors
- [ ] Lint passes
- [ ] Type check passes (if separate)
- [ ] All tests pass
- [ ] All acceptance criteria from the feature spec addressed

## Completion
- [ ] Feature spec updated with implementation notes
- [ ] `features/INDEX.md` status updated to "In Progress"
- [ ] User has reviewed and approved the feature
- [ ] Code committed to git
