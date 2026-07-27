# Coding Standards

**Version:** 2.0.0  
**Audience:** All generated code and workflow artifacts  
**Enforcement:** Review Phase (Phase 7)

---

## 1. General Principles

- **Readability > Cleverness.** Code is written for humans first.
- **Consistency.** Follow the established patterns in the project.
- **Simplicity.** Prefer simple solutions over complex abstractions.
- **Explicitness.** Be explicit about intent. Avoid magic.
- **Artifact Awareness.** Generated deliverables must carry metadata and version history.
- **Determinism.** Same inputs and approvals should produce the same next step.

---

## 2. Language-Agnostic Standards

### 2.1 Formatting

- Use **4 spaces** for indentation (Python) or **2 spaces** (TypeScript/React)
- Maximum line length: **100 characters** (Python), **120 characters** (TypeScript)
- Trailing whitespace: **Not allowed**
- End files with a **single newline**

### 2.2 Naming

| Element | Convention | Example |
|---------|------------|---------|
| Classes | PascalCase | `UserService`, `ApiClient` |
| Functions | camelCase | `getUser()`, `validateInput()` |
| Variables | camelCase | `userName`, `apiResponse` |
| Constants | UPPER_SNAKE | `MAX_RETRIES`, `API_BASE_URL` |
| Files/Dirs | kebab-case | `user-service.ts`, `api-routes/` |
| Private members | Prefix with `_` | `_internalMethod()` |

### 2.3 Comments

- **Document WHY**, not WHAT (the code shows what)
- Use **docstrings** for public APIs
- Use **inline comments** for complex logic only
- **No commented-out code** — delete it
- **No TODO/FIXME** without a ticket reference

### 2.4 Error Handling

- Never swallow exceptions silently
- Always log errors with context
- Use custom exception types for domain errors
- Fail fast on configuration errors
- Graceful degradation for non-critical failures

### 2.5 Artifact Output Standards

- Version every generated artifact
- Include a metadata block when the artifact is approval-gated
- Do not overwrite approved artifacts; create a new version instead
- Update the changelog when an artifact version changes

---

## 3. TypeScript / React Standards

### 3.1 TypeScript

```typescript
// ✅ Good: Explicit types at boundaries
interface User {
  id: string;
  name: string;
  email: string;
}

function getUser(id: string): Promise<User> {
  // ...
}

// ❌ Bad: Using any
function getUser(id: string): Promise<any> {
  // ...
}

// ✅ Good: Strict null checks
function findUser(id: string): User | null {
  // ...
}

// ❌ Bad: Loose null handling
function findUser(id: string): User | undefined {
  // ...
}
```

### 3.2 React Components

```typescript
// ✅ Good: Single responsibility, typed props
interface UserCardProps {
  user: User;
  onDelete: (id: string) => void;
}

export function UserCard({ user, onDelete }: UserCardProps) {
  return (
    <div className="p-4 border rounded-lg">
      <h3>{user.name}</h3>
      <button onClick={() => onDelete(user.id)}>Delete</button>
    </div>
  );
}

// ❌ Bad: Mixed concerns, no props interface
export function UserCard(props: any) {
  // ...
}
```

### 3.3 Hooks

- One hook per file (unless tightly coupled)
- Custom hooks must return typed values
- Hooks should not contain render logic

### 3.4 State Management

- Use **React Query** for server state
- Use **React context** sparingly (for truly global state)
- Local state stays in components (useState, useReducer)

---

## 4. Python / FastAPI Standards

### 4.1 Type Hints

```python
# ✅ Good: Full type hints
from typing import Optional
from pydantic import BaseModel

class UserCreate(BaseModel):
    name: str
    email: str
    age: Optional[int] = None

def create_user(user: UserCreate) -> User:
    # ...
    pass

# ❌ Bad: No type hints
def create_user(user):
    # ...
    pass
```

### 4.2 FastAPI Routes

```python
# ✅ Good: Route handlers are thin
@router.post("/users", response_model=User)
async def create_user(
    user: UserCreate,
    service: UserService = Depends(get_user_service)
):
    return await service.create(user)

# ❌ Bad: Business logic in route
@router.post("/users")
async def create_user(user: UserCreate, db: Session = Depends(get_db)):
    # 50 lines of business logic here
    pass
```

### 4.3 Service Layer

- All business logic lives in services
- Services receive dependencies through constructor injection
- Services never depend on HTTP details

### 4.4 Pydantic Models

- Use Pydantic v2 (`BaseModel`)
- Separate **request models** from **response models**
- Use `ConfigDict` for strict mode
- Validate at boundaries, trust internally

---

## 5. File Organization

### 5.1 Maximum File Size

- **Python:** 400 lines max
- **TypeScript:** 300 lines max
- **React Components:** 200 lines max
- If a file exceeds these limits, **refactor into smaller files**

### 5.2 Imports Order

**Python:**
1. Standard library
2. Third-party libraries
3. Local modules
4. (Blank line between groups)

**TypeScript:**
1. External libraries
2. Internal modules
3. Relative imports
4. CSS/Asset imports

### 5.3 Export Rules

- **Python:** Use `__all__` to control exports
- **TypeScript:** Use named exports (avoid default exports)
- Each file should export **2-5 items** on average

---

## 6. Dependency Management

- Minimize dependencies — every dependency is a risk
- Pin major versions (e.g., `fastapi>=0.100.0,<1.0.0`)
- Use `npm` for frontend, `pip` for backend
- Keep `requirements.txt` and `package.json` up to date
- No deprecated packages

---

## 7. Configuration Standards

- All configuration in `.env`
- Validate with Pydantic (`BaseSettings`)
- Provide default values where safe
- Fail fast on missing required configuration
- Never commit `.env` files to version control

---

## 8. Workflow Artifact Standards

- Commands should be independent and artifact-driven
- Commands should declare inputs, outputs, and dependencies explicitly
- All command outputs should be structured and resumable
- The `.ai-friday/` directory is the source of truth for project state

