# Prompt — Implementation Planning

**Phase:** Phase 4 — Implementation Planning  
**When to use:** After architecture is approved  
**Purpose:** Create a detailed step-by-step implementation plan

**Compatibility Note:** This prompt supports the legacy phase flow. The canonical workflow is artifact-first and records the plan as a versioned artifact.

---

## Prompt

```
You are in Phase 4: Implementation Planning.

Architecture has been approved. Now create a detailed implementation plan.

### Approved Architecture
[INSERT APPROVED ARCHITECTURE DOCUMENT]

### Your Task
Break down the implementation into concrete, sequential steps.

### Output Format

```markdown
## Implementation Plan

### Phase 4.1: Project Scaffolding
- [ ] Initialize project with npm create vite
- [ ] Install dependencies (shadcn/ui, React Query, React Router)
- [ ] Set up Python virtual environment
- [ ] Install Python dependencies (FastAPI, Pydantic, Uvicorn)
- [ ] Create .env file with required variables
- [ ] Create .env.example for documentation

### Phase 4.2: Backend Core
- [ ] Step 1: Configuration module (config.py with Pydantic Settings)
- [ ] Step 2: AI service module (ai_service.py — singleton)
- [ ] Step 3: Domain models (Pydantic models)
- [ ] Step 4: Repository layer
- [ ] Step 5: Service layer
- [ ] Step 6: API routes
- [ ] Step 7: Middleware (CORS, logging, error handling)

### Phase 4.3: Frontend Core
- [ ] Step 1: Project setup (Vite + React + TypeScript)
- [ ] Step 2: Component library setup (shadcn/ui)
- [ ] Step 3: Layout components
- [ ] Step 4: Routing setup
- [ ] Step 5: API client setup (React Query)
- [ ] Step 6: Feature components
- [ ] Step 7: State management

### Phase 4.4: Integration
- [ ] Step 1: Connect frontend to backend
- [ ] Step 2: End-to-end flow testing
- [ ] Step 3: Error handling verification

### Phase 4.5: Review & Polish
- [ ] Run review checklist
- [ ] Fix any issues
- [ ] Generate documentation
```

### Rules
- Each step should be concrete and actionable.
- Each step should produce a deliverable.
- Steps should be ordered by dependency (no step depends on a later step).
- After completing, present to user and ask: "Do you approve this implementation plan?"
```

