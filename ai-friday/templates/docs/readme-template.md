# README Template

**Purpose:** Standard README template for all generated projects
**Compatibility Note:** This template is compatible with the legacy phase flow, but generated projects should reflect the artifact-first operating model.

---

```markdown
# {Project Name}

{One-line description of the project}

## Overview

{2-3 paragraph overview describing what the project does, who it's for, and why it exists.}

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React, TypeScript, Vite, TailwindCSS, shadcn/ui |
| Backend | Python, FastAPI, Pydantic, Uvicorn |
| AI | OpenAI-compatible SDK, LangChain Embeddings |
| Database | {Database technology} |

## Architecture

This project follows Clean Architecture with strict separation of concerns:

```
┌─────────────────────────────────────────────────────────────┐
│                      Presentation Layer                      │
│             (React Frontend + FastAPI Routes)                │
├─────────────────────────────────────────────────────────────┤
│                      Application Layer                       │
│                 (Services, Use Cases, DTOs)                  │
├─────────────────────────────────────────────────────────────┤
│                       Domain Layer                           │
│             (Entities, Value Objects, Interfaces)            │
├─────────────────────────────────────────────────────────────┤
│                    Infrastructure Layer                      │
│        (Repositories, External Services, AI Service)         │
└─────────────────────────────────────────────────────────────┘
```

## Quick Start

### Prerequisites

- Node.js 18+
- Python 3.11+
- npm or pnpm

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/your-org/{project-name}.git
cd {project-name}

# 2. Set up backend
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
# Edit .env with your configuration

# 3. Set up frontend
cd ../frontend
npm install
cp .env.example .env
# Edit .env with your configuration

# 4. Run the application
# Terminal 1: Backend
cd backend
uvicorn app.main:app --reload

# Terminal 2: Frontend
cd frontend
npm run dev
```

## Project Structure

```
{project-name}/
├── frontend/           # React + TypeScript application
│   ├── src/
│   │   ├── components/ # UI components
│   │   ├── features/   # Feature modules
│   │   ├── lib/        # Utilities
│   │   ├── hooks/      # Custom hooks
│   │   ├── types/      # TypeScript types
│   │   └── routes/     # Route definitions
│   └── package.json
│
├── backend/            # FastAPI Python application
│   ├── app/
│   │   ├── core/       # Config, middleware
│   │   ├── domain/     # Domain entities
│   │   ├── application/# Services, interfaces
│   │   ├── infrastructure/# Repositories, AI service
│   │   └── api/        # Route handlers
│   ├── requirements.txt
│   └── .env.example
│
├── shared/             # Shared type definitions
│   ├── types/          # Cross-cutting types
│   └── config/         # Shared configuration
│
├── docs/               # Documentation
├── .ai-friday/         # Versioned workflow artifacts and project state
├── generated/          # Generated artifacts
└── README.md
```

## API Documentation

Once the backend is running, visit:

- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

### Key Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/health` | Health check |
| GET | `/api/v1/users` | List users |
| POST | `/api/v1/users` | Create user |
| GET | `/api/v1/users/{id}` | Get user |
| PUT | `/api/v1/users/{id}` | Update user |
| DELETE | `/api/v1/users/{id}` | Delete user |

## Environment Variables

### Backend (.env)

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `API_KEY` | Yes | — | OpenAI API key |
| `MODEL_NAME` | Yes | — | AI model name |
| `BASE_URL` | Yes | — | API base URL |
| `EMBEDDING_MODEL` | Yes | — | Embedding model |
| `DATABASE_URL` | No | — | Database connection |
| `SECRET_KEY` | Yes | — | JWT signing key |

### Frontend (.env)

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `VITE_API_BASE_URL` | No | `http://localhost:8000` | API base URL |

## Deployment

{Deployment instructions — Docker, cloud platform, etc.}

## Artifact Workflow

The project uses `.ai-friday/` as the source of truth for versioned artifacts, approvals, and workflow state.

## License

MIT
