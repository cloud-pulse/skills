# Environment Variable Guide

**Purpose:** Comprehensive guide for environment variable configuration  
**Version:** 2.0.0

---

## Overview

All configuration for AI-Friday generated projects comes from environment variables. This ensures:

- **Security:** Secrets are never committed to version control
- **Portability:** Same codebase works in dev, staging, and production
- **Flexibility:** Configuration changes without code changes

The framework also uses project-local artifact state in `.ai-friday/` for phase detection, approvals, and versioning.

---

## Required Variables

### Backend

| Variable | Description | Example |
|----------|-------------|---------|
| `API_KEY` | OpenAI-compatible API key | `sk-proj-...` |
| `MODEL_NAME` | AI model identifier | `gpt-4` or `gpt-3.5-turbo` |
| `BASE_URL` | API base URL | `https://api.openai.com/v1` |
| `EMBEDDING_MODEL` | Embedding model name | `text-embedding-3-small` |
| `SECRET_KEY` | JWT signing secret | `your-256-bit-secret` |

### Framework State Artifacts

These are not environment variables, but they are required for the operating model:

| Artifact | Purpose |
|----------|---------|
| `.ai-friday/project.json` | Project metadata and current state |
| `.ai-friday/status.json` | Current phase, next command, and approval status |
| `.ai-friday/changelog.md` | Versioned history of artifact changes |

### Frontend

| Variable | Description | Example |
|----------|-------------|---------|
| `VITE_API_BASE_URL` | Backend API base URL | `http://localhost:8000` |

---

## Optional Variables

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `VERIFY_SSL` | boolean | `true` | SSL verification for API calls |
| `LOG_LEVEL` | string | `INFO` | Logging level (DEBUG, INFO, WARNING, ERROR) |
| `DATABASE_URL` | string | — | Database connection string |
| `CORS_ORIGINS` | list | `["http://localhost:5173"]` | Allowed CORS origins |
| `API_HOST` | string | `0.0.0.0` | FastAPI host |
| `API_PORT` | integer | `8000` | FastAPI port |
| `ENVIRONMENT` | string | `development` | Runtime environment |
| `APP_NAME` | string | `AI-Friday App` | Application display name |
| `APP_VERSION` | string | `1.0.0` | Application version |

---

## .env.example File

```bash
# ============================================
# Backend Configuration
# ============================================

# AI Service (Required)
API_KEY=sk-your-api-key-here
MODEL_NAME=gpt-4
BASE_URL=https://api.openai.com/v1
EMBEDDING_MODEL=text-embedding-3-small

# Security (Required)
SECRET_KEY=your-secret-key-at-least-32-chars

# Database (Optional — remove if not needed)
# DATABASE_URL=postgresql://user:password@localhost:5432/dbname

# Server (Optional)
API_HOST=0.0.0.0
API_PORT=8000
ENVIRONMENT=development
LOG_LEVEL=INFO
VERIFY_SSL=true

# CORS (Optional)
# CORS_ORIGINS=["http://localhost:5173","https://app.example.com"]

# ============================================
# Frontend Configuration
# ============================================
VITE_API_BASE_URL=http://localhost:8000
```

---

## Setup Instructions

### 1. Create .env File

```bash
# Backend
cp backend/.env.example backend/.env
# Edit backend/.env with your values

# Frontend
cp frontend/.env.example frontend/.env
# Edit frontend/.env with your values
```

### 2. Add .env to .gitignore

```bash
# .gitignore
.env
.env.local
*.env
```

### 3. Validation

The backend will validate required variables on startup:

```bash
uvicorn app.main:app --reload
# If required variables are missing, you'll see:
# pydantic_settings.sources.SettingsError: ... field required
```

### 4. Artifact Validation

The assistant should also verify that `.ai-friday/` exists and contains versioned artifacts before resuming or continuing work.

---

## Security Rules

1. **Never commit .env files** to version control
2. **Never share .env files** via email or chat
3. **Rotate API keys** regularly (every 90 days)
4. **Use different keys** for development and production
5. **Restrict API keys** to minimum required permissions

---

## Best Practices

1. **Use .env.example** as the documentation source for required variables
2. **Validate at startup** — fail fast if required variables are missing
3. **Provide sensible defaults** for optional variables
4. **Log configuration warnings** for missing optional variables
5. **Type all configuration** — use Pydantic models for backend
6. **Document each variable** — description, type, default, example
7. **Treat `.ai-friday/` as the source of truth** for workflow state and approvals


