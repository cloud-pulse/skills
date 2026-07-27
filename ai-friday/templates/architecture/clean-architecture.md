# Clean Architecture Template

**Purpose:** Standard Clean Architecture layering for all generated projects  
**Pattern:** Domain → Application → Infrastructure → Presentation
**Compatibility Note:** This template is used by the legacy phase docs, but the canonical model is artifact-first and command-driven.

---

## 1. Layer Diagram

```
┌──────────────────────────────────────────────────────────┐
│                   PRESENTATION LAYER                     │
│  ┌────────────────┐  ┌────────────────────────────────┐  │
│  │  API Routes    │  │  Frontend Components           │  │
│  │  (FastAPI)     │  │  (React/TypeScript)            │  │
│  └────────┬───────┘  └───────────┬────────────────────┘  │
│           │                      │                        │
│           │     HTTP / JSON      │                        │
│           ▼                      │                        │
├──────────────────────────────────┼────────────────────────┤
│           APPLICATION LAYER      │                        │
│  ┌───────────────────────────────┴──────────────┐         │
│  │         Application Services                  │         │
│  │  (Use Cases, Orchestration, DTOs)            │         │
│  │                                               │         │
│  │  Depends on: Domain layer (interfaces)        │         │
│  │  Knows nothing about: HTTP, DB, External APIs │         │
│  └───────────────────────┬───────────────────────┘         │
│                          │                                  │
├──────────────────────────┼──────────────────────────────────┤
│           DOMAIN LAYER   │                                  │
│  ┌───────────────────────▼───────────────────────┐         │
│  │  Domain Entities, Value Objects, Interfaces   │         │
│  │                                               │         │
│  │  Depends on: Nothing (pure Python/Typescript) │         │
│  │  Pure business logic, no frameworks            │         │
│  └───────────────────────┬───────────────────────┘         │
│                          │                                  │
├──────────────────────────┼──────────────────────────────────┤
│        INFRASTRUCTURE    │                                  │
│  ┌───────────────────────▼───────────────────────┐         │
│  │  Repositories, External APIs, Database,       │         │
│  │  Cache, AI Service, File Storage              │         │
│  │                                               │         │
│  │  Implements: Domain interfaces                │         │
│  │  Depends on: Domain + Application             │         │
│  └───────────────────────────────────────────────┘         │
└────────────────────────────────────────────────────────────┘
```

---

## 2. Dependency Rule

**Inner layers never depend on outer layers.**

```
Domain    → No dependencies
Application → Domain only
Infrastructure → Domain + Application
Presentation → Application only
```

---

## 3. Layer Responsibilities

| Layer | Contains | Responsibilities |
|-------|----------|------------------|
| Domain | Entities, Value Objects, Domain Events, Repository Interfaces | Business rules, business logic, business entities |
| Application | Services (Use Cases), DTOs, Port Interfaces | Orchestration, workflow, application logic |
| Infrastructure | Repositories, AI Service, DB, External APIs, Cache | Technical implementation, external integrations |
| Presentation | API Routes, Controllers, React Components, Pages | User interface, HTTP handling, request/response |

---

## 4. Data Flow

```
[Client Request]
      │
      ▼
[Presentation Layer] → Validates input → Calls Application Service
      │
      ▼
[Application Layer] → Orchestrates use case → Calls Repository interface
      │
      ▼
[Infrastructure Layer] → Executes actual DB/API call → Returns data
      │
      ▼
[Domain Layer] (if needed) → Business logic on entities
      │
      ▼
[Response flows back out through layers]
```

---

## 5. Clean Architecture Checklist

- [ ] Domain layer has NO imports from outside domain
- [ ] Application layer only imports from domain
- [ ] Infrastructure implements interfaces from domain/application
- [ ] Presentation only imports from application
- [ ] No circular dependencies between layers
- [ ] Business logic is NOT in the presentation layer
- [ ] Domain entities are NOT exposed directly as API responses (use DTOs)
- [ ] Framework details (FastAPI, SQLAlchemy) stay in infrastructure
- [ ] Approved artifact versions are preserved in `.ai-friday/`

