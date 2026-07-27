# Configuration Template

**Purpose:** Standard configuration management templates  
**Pattern:** Environment-driven configuration with validation
**Compatibility Note:** Configuration is separate from artifact state. Project state lives in `.ai-friday/`.

---

## 1. Environment Variables (.env.example)

```bash
# === Application ===
APP_NAME=MyApp
APP_VERSION=1.0.0
ENVIRONMENT=development
DEBUG=true
LOG_LEVEL=INFO

# === API Server ===
API_HOST=0.0.0.0
API_PORT=8000
CORS_ORIGINS=http://localhost:5173,http://localhost:3000

# === Database (PostgreSQL) ===
DATABASE_URL=postgresql+asyncpg://user:password@localhost:5432/mydb

# === AI Service (OpenAI-compatible) ===
API_KEY=sk-your-api-key-here
MODEL_NAME=gpt-4
BASE_URL=https://api.openai.com/v1
EMBEDDING_MODEL=text-embedding-3-small
VERIFY_SSL=true

# === Security ===
SECRET_KEY=your-secret-key-at-least-32-chars-long
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

---

## Artifact State

The following files are part of the project workflow state, not environment configuration:

- `.ai-friday/project.json`
- `.ai-friday/status.json`
- `.ai-friday/changelog.md`

---

## 2. Backend Configuration (Pydantic)

```python
# backend/app/core/config.py
from pydantic_settings import BaseSettings, SettingsConfigDict
from typing import Optional

class Settings(BaseSettings):
    """Application settings loaded from environment variables."""

    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
        case_sensitive=True,
        extra="ignore",
    )

    # Application
    APP_NAME: str = "AI-Friday App"
    APP_VERSION: str = "1.0.0"
    ENVIRONMENT: str = "development"
    DEBUG: bool = False
    LOG_LEVEL: str = "INFO"

    # API
    API_HOST: str = "0.0.0.0"
    API_PORT: int = 8000
    CORS_ORIGINS: str = "http://localhost:5173"

    @property
    def cors_origins_list(self) ->
