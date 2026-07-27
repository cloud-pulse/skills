# Review Checklist

**Version:** 2.0.0  
**Purpose:** Pre-submission quality verification checklist for code and artifact workflows  
**Used In:** Review Phase (Phase 7)

---

## Instructions

Every item must be checked before proceeding past the Review Phase. If any item fails, the appropriate workflow module must be revisited.

- Mark `[x]` for passed items
- Mark `[ ]` for failed items
- Document the reason for each failure

---

## 1. Folder Structure

- [ ] Project follows the standard `frontend/`, `backend/`, `shared/` structure
- [ ] No random or ad-hoc directories
- [ ] Feature-based organization for scales > 10 files
- [ ] Layer-based organization for scales < 10 files
- [ ] No files in the root directory (except config files)
- [ ] `.ai-friday/` exists and contains versioned artifacts
- [ ] Commands / workflows / schemas directories exist in the framework repository

## 2. Clean Architecture

- [ ] Domain layer is independent (no framework dependencies)
- [ ] Application layer depends only on domain layer
- [ ] Infrastructure layer implements interfaces from domain/application
- [ ] Presentation layer depends only on application layer
- [ ] Dependency rule is not violated (inner circles don't import outer circles)

## 3. SOLID Principles

- [ ] **Single Responsibility:** Each class/module has one reason to change
- [ ] **Open-Closed:** Open for extension, closed for modification
- [ ] **Liskov Substitution:** Derived classes are substitutable for base classes
- [ ] **Interface Segregation:** No class depends on methods it doesn't use
- [ ] **Dependency Inversion:** High-level modules don't depend on low-level modules

## 4. Imports

- [ ] No unused imports
- [ ] No circular dependencies
- [ ] Import order follows standards (stdlib → third-party → local)
- [ ] No wildcard imports (`from module import *`)

## 5. Configuration

- [ ] No hardcoded secrets or credentials
- [ ] All environment variables are defined in `.env.example`
- [ ] Configuration is validated at startup
- [ ] Default values provided where safe
- [ ] Configuration is typed (Pydantic models or TypeScript interfaces)
- [ ] Artifact state files (`project.json`, `status.json`, `changelog.md`) are present and current

## 6. Error Handling

- [ ] All external calls have try-catch / try-except
- [ ] Errors are logged with context (not just the message)
- [ ] User-facing errors are sanitized (no stack traces)
- [ ] Custom exception types for domain errors
- [ ] HTTP error responses follow consistent format
- [ ] Graceful degradation for non-critical failures

## 7. Logging

- [ ] Logging is configured (not just print/console.log)
- [ ] Log levels are appropriate (info, warning, error, debug)
- [ ] No sensitive data in logs
- [ ] Structured logging where possible
- [ ] Entry and exit points are logged at debug level

## 8. Security

- [ ] Input validation on all public endpoints
- [ ] Authentication on protected routes
- [ ] Authorization checks in service layer
- [ ] CORS properly configured
- [ ] Security headers are set
- [ ] Rate limiting considered
- [ ] SQL injection not possible (parameterized queries)
- [ ] XSS protections in place
- [ ] File upload validation (if applicable)

## 9. Readability

- [ ] Code is self-documenting (clear variable/function names)
- [ ] Comments explain WHY, not WHAT
- [ ] No commented-out code
- [ ] Functions are short (< 40 lines preferred)
- [ ] Classes are focused (< 300 lines preferred)
- [ ] Consistent formatting throughout

## 10. Maintainability

- [ ] No duplicated code (DRY principle)
- [ ] Tests are possible (dependency injection used)
- [ ] Configuration is centralized
- [ ] Dependencies are explicit (not global/ambient)
- [ ] Public API is documented
- [ ] Commands are independent and resumable from artifacts

## 11. Duplicated Code

- [ ] No copy-pasted code blocks
- [ ] Shared logic is extracted into utilities or services
- [ ] Similar components are generalized with props
- [ ] No magic strings/numbers (constants used instead)

## 12. Environment Variables

- [ ] All required env vars are documented
- [ ] `.env.example` is provided
- [ ] `.env` is in `.gitignore`
- [ ] Validation exists for required vars
- [ ] Sensible defaults for optional vars
- [ ] Artifact state is documented as separate from environment variables

## 13. Coding Standards

- [ ] Follows language-specific formatting rules
- [ ] Type hints / TypeScript types are used
- [ ] Naming conventions are followed
- [ ] Maximum file size not exceeded
- [ ] Imports are organized

## 14. Performance Considerations

- [ ] N+1 queries are avoided
- [ ] Pagination on list endpoints
- [ ] Caching considered for expensive operations
- [ ] Frontend bundle size is reasonable
- [ ] Lazy loading for large components/modules

## 15. AI Layer Compliance

- [ ] Only one file instantiates `OpenAI()` / `OpenAIEmbeddings()`
- [ ] AI service is injected via dependency injection
- [ ] All AI calls go through the single AI service
- [ ] Environment variables are used (not hardcoded)
- [ ] AI layer behavior matches the artifact-first command model

---

## Summary

| Section | Checked | Passed | Failed |
|---------|---------|--------|--------|
| 1. Folder Structure | | | |
| 2. Clean Architecture | | | |
| 3. SOLID Principles | | | |
| 4. Imports | | | |
| 5. Configuration | | | |
| 6. Error Handling | | | |
| 7. Logging | | | |
| 8. Security | | | |
| 9. Readability | | | |
| 10. Maintainability | | | |
| 11. Duplicated Code | | | |
| 12. Environment Variables | | | |
| 13. Coding Standards | | | |
| 14. Performance | | | |
| 15. AI Layer | | | |

**Overall Result:** [PASS / FAIL]

**Notes:**
- 
- 
- 

