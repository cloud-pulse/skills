# Shared Types Template

**Purpose:** Standard templates for shared types between frontend and backend  
**Pattern:** Shared schema definitions for API contracts
**Compatibility Note:** Shared types should reflect versioned artifact contracts and project state when applicable.

---

## 1. Shared TypeScript Types

```typescript
// frontend/src/types/api.ts
export interface ApiResponse<T> {
  success: boolean;
  data: T | null;
  message?: string;
}

export interface ApiError {
  success: false;
  error: string;
  detail?: string;
  code: string;
}

export interface PaginatedResponse<T> {
  items: T[];
  total: number;
  page: number;
  page_size: number;
  total_pages: number;
}

export interface PaginationParams {
  page?: number;
  page_size?: number;
  sort_by?: string;
  sort_order?: 'asc' | 'desc';
}
```

```typescript
// frontend/src/types/domain.ts
export interface User {
  id: string;
  email: string;
  name: string;
  role: 'admin' | 'user' | 'viewer';
  is_active: boolean;
  created_at: string;
  updated_at: string;
}

export interface UserCreateRequest {
  email: string;
  name: string;
  password: string;
  role?: string;
  bio?: string;
}

export interface UserUpdateRequest {
  name?: string;
  bio?: string;
}
```

---

## 2. Shared Python Types (Pydantic)

```python
# backend/app/models/shared.py
from pydantic import BaseModel, Field
from typing import Generic, TypeVar, Optional

T = TypeVar("T")

class PaginatedResponse(BaseModel, Generic[T]):
    """Generic paginated response — mirrors frontend types."""
    items: list[T]
    total: int
    page: int = Field(ge=1)
    page_size: int = Field(ge=1, le=100)
    total_pages: int = Field(ge=0)

    @classmethod
    def create(cls, items: list[T], total: int, page: int, page_size: int):
        return cls(
            items=items,
            total=total,
            page=page,
            page_size=page_size,
            total_pages=(total + page_size - 1) // page_size,
        )
```

---

## 3. API Contract Documentation Format

```yaml
# shared/api-contract.yaml
openapi: 3.1.0
info:
  title: Project API
  version: 1.0.0

paths:
  /api/v1/users:
    get:
      summary: List users
      parameters:
        - name: page
          in: query
          schema: { type: integer, default: 1 }
        - name: page_size
          in: query
          schema: { type: integer, default: 20 }
      responses:
        '200':
          description: Paginated user list
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/PaginatedUserResponse'
```

---

## 4. Shared Constants

```typescript
// frontend/src/lib/constants.ts
export const API_BASE_URL = import.meta.env.VITE_API_BASE_URL || '/api/v1';

export const PAGINATION = {
  DEFAULT_PAGE_SIZE: 20,
  MAX_PAGE_SIZE: 100,
} as const;

export const ROLES = {
  ADMIN: 'admin',
  USER: 'user',
  VIEWER: 'viewer',
} as const;

export const HTTP_STATUS = {
  OK: 200,
  CREATED: 201,
  NO_CONTENT: 204,
  BAD_REQUEST: 400,
  UNAUTHORIZED: 401,
  FORBIDDEN: 403,
  NOT_FOUND: 404,
  CONFLICT: 409,
  INTERNAL_SERVER_ERROR: 500,
} as const;
```

```python
# backend/app/core/constants.py
from enum import Enum

class UserRole(str, Enum):
    ADMIN = "admin"
    USER = "user"
    VIEWER = "viewer"

class PaginationDefaults:
    PAGE_SIZE = 20
    MAX_PAGE_SIZE = 100

---

## Artifact Contract Notes

- Keep shared types synchronized with approved API and data model artifacts
- Version shared contracts when the API changes
