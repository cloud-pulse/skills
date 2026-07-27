# FastAPI Application Template

**Purpose:** Standard project scaffolding for FastAPI backend applications  
**Tech Stack:** Python 3.11+, FastAPI, Pydantic v2, Uvicorn
**Compatibility Note:** Generated projects should keep workflow state in `.ai-friday/` and not rely on chat history.

---

## Structure

```
backend/
├── app/
│   ├── __init__.py
│   ├── main.py                    # Application entry point
│   │
│   ├── core/
│   │   ├── __init__.py
│   │   ├── config.py              # Pydantic Settings (env vars)
│   │   ├── dependencies.py        # FastAPI dependency injection
│   │   ├── middleware.py          # Custom middleware (CORS, logging, security)
│   │   └── exceptions.py         # Custom exception handlers
│   │
│   ├── domain/
│   │   ├── __init__.py
│   │   ├── entities.py           # Domain entities (business objects)
│   │   ├── value_objects.py      # Value objects (immutable, no identity)
│   │   └── events.py             # Domain events
│   │
│   ├── application/
│   │   ├── __init__.py
│   │   ├── interfaces.py         # Port/interface definitions
│   │   ├── services.py           # Application services (use cases)
│   │   └── dtos.py               # Data transfer objects
│   │
│   ├── infrastructure/
│   │   ├── __init__.py
│   │   ├── database.py           # Database connection
│   │   ├── repositories.py       # Repository implementations
│   │   ├── external_services.py  # External API integrations
│   │   └── ai_service.py         # AI service (singleton)
│   │
│   ├── api/
│   │   ├── __init__.py
│   │   ├── router.py             # Main API router
│   │   ├── v1/
│   │   │   ├── __init__.py
│   │   │   ├── users.py          # User routes
│   │   │   ├── items.py          # Item routes
│   │   │   └── health.py         # Health check endpoint
│   │   └── deps.py               # API-level dependencies
│   │
│   └── models/
│       ├── __init__.py
│       ├── request_models.py     # Pydantic request schemas
│       └── response_models.py    # Pydantic response schemas
│
├── tests/
│   ├── __init__.py
│   ├── conftest.py
│   ├── test_api/
│   └── test_services/
│
├── .env.example
├── requirements.txt
└── Dockerfile
```

---

## Artifact Store

Versioned workflow artifacts and status files live in `.ai-friday/` in the project root.

---

## main.py Template

```python
"""
Application entry point.

Configures FastAPI, registers middleware, includes routers,
and starts the Uvicorn server.
"""
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from app.core.config import settings
from app.core.middleware import register_middleware
from app.core.exceptions import register_exception_handlers
from app.api.router import api_router

def create_app() -> FastAPI:
    """Application factory."""
    app = FastAPI(
        title=settings.APP_NAME,
        version=settings.APP_VERSION,
        docs_url="/docs" if settings.ENVIRONMENT != "production" else None,
    )

    # Register middleware
    register_middleware(app)

    # Register exception handlers
    register_exception_handlers(app)

    # Include routers
    app.include_router(api_router, prefix="/api/v1")

    return app

app = create_app()

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(
        "main:app",
        host="0.0.0.0",
        port=8000,
        reload=settings.ENVIRONMENT == "development",
    )
```

---

## config.py Template

```python
"""Application configuration using Pydantic Settings."""
from pydantic_settings import BaseSettings, SettingsConfigDict
from typing import Optional

class Settings(BaseSettings):
    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
        case_sensitive=True,
    )

    # App
    APP_NAME: str = "AI-Friday App"
    APP_VERSION: str = "1.0.0"
    ENVIRONMENT: str = "development"
    DEBUG: bool = False
    LOG_LEVEL: str = "INFO"

    # API
    API_HOST: str = "0.0.0.0"
    API_PORT: int = 8000
    CORS_ORIGINS: list[str] = ["http://localhost:5173"]

    # Database
    DATABASE_URL: Optional[str] = None

    # AI Service
    API_KEY: str
    MODEL_NAME: str
    BASE_URL: str
    EMBEDDING_MODEL: str
    VERIFY_SSL: bool = True

    # Security
    SECRET_KEY: str
    ACCESS_TOKEN_EXPIRE_MINUTES: int = 30

settings = Settings()
```

---

## requirements.txt

```
# Framework
fastapi>=0.110.0,<1.0.0
uvicorn[standard]>=0.27.0,<1.0.0
pydantic>=2.5.0,<3.0.0
pydantic-settings>=2.1.0,<3.0.0

# AI
openai>=1.6.0,<2.0.0
langchain-community>=0.1.0,<1.0.0
langchain-openai>=0.1.0,<1.0.0

# Database (optional)
sqlalchemy>=2.0.0,<3.0.0
asyncpg>=0.29.0,<1.0.0
alembic>=1.13.0,<2.0.0

# Utilities
python-dotenv>=1.0.0,<2.0.0
httpx>=0.26.0,<1.0.0
python-multipart>=0.0.6,<1.0.0

# Testing (optional)
pytest>=8.0.0,<9.0.0
pytest-asyncio>=0.23.0,<1.0.0
httpx>=0.26.0,<1.0.0  # for TestClient
```

---

## Workflow Compatibility

This template aligns with the artifact-first operating model: backend work should be driven by approved artifacts, with versioned outputs recorded in `.ai-friday/`.

---

## Route Handler Template

```python
# app/api/v1/users.py
from fastapi import APIRouter, Depends, status
from app.application.services import UserService
from app.api.deps import get_user_service
from app.models.request_models import UserCreate, UserUpdate
from app.models.response_models import UserResponse, UserListResponse

router = APIRouter(prefix="/users", tags=["users"])

@router.get("/", response_model=UserListResponse)
async def list_users(
    page: int = 1,
    page_size: int = 20,
    service: UserService = Depends(get_user_service),
):
    """List users with pagination."""
    return await service.list_users(page=page, page_size=page_size)

@router.post("/", response_model=UserResponse, status_code=status.HTTP_201_CREATED)
async def create_user(
    data: UserCreate,
    service: UserService = Depends(get_user_service),
):
    """Create a new user."""
    return await service.create_user(data)

@router.get("/{user_id}", response_model=UserResponse)
async def get_user(
    user_id: str,
    service: UserService = Depends(get_user_service),
):
    """Get a user by ID."""
    return await service.get_user(user_id)

@router.put("/{user_id}", response_model=UserResponse)
async def update_user(
    user_id: str,
    data: UserUpdate,
    service: UserService = Depends(get_user_service),
):
    """Update an existing user."""
    return await service.update_user(user_id, data)

@router.delete("/{user_id}", status_code=status.HTTP_204_NO_CONTENT)
async def delete_user(
    user_id: str,
    service: UserService = Depends(get_user_service),
):
    """Delete a user."""
    await service.delete_user(user_id)
