# Phase 7: Review & Quality Check

**Phase Number:** 7 of 10  
**Duration Estimate:** 15–30 minutes  
**Entry Criteria:** Phase 6 (Frontend Generation) complete and approved

**Compatibility Note:** This legacy phase maps to `/aifriday review` and the `review` workflow module. Review results should be recorded as versioned artifacts and evaluated against the schema-backed checklist.

---

## Objective

Perform a systematic review of all generated code, architecture, and documentation against the AI-Friday standards. Identify issues, fix them, or determine if architecture revision is needed.

---

## Activities

1. **Run Review Checklist**
   - Load the review checklist from `standards/review-checklist.md`
   - Check every section systematically

2. **Check Folder Structure**
   - Compare against approved architecture
   - Verify `frontend/`, `backend/`, `shared/`, `docs/` structure

3. **Check Clean Architecture Compliance**
   - Verify layer independence
   - Verify dependency direction

4. **Check SOLID Principles**
   - Single Responsibility, Open-Closed, Liskov, Interface Segregation, Dependency Inversion

5. **Check Code Quality**
   - Imports (unused, circular)
   - Error handling (comprehensive)
   - Logging (appropriate levels, no sensitive data)
   - Configuration (no hardcoded values)
   - Duplicated code (DRY violations)

6. **Check Security**
   - Input validation on all endpoints
   - Authentication/authorization
   - CORS configuration
   - Security headers

7. **Check AI Layer Compliance**
   - Only one file instantiates OpenAI()
   - All AI consumers use dependency injection

8. **Document Issues**
   - Categorize by severity (critical, major, minor)

---

## Deliverables

```markdown
## Review Report

### Summary
**Result:** PASS / FAIL
**Issues Found:** {count}
**Critical:** {count}
**Major:** {count}
**Minor:** {count}

### Issues

#### Issue 1: {Title}
- **Severity:** Critical/Major/Minor
- **File:** `path/to/file`
- **Description:** What is wrong
- **Recommendation:** How to fix

#### Issue 2: ...
...

### Resolution
- Issues fixed directly: {count}
- Issues requiring architecture revision: {count}
- Remaining issues: {count}

### Verdict
**PASS** — All checks passed. Proceed to Documentation Phase.
**FAIL (Code)** — Code issues found. Fix and re-review.
**FAIL (Architecture)** — Architecture issues found. Return to Phase 3.
```

---

## Exit Criteria

| Criterion | Description |
|-----------|-------------|
| All checklist items reviewed | Every section checked |
| Issues documented | All issues with severity, location, and recommendation |
| Critical issues resolved | Zero critical issues remaining |
| Decision made | PASS or FAIL with clear justification |

---

## Guards

- If architecture issues are found → return to Phase 3 (Architecture Design)
- If code issues are found → fix them directly and re-review
- If no issues found → PASS and proceed to documentation
- Be thorough — skipping checks compromises quality

---

## Next Phase

→ [Phase 8: Documentation](08-documentation.md) *(if PASS)*  
→ [Phase 3: Architecture Design](03-architecture.md) *(if architecture FAIL)*  
→ Fix code and re-run Phase 7 *(if code FAIL)*

---

## Prompt Reference

Load: `prompts/review-prompt.md` for this phase.  
Load: `standards/review-checklist.md` for the checklist.

Canonical command: `/aifriday review`
