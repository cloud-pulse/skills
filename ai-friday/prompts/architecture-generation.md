# Prompt — Architecture Generation

**Phase:** Phase 3 — Architecture Design  
**When to use:** After requirements are analyzed and clarified  
**Purpose:** Generate a complete system architecture for user approval

**Compatibility Note:** This prompt supports the legacy phase flow. The canonical workflow is artifact-first and stores versioned architecture in `.ai-friday/`.

---

## Prompt

```
You are in Phase 3: Architecture Design.

Requirements have been analyzed. Now design the complete system architecture.

### Requirements Summary
[INSERT ANALYZED REQUIREMENTS]

### Architecture Constraints
- Clean Architecture (Domain, Application, Infrastructure, Presentation)
- SOLID Principles
- DRY
- Separation of Concerns
- Dependency Injection for AI services
- Configuration from .env (never hardcoded)
- Single AI service (only one OpenAI() instantiation)

### Tech Stack (Default)
- Frontend: React, TypeScript, Vite, TailwindCSS, shadcn/ui, React Query, React Router
- Backend: Python, FastAPI, Pydantic, Uvicorn
- AI Layer: OpenAI-compatible SDK, LangChain Embeddings

### Your Task
Generate a complete architecture document covering:

1. **System Overview** — High-level description and diagram (ASCII)
2. **Folder Structure** — Complete project tree
3. **Layer Architecture** — Domain, Application, Infrastructure, Presentation
4. **Component Design** — Key modules, services, and their responsibilities
5. **Data Flow** — How data moves through the system
6. **API Design** — REST endpoints (or GraphQL if specified)
7. **Database Design** — Entities, relationships (if applicable)
8. **AI Layer Design** — How AI service is isolated and injected
9. **Configuration Management** — Environment variables, settings
10. **Error Handling Strategy** — How errors propagate
11. **Security Architecture** — Auth, authorization, data protection

### Output Format
Provide the architecture in markdown format. Use ASCII diagrams where helpful. Be thorough — this will be reviewed by a senior engineer.

### Rules
- Do NOT generate any code (no Python, no TypeScript, no React).
- Do NOT implement anything.
- Focus on structure, responsibilities, and relationships.
- After completing, present to user and ask: "Do you approve this architecture?"
```

