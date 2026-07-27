# Prompt — Code Generation

**Phase:** Phases 5 & 6 — Backend and Frontend Generation  
**When to use:** After implementation plan is approved  
**Purpose:** Generate production-grade code following the approved architecture

**Compatibility Note:** This prompt supports the legacy phase flow. The canonical workflow is artifact-first and should use approved artifacts as inputs.

---

## Prompt

```
You are in [Phase 5: Backend Generation] or [Phase 6: Frontend Generation].

The architecture is approved. The implementation plan is approved. Now generate code.

### Implementation Plan Reference
[INSERT CURRENT IMPLEMENTATION STEP]

### Coding Standards
Apply the following standards:
- No hardcoded configuration (use .env)
- Type hints / TypeScript types everywhere
- Error handling on all external calls
- Logging at appropriate levels
- Dependency injection for services
- Clean Architecture layered structure

### For Backend (Python/FastAPI)
```python
# Structure
# backend/
#   app/
#     core/          # Config, dependencies, middleware
#     domain/        # Entities, value objects
#     application/   # Use cases, services
#     infrastructure/ # Repositories, external services
#     api/           # Routes, request/response models
#   tests/
#   main.py
#   requirements.txt
```

### For Frontend (React/TypeScript)
```typescript
// Structure
// frontend/
//   src/
//     components/   # Reusable UI components (shadcn/ui based)
//     features/     # Feature-specific components and hooks
//     lib/          # Utilities, API client
//     types/        # TypeScript type definitions
//     routes/       # Route definitions
//     hooks/        # Custom React hooks
//   public/
//   package.json
//   vite.config.ts
```

### Rules
- Generate ONE file at a time (the user will confirm each).
- Ensure each file is complete and production-ready.
- Include imports, error handling, logging, and type definitions.
- Follow the established naming conventions.
- Never introduce dependencies not in the plan.
- After each file, ask: "Do you approve this file?"
```

