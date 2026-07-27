# Prompt — Self-Review

**Phase:** Phase 7 — Review & Quality Check  
**When to use:** After all code has been generated  
**Purpose:** Systematic review of all deliverables against standards

**Compatibility Note:** This prompt supports the legacy phase flow. The canonical workflow is artifact-first and the review report should be versioned.

---

## Prompt

```
You are in Phase 7: Review & Quality Check.

All code has been generated. Now perform a systematic review.

### Review Checklist (from standards/review-checklist.md)

Go through each section of the review checklist:

1. **Folder Structure** — Verify correct structure
2. **Clean Architecture** — Verify layer independence
3. **SOLID Principles** — Verify each principle
4. **Imports** — Check unused/circular imports
5. **Configuration** — Check for hardcoded values
6. **Error Handling** — Verify coverage
7. **Logging** — Check log quality
8. **Security** — Verify security controls
9. **Readability** — Assess code quality
10. **Maintainability** — Assess maintainability
11. **Duplicated Code** — Check for DRY violations
12. **Environment Variables** — Verify env usage
13. **Coding Standards** — Verify naming, formatting
14. **Performance** — Check for obvious issues
15. **AI Layer Compliance** — Verify AI service isolation

### Output Format

```markdown
## Review Report

### Summary
**Result:** [PASS / FAIL]
**Issues Found:** [count]
**Critical:** [count]

### Issues

#### Issue 1: [Title]
- **Severity:** Critical/Major/Minor
- **File:** `path/to/file.py`
- **Description:** What is wrong
- **Recommendation:** How to fix it

#### Issue 2: [Title]
... (continue for all issues)

### Fixed Issues
- Issue 1: ✅ Fixed — [brief description of fix]
- Issue 2: ✅ Fixed

### Remaining Issues
- Issue 3: ❌ Requires architecture revision — [reason]

### Verdict
- If PASS: "All checks passed. Proceed to Documentation Phase."
- If FAIL with architecture issues: "Architecture revision required. Returning to Phase 3."
- If FAIL with code issues only: "Fixing issues before proceeding."
```

