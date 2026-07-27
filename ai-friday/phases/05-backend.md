# Phase 5: Backend Generation

**Phase Number:** 5 of 10  
**Duration Estimate:** 30–60 minutes  
**Entry Criteria:** Phase 4 (Implementation Plan) approved

**Compatibility Note:** This legacy phase maps to `/aifriday backend` and the `backend` workflow module. Backend work now consumes approved artifacts and produces versioned outputs in `.ai-friday/`.

---

## Objective

Generate the complete backend application following the approved architecture and implementation plan. The backend includes configuration, domain entities, application services, infrastructure (including AI service), and API routes.

---

## Activities

1. **Scaffold Backend Project**
   - Create directory structure per architecture
   - Create `main.py` entry point
   - Create `requirements.txt`

2. **Generate Core Layer**
   - `app/core/config.py` — Pydantic Settings from .env
   - `app/core/middleware.py` — CORS, logging, security headers
   - `app/core/exceptions.py` — Custom exception classes and handlers
   - `app/core/dependencies.py` — FastAPI dependency injection

3. **Generate Domain Layer**
   - `app/domain/entities.py` — Domain entities
   - `app/domain/value_objects.py` — Value objects (if needed)

4. **Generate Application Layer**
   - `app/application/interfaces.py` — Repository interfaces
   - `app/application/services.py` — Business logic services
   - `app/application/dtos.py` — Data transfer objects

5. **Generate Infrastructure Layer**
   - `app/infrastructure/ai_service.py` — **Singleton AI service** (the ONLY place OpenAI is instantiated)
   - `app/infrastructure/repositories.py` — Repository implementations

6. **Generate API Layer**
   - `app/api/router.py` — Main router
   - `app/api/v1/` — Versioned route handlers
   - `app/api/deps.py` — API-level dependency injection
   - `app/models/request_models.py` — Pydantic request schemas
   - `app/models/response_models.py` — Pydantic response schemas

---

## AI Service Generation Rules

The `ai_service.py` is the **most critical file**. Follow these rules strictly:

```python
# app/infrastructure/ai_service.py
"""Singleton AI service — ONLY file where OpenAI clients are instantiated."""
import logging
from openai import OpenAI
from langchain_openai import OpenAIEmbeddings
from app.core.config import settings

logger = logging.getLogger(__name__)

class AIService:
    """Singleton AI service for all AI operations."""
    _instance = None

    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance

    def __init__(self):
        if hasattr(self, '_initialized'):
            return
        self.client = OpenAI(
            api_key=settings.API_KEY,
            base_url=settings.BASE_URL,
        )
        self.embeddings = OpenAIEmbeddings(
            model=settings.EMBEDDING_MODEL,
            openai_api_key=settings.API_KEY,
            openai_api_base=settings.BASE_URL,
        )
        self._initialized = True
        logger.info("AIService initialized")

    def generate(self, prompt: str, context: dict = None) -> str:
        """Generate a response using the AI model."""
        try:
            response = self.client.chat.completions.create(
                model=settings.MODEL_NAME,
                messages=[
                    {"role": "system", "content": prompt},
                    {"role": "user", "content": str(context or {})},
                ],
            )
            return response.choices[0].message.content
        except Exception as e:
            logger.error(f"AI generation failed: {e}")
            raise

    def embed(self, text: str) -> list[float]:
        """Generate embeddings for the given text."""
        try:
            return self.embeddings.embed_query(text)
        except Exception as e:
            logger.error(f"Embedding failed: {e}")
            raise
```

---

## Deliverables

- Complete backend directory with all files
- Working `main.py` entry point
- Validated `requirements.txt`
- `.env.example` with all required variables

---

## Exit Criteria

| Criterion | Description |
|-----------|-------------|
| Directory structure matches architecture | 100% match |
| All imports resolve | No missing dependencies |
| Config loads without errors | Settings instantiate correctly |
| AI service is singleton | Only one instance created |
| No hardcoded environment variables | All from .env |
| User confirms | User agrees backend is complete |

---

## Guards

- Generate ONE file at a time — wait for user confirmation
- Every file must include error handling and logging
- Never instantiate OpenAI outside `ai_service.py`
- Never hardcode environment variables
- After completing, ask: *"Do you approve the backend generation?"*

---

## Next Phase

→ [Phase 6: Frontend Generation](06-frontend.md)

---

## Prompt Reference

Load: `prompts/code-generation.md` for this phase.

Canonical command: `/aifriday backend`
