# Example Presentation

**Purpose:** Example output of Phase 9 (Presentation)  
**Scenario:** Task Manager application stakeholder presentation
**Compatibility Note:** This example predates the command/workflow model. The canonical output should be derived from versioned project artifacts.

---

```markdown
# Task Manager — Project Presentation

---
artifact: presentation
version: 1
status: draft
created_by: AI-Friday
created_at: 2026-07-27 00:00:00 UTC
depends_on:
  - documentation.v1.md
supersedes: []
git_commit: null
approved_by: null
approval_date: null
---

---

## Slide 1: Title Slide

# Task Manager
## AI-Powered Task Management Platform

**AI-Friday Engineering Framework**  
*Phase 9 Deliverable*

---

## Slide 2: Problem Statement

**The Challenge**

- Teams struggle to prioritize tasks effectively
- Manual task management is time-consuming
- No intelligent suggestions for task allocation

**Our Solution**
An AI-powered task manager that learns from team patterns and provides intelligent task prioritization.

---

## Slide 3: Solution Overview

**Key Capabilities**

✅ Create and manage tasks with rich metadata  
✅ AI-powered task prioritization suggestions  
✅ Real-time collaboration  
✅ Dashboard with analytics  
✅ Role-based access control  

---

## Slide 4: System Architecture

**Clean Architecture**

```
┌─────────────────────────────────────────────┐
│           Presentation Layer                 │
│    (React Frontend + FastAPI Routes)         │
├─────────────────────────────────────────────┤
│           Application Layer                  │
│    (TaskService, ProjectService)             │
├─────────────────────────────────────────────┤
│           Domain Layer                       │
│    (Task, Project, User entities)            │
├─────────────────────────────────────────────┤
│           Infrastructure Layer               │
│    (PostgreSQL, AI Service Singleton)        │
└─────────────────────────────────────────────┘
```

*Speaker Notes: Emphasize the dependency direction — inner layers have no knowledge of outer layers.*

*Artifact Notes: This presentation should align with the latest approved architecture artifact and project state in `.ai-friday/`.*

---

## Slide 5: Key Features

**Core Features**

1. **Task Management** — CRUD operations with status tracking
2. **AI Suggestions** — Priority estimation based on historical data
3. **Dashboard** — Real-time analytics and metrics
4. **Team Collaboration** — Shared workspaces and assignments
5. **Search & Filter** — Full-text search with advanced filters

---

## Slide 6: Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React, TypeScript, TailwindCSS, shadcn/ui |
| Backend | Python, FastAPI, Pydantic |
| AI | OpenAI GPT-4, LangChain Embeddings |
| Database | PostgreSQL |
| Infrastructure | Docker, GitHub Actions |

---

## Slide 7: Demo

**Live Demo**

1. Create a new task
2. AI-generated priority suggestion
3. Dashboard metrics update
4. Task assignment workflow

*Speaker Notes: Walk through the core user journey from task creation to completion.*

---

## Slide 8: Next Steps

**Roadmap**

- [ ] **Q2 2025:** User acceptance testing
- [ ] **Q3 2025:** Performance optimization
- [ ] **Q4 2025:** Mobile application
- [ ] **2026:** Enterprise features (SSO, audit logs)

**Recommendations**
- Add automated testing before production deployment
- Set up monitoring and alerting
- Conduct security audit

---

## Slide 9: Q&A

# Questions & Discussion

**Thank You**

*Contact: project-team@example.com*
```

---

## Notes

- This is an EXAMPLE presentation — customize for each project
- Adjust slide count based on stakeholder needs
- Keep speaker notes concise but informative
- Presentation should be convertible to PowerPoint via pandoc:
  ```bash
  pandoc presentation.md -o presentation.pptx

- Preserve artifact history by creating `presentation.v2.md` rather than overwriting approved versions
