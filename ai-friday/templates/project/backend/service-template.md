# Service Layer Template

**Purpose:** Standard template for all application services  
**Pattern:** Clean Architecture service layer with dependency injection
**Compatibility Note:** Services should be generated from versioned artifacts and not from conversation memory.

---

## 1. Service Interface Pattern

```python
# app/application/interfaces.py
from abc import ABC, abstractmethod
from typing import Optional
from app.domain.entities import User
from app.models.request_models import UserCreate, UserUpdate

class IUserRepository(ABC):
    """Repository interface — defined in application layer."""

    @abstractmethod
    async def find_by_id(self, user_id: str) -> Optional[User]:
        ...

    @abstractmethod
    async def find_by_email(self, email: str) -> Optional[User]:
        ...

    @abstractmethod
    async def save(self, user: User) -> User:
        ...

    @abstractmethod
    async def delete(self, user_id: str) -> None:
        ...
```

---

## 2. Service Implementation Pattern

```python
# app/application/services.py
import logging
from typing import Optional
from app.application.interfaces import IUserRepository
from app.domain.entities import User
from app.models.request_models import UserCreate, UserUpdate
from app.core.exceptions import NotFoundError, ConflictError
from app.infrastructure.ai_service import AIService

logger = logging.getLogger(__name__)

class UserService:
    """
    Application service for user operations.

    Depends on interfaces (not implementations) for DI.
    Receives AI service via constructor injection.
    """

    def __init__(
        self,
        repository: IUserRepository,
        ai_service: AIService,  # Injected, not instantiated
    ):
        self._repository = repository
        self._ai = ai_service

    async def create_user(self, data: UserCreate) -> User:
        """Create a new user with AI-powered validation."""
        logger.info("Creating user: %s", data.email)

        # Check for existing user
        existing = await self._repository.find_by_email(data.email)
        if existing:
            raise ConflictError(f"User with email {data.email} already exists")

        # Business logic
        user = User(
            email=data.email,
            name=data.name,
            role=data.role or "user",
        )

        # AI validation (optional, service-specific)
        if data.bio:
            validation = await self._ai.generate(
                "Validate this user bio for appropriateness",
                {"bio": data.bio},
            )
            # ... process validation result

        saved = await self._repository.save(user)
        logger.info("User created: %s", saved.id)
        return saved

    async def get_user(self, user_id: str) -> User:
        """Get user by ID."""
        user = await self._repository.find_by_id(user_id)
        if not user:
            raise NotFoundError(f"User {user_id} not found")
        return user

    async def list_users(self, page: int = 1, page_size: int = 20) -> dict:
        """List users with pagination."""
        # ... implementation
        pass

    async def update_user(self, user_id: str, data: UserUpdate) -> User:
        """Update an existing user."""
        user = await self.get_user(user_id)
        for field, value in data.model_dump(exclude_unset=True).items():
            setattr(user, field, value)
        return await self._repository.save(user)

    async def delete_user(self, user_id: str) -> None:
        """Delete a user."""
        user = await self.get_user(user_id)
        await self._repository.delete(user.id)
        logger.info("User deleted: %s", user_id)
```

---

## 3. Dependency Injection Wiring

```python
# app/api/deps.py
from fastapi import Depends
from app.infrastructure.repositories import UserRepository
from app.application.services import UserService
from app.infrastructure.ai_service import AIService

async def get_ai_service() -> AIService:
    """Provide AI service singleton."""
    return AIService()  # Singleton pattern handled inside

async def get_user_repository() -> IUserRepository:
    """Provide user repository."""
    return UserRepository()

async def get_user_service(
    repository: IUserRepository = Depends(get_user_repository),
    ai_service: AIService = Depends(get_ai_service),
) -> UserService:
    """Provide user service with injected dependencies."""
    return UserService(repository=repository, ai_service=ai_service)
```

---

## 4. Service Rules

| Rule | Description |
|------|-------------|
| No HTTP details | Services never import `Request`, `Response`, or `APIRouter` |
| Interface-based | Services depend on interfaces, not concrete implementations |
| Logging | Every service method logs entry and exit at debug level |
| Error handling | Services raise domain exceptions (handled by middleware) |
| AI isolation | AI service is always injected, never instantiated |
| Single responsibility | One service = one aggregate/domain concept |
| Artifact-driven | Inputs and outputs should map to approved artifacts |
