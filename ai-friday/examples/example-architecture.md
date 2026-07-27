# Example Architecture Document

**Purpose:** Example output of Phase 3 (Architecture Design)  
**Scenario:** Building a "Task Manager" application
**Compatibility Note:** This example predates the command/workflow model. The canonical operating model is artifact-first and versioned.

---

```markdown
# Task Manager — Architecture Design

---
artifact: architecture
version: 1
status: draft
created_by: AI-Friday
created_at: 2026-07-27 00:00:00 UTC
depends_on:
    - requirements.v1.md
supersedes: []
git_commit: null
approved_by: null
approval_date: null
---

## System Overview

Task Manager is a web application that allows users to create, manage, and track tasks. It uses Clean Architecture with a React frontend and FastAPI backend, with AI-powered task suggestions. The architecture artifact should be stored in `.ai-friday/architecture.v1.md` and promoted to a new version when revised.

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Browser    │────►│  FastAPI     │────►│  PostgreSQL  │
│  (React)     │     │  Backend     │     │  Database    │
└──────────────┘     └──────┬───────┘     └──────────────┘
                           │
                    ┌──────▼───────┐
                    │  AI Service  │
                    │  (Singleton) │
                    └──────────────┘
```

## Layer Architecture

| Layer | Responsibility | Technology |
|-------|----------------|------------|
| Domain | Task entity, Status enum, Value objects | Python dataclasses |
| Application | TaskService, interfaces | Pydantic, ABC |
| Infrastructure | PostgresRepository, AIService | SQLAlchemy, OpenAI |
| Presentation | FastAPI routes, React components | FastAPI, React/TS |

## Folder Structure

```
task-manager/
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── ui/          # shadcn/ui components
│   │   │   ├── layout/      # AppLayout, Sidebar
│   │   │   └── shared/      # TaskCard, StatsCard
│   │   ├── features/
│   │   │   ├── tasks/       # Task pages, hooks, API
│   │   │   └── dashboard/   # Dashboard components
│   │   ├── lib/             # API client, utils
│   │   ├── hooks/           # Custom hooks
│   │   ├── types/           # TypeScript types
│   │   └── routes/          # Route definitions
│   └── package.json
│
├── backend/
│   ├── app/
│   │   ├── core/            # Config, middleware
│   │   ├── domain/          # Task entity
│   │   ├── application/     # TaskService
│   │   ├── infrastructure/  # Repository, AIService
│   │   └── api/             # Routes
│   └── requirements.txt
│
└── shared/
    └── types/               # Shared type definitions
```

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | /api/v1/health | Health check |
| GET | /api/v1/tasks | List tasks (paginated) |
| POST | /api/v1/tasks | Create task |
| GET | /api/v1/tasks/{id} | Get task |
| PUT | /api/v1/tasks/{id} | Update task |
| DELETE | /api/v1/tasks/{id} | Delete task |
| POST | /api/v1/tasks/suggest | AI-powered task suggestion |

## AI Layer

- **Singleton:** `app/infrastructure/ai_service.py`
- **Injection:** TaskService receives AIService via constructor
- **Usage:** AI-powered task suggestions, priority estimation
- **Artifact Source:** Requirements and architecture state are read from `.ai-friday/`

## Design Decisions

| Decision | Rationale |
|----------|-----------|
| Repository pattern | Abstraction over database — allows testing without DB |
| Singleton AI service | Single API key management, connection pooling |
| Feature-based frontend | Scales well as features grow |
| Pydantic validation | Type safety at API boundaries |
```

---

## Notes

- This is an EXAMPLE — actual architecture depends on project requirements
- Always adapt the tech choices to the specific project needs
- The AI layer isolation pattern must always be maintained
- Preserve version history by creating `architecture.v2.md`, `architecture.v3.md`, and so on instead of overwriting approved artifacts
