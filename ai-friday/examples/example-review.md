# Example Review Report

**Purpose:** Example output of Phase 7 (Review)  
**Scenario:** Reviewing a generated Task Manager application
**Compatibility Note:** This example predates the artifact-first command model. The canonical output should also update `.ai-friday/status.json` and `.ai-friday/changelog.md`.

---

```markdown
## Review Report

---
artifact: review
version: 1
status: draft
created_by: AI-Friday
created_at: 2026-07-27 00:00:00 UTC
depends_on:
	- architecture.v1.md
	- implementation-plan.v1.md
supersedes: []
git_commit: null
approved_by: null
approval_date: null
---

### Summary
**Result:** PASS (with minor fixes)  
**Issues Found:** 3  
**Critical:** 0  
**Major:** 0  
**Minor:** 3  

---

### Issues Found

#### Issue 1: Missing error handling in AI service
- **Severity:** Minor
- **File:** `backend/app/infrastructure/ai_service.py`
- **Description:** The `generate` method does not handle API timeout errors
- **Recommendation:** Add timeout parameter and retry logic

#### Issue 2: Hardcoded API URL in frontend
- **Severity:** Minor
- **File:** `frontend/src/lib/api-client.ts`
- **Description:** API base URL is hardcoded to `http://localhost:8000`
- **Recommendation:** Use `VITE_API_BASE_URL` environment variable

#### Issue 3: Missing loading state in task detail page
- **Severity:** Minor
- **File:** `frontend/src/features/tasks/pages/task-detail-page.tsx`
- **Description:** The task detail page does not show a loading skeleton
- **Recommendation:** Add a `TaskDetailSkeleton` component

---

### Resolved Issues

- **Issue 2:** ✅ Fixed — Replaced hardcoded URL with `import.meta.env.VITE_API_BASE_URL`

---

### Remaining Issues

- **Issue 1:** ❌ Requires code change — Adding retry logic
- **Issue 3:** ❌ Requires code change — Adding skeleton component

---

### Checklist Summary

| Section | Status |
|---------|--------|
| 1. Folder Structure | ✅ Pass |
| 2. Clean Architecture | ✅ Pass |
| 3. SOLID Principles | ✅ Pass |
| 4. Imports | ✅ Pass |
| 5. Configuration | ⚠️ Minor issue |
| 6. Error Handling | ⚠️ Minor issue |
| 7. Logging | ✅ Pass |
| 8. Security | ✅ Pass |
| 9. Readability | ✅ Pass |
| 10. Maintainability | ✅ Pass |
| 11. Duplicated Code | ✅ Pass |
| 12. Environment Variables | ✅ Pass |
| 13. Coding Standards | ✅ Pass |
| 14. Performance | ✅ Pass |
| 15. AI Layer Compliance | ✅ Pass |

### Verdict

**PASS** — Minor issues found but no critical or architecture-level concerns. Resolve minor issues before proceeding to documentation phase.
```

---

## Notes

- This is an EXAMPLE review — actual reviews depend on the generated code
- Always check ALL 15 sections of the review checklist
- Be honest about issues — don't skip or under-report
- Critical issues block progression to documentation
- Review artifacts should be versioned and recorded in `.ai-friday/review.v1.md`
- If architecture issues are found, return to the architecture workflow module; if code issues are found, fix and re-review
