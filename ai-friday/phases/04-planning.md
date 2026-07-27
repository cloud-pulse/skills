# Phase 4: Implementation Planning

**Phase Number:** 4 of 10  
**Duration Estimate:** 10–20 minutes  
**Entry Criteria:** Phase 3 (Architecture Design) approved by user

**Compatibility Note:** This legacy phase maps to `/aifriday implementation` and the `implementation` workflow module. The plan must be versioned and recorded in `.ai-friday/`.

---

## Objective

Create a detailed, step-by-step implementation plan that breaks the approved architecture into concrete, sequential tasks. Each task should be actionable and produce a deliverable.

---

## Activities

1. **Review Approved Architecture**
   - Re-read the approved architecture document
   - Identify all components that need to be built

2. **Decompose into Tasks**
   - Break the implementation into logical phases
   - Order tasks by dependency (no task depends on a later task)

3. **Define Task Details**
   - For each task: file to create/modify, key interfaces, dependencies

4. **Estimate Effort**
   - For each task: complexity (low/medium/high)

5. **Present Plan**
   - Show the plan to the user for approval

---

## Deliverables

```markdown
## Implementation Plan

### Phase A: Project Scaffolding
- [ ] Task A1: Initialize Vite + React project
  - Files: package.json, vite.config.ts, tsconfig.json
  - Dependencies: None
  - Effort: Low
- [ ] Task A2: Set up Python virtual environment + dependencies
  - Files: requirements.txt, .env.example
  - Dependencies: None
  - Effort: Low

### Phase B: Backend Core
- [ ] Task B1: Configuration module (config.py)
  - Files: app/core/config.py
  - Dependencies: A2
  - Effort: Low
- [ ] Task B2: AI service singleton (ai_service.py)
  - Files: app/infrastructure/ai_service.py
  - Dependencies: B1
  - Effort: Medium

### Phase C: Frontend Core
- [ ] Task C1: Component library setup (shadcn/ui)
  - Files: components.json, src/lib/utils.ts
  - Dependencies: A1
  - Effort: Low
- [ ] Task C2: Layout components
  - Files: src/components/layout/*
  - Dependencies: C1
  - Effort: Medium

### Phase D: Integration
- [ ] Task D1: Connect frontend API client to backend
  - Files: src/lib/api-client.ts
  - Dependencies: B2, C2
  - Effort: Low

### Phase E: Review & Polish
- [ ] Task E1: Run review checklist
- [ ] Task E2: Generate documentation
```

---

## Exit Criteria

| Criterion | Description |
|-----------|-------------|
| All components decomposed | Every architecture component has a build task |
| Tasks ordered by dependency | No task depends on a later task |
| Effort estimated | Each task has complexity rating |
| User approval obtained | Explicit "yes" from user |

---

## Approval Gate

This phase has an **approval gate**.

**Protocol:**
1. Present the complete implementation plan
2. Ask: *"Do you approve this implementation plan?"*
3. If YES → proceed to Phase 5 (Backend Generation)
4. If NO → revise and re-present

---

## Guards

- Do NOT generate any code in this phase
- Every task must be concrete (not "implement features")
- If a task seems larger than 30 minutes of work, break it down further

---

## Next Phase

→ [Phase 5: Backend Generation](05-backend.md) *(after approval)*

---

## Prompt Reference

Load: `prompts/implementation-planning.md` for this phase.

Canonical command: `/aifriday implementation`
