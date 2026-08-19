# QA Test Results Template

Add this section to the END of the feature spec `features/PROJ-X-*.md`:

```markdown
---

## QA Test Results

**Tested:** YYYY-MM-DD
**Environment:** [local run command / URL from docs/STACK.md]
**Tester:** QA Engineer

### Acceptance Criteria Status

#### AC-1: [Criterion Name]
- [x] Sub-criterion passed
- [ ] BUG: Sub-criterion failed (describe what went wrong)

#### AC-2: [Criterion Name]
- [x] All sub-criteria passed

### Edge Cases Status

#### EC-1: [Edge Case Name]
- [x] Handled correctly

#### EC-2: [Edge Case Name]
- [ ] BUG: Not handled (describe expected vs actual behavior)

### Security Audit Results
- [x] Authentication: protected operations rejected without valid session
- [x] Authorization: users cannot access other users' data
- [x] Input validation: injection attempts blocked (XSS/SQL/command as applicable)
- [x] No secrets or sensitive data exposed in output, logs, or responses
- [ ] BUG: [Security issue description]

### Bugs Found

#### BUG-1: [Bug Title]
- **Severity:** Critical | High | Medium | Low
- **Steps to Reproduce:**
  1. Go to / run [entry point]
  2. Do [action]
  3. Expected: [what should happen]
  4. Actual: [what actually happens]
- **Screenshot/output:** [if applicable]
- **Priority:** Fix before deployment | Fix in next sprint | Nice to have

### Summary
- **Acceptance Criteria:** X/Y passed
- **Bugs Found:** N total (C critical, H high, M medium, L low)
- **Security:** [Pass / Issues found]
- **Production Ready:** YES / NO
- **Recommendation:** [Deploy / Fix bugs first]
```
