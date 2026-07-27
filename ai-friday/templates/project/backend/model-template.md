# Pydantic Model Template

**Purpose:** Standard templates for all Pydantic models  
**Pattern:** Separation of request models, response models, and domain entities
**Compatibility Note:** This template remains valid under the artifact-first model; generated artifacts should include metadata when approval is required.

---

## 1. Domain Entity Pattern

```python
# app/domain/entities.py
from datetime import datetime
from uuid import uuid4, UUID
from pydantic import BaseModel, Field

class User(BaseModel):
    """Domain entity — core business object with identity."""
    id: str = Field(default_factory=lambda: str(uuid4()))
    email: str
    name: str
    role: str = "user"
    is_active: bool = True
    created_at: datetime = Field(default_factory=datetime.utcnow)
    updated_at: datetime = Field(default_factory=datetime.utcnow)

    def activate(self) -> None:
        """Business logic method on entity."""
        self.is_active = True
        self.updated_at = datetime.utcnow()

    def deactivate(self) -> None:
        """Business logic method on entity."""
        self.is_active = False
        self.updated_at = datetime.utcnow()
```

---

## 2. Request Model Pattern

```python
# app/models/request_models.py
from pydantic import BaseModel, Field, EmailStr, ConfigDict
from typing import Optional

class UserCreate(BaseModel):
    """Request model for creating a user."""
    model_config = ConfigDict(extra="forbid")  # Reject unknown fields

    email: EmailStr
    name: str = Field(min_length=2, max_length=100)
    password: str = Field(min_length=8, max_length=128)
    role: Optional[str] = None
    bio: Optional[str] = Field(None, max_length=500)

class UserUpdate(BaseModel):
    """Request model for updating a user. All fields optional."""
    model_config = ConfigDict(extra="forbid")

    name: Optional[str] = Field(None, min_length=2, max_length=100)
    bio: Optional[str] = Field(None, max_length=500)

class UserLogin(BaseModel):
    """Request model for login."""
    model_config = ConfigDict(extra="forbid")

    email: EmailStr
    password: str
```

---

## 3. Response Model Pattern

```python
# app/models/response_models.py
from datetime import datetime
from pydantic import BaseModel
from typing import Optional, Generic, TypeVar

T = TypeVar("T")

class UserResponse(BaseModel):
    """Response model — never exposes sensitive fields like password."""
    id: str
    email: str
    name: str
    role: str
    is_active: bool
    created_at: datetime
    updated_at: datetime

class UserListResponse(BaseModel):
    """Paginated list response."""
    items: list[UserResponse]
    total: int
    page: int
    page_size: int
    total_pages: int

class ApiResponse(BaseModel, Generic[T]):
    """Generic API response wrapper."""
    success: bool = True
    data: Optional[T] = None
    message: Optional[str] = None

class ApiError(BaseModel):
    """Standard error response."""
    success: bool = False
    error: str
    detail: Optional[str] = None
    code: str = "UNKNOWN_ERROR"
```

---

## 4. Value Object Pattern

```python
# app/domain/value_objects.py
from pydantic import BaseModel
from typing import Optional

class Address(BaseModel):
    """Immutable value object — no identity."""
    street: str
    city: str
    state: str
    zip_code: str
    country: str

    def formatted(self) -> str:
        return f"{self.street}, {self.city}, {self.state} {self.zip_code}"

class Money(BaseModel):
    """Value object for monetary values."""
    amount: float
    currency: str = "USD"

    def __add__(self, other: "Money") -> "Money":
        if self.currency != other.currency:
            raise ValueError("Currency mismatch")
        return Money(amount=self.amount + other.amount, currency=self.currency)
```

---

## 5. Model Rules

| Rule | Description |
|------|-------------|
| `extra="forbid"` | Reject unknown fields in request models |
| Validation at boundary | Validate input at API layer, trust internally |
| Separate concerns | Request ≠ Response ≠ Domain entity |
| No sensitive data | Never expose passwords, tokens, or secrets in responses |
| Immutable value objects | Value objects are frozen (no mutation after creation) |
| Domain logic in entities | Business logic lives on domain entities, not services |
| Artifact metadata | Versioned artifacts should carry metadata blocks when applicable |
