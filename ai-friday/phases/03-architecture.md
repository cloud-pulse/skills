# Phase 3: Architecture Design

**Phase Number:** 3 of 10  
**Duration Estimate:** 20–40 minutes  
**Entry Criteria:** Phase 2 (Requirements Analysis) complete, all requirements clarified

**Compatibility Note:** This legacy phase maps to `/aifriday architecture` and the `architecture` workflow module. Architecture is still an approval-gated artifact, but it is now versioned and stored in `.ai-friday/`.

---

## Objective

Design the complete system architecture following Clean Architecture, SOLID principles, and the AI-Friday architectural constraints. This is the **most critical phase** — no code is generated before this phase is approved.

---

## Activities

1. **System Overview**
   - Describe the system at a high level
   - Include an ASCII architecture diagram

2. **Layer Architecture**
   - Define layers: Domain, Application, Infrastructure, Presentation
   - Specify responsibilities of each layer
   - Define dependency direction (inner layers don't depend on outer)

3. **Folder Structure**
   - Generate complete project tree
   - Follow standard: `frontend/`, `backend/`, `shared/`, `docs/`

4. **Component Design**
   - Key modules, services, and their responsibilities
   - Module interactions and data flow

5. **Data Flow**
   - How data moves through the system
   - Request/response lifecycle

6. **API Design**
   - REST endpoints with methods and paths
   - Request/response schemas

7. **AI Layer Design**
   - Single AI service with dependency injection
   - Environment variable configuration

8. **Error Handling Strategy**
   - How errors propagate
   - Consistent error response format

---

## Deliverables

A complete architecture document including:

```markdown
## Architecture Design

### System Overview
{ASCII diagram}
{2-3 paragraph description}

### Layer Architecture
- Domain Layer: {responsibilities}
- Application Layer: {responsibilities}
- Infrastructure Layer: {responsibilities}
- Presentation Layer: {responsibilities}

### Folder Structure
```
{complete project tree}
```

### API Endpoints
| Method | Path | Description |
|--------|------|-------------|
| GET | /api/v1/... | ... |

### AI Layer
- Singleton: `ai_service.py`
- Injection: All services receive AIService via constructor
- Env vars: API_KEY, MODEL_NAME, BASE_URL, EMBEDDING_MODEL

### Design Decisions
- {Decision 1}: {Rationale}
- {Decision 2}: {Rationale}
```

---

## Exit Criteria

| Criterion | Description |
|-----------|-------------|
| All layers defined | Domain, Application, Infrastructure, Presentation |
| Folder structure complete | Full project tree |
| API endpoints defined | At least health + core feature endpoints |
| AI layer isolated | Single service, dependency injection |
| User approval obtained | Explicit "yes" from user |

---

## Approval Gate

This phase has an **approval gate**. The user MUST explicitly approve before proceeding.

**Protocol:**
1. Present the complete architecture document
2. Ask: *"Do you approve this architecture?"*
3. If YES → proceed to Phase 4 (Implementation Planning)
4. If NO → ask for specific feedback, revise, and re-present
5. Repeat until approval is received

---

## Guards

- Do NOT generate any code in this phase
- Do NOT implement anything
- If the user asks for code, respond: *"Architecture must be approved before code generation."*
- If the user requests major changes, revise the architecture document

---

## Next Phase

→ [Phase 4: Implementation Planning](04-planning.md) *(after approval)*

---

## Prompt Reference

Load: `prompts/architecture-generation.md` for this phase.

Canonical command: `/aifriday architecture`
