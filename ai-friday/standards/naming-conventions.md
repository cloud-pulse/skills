# Naming Conventions

**Version:** 2.0.0  
**Audience:** All generated code, documentation, and workflow artifacts  
**Enforcement:** Review Phase (Phase 7)

---

## 1. Project Naming

| Element | Convention | Example |
|---------|------------|---------|
| Project | PascalCase | `AI-Friday`, `TaskManager` |
| Repository | kebab-case | `ai-friday`, `task-manager` |
| Package name | lowercase | `@aifriday/core`, `task-manager` |

---

## 2. Directory Naming

| Directory | Convention | Example |
|-----------|------------|---------|
| Feature modules | kebab-case | `user-management/` |
| Component directories | PascalCase | `UserCard/` |
| Utility directories | camelCase | `utils/`, `helpers/` |
| Configuration | lowercase | `config/`, `settings/` |
| Documentation | lowercase | `docs/`, `guides/` |
| Tests | kebab-case | `unit-tests/`, `integration-tests/` |

---

## 3. File Naming

### 3.1 General Rules

- Use **kebab-case** for all files except React components
- React component files use **PascalCase** (matches component name)
- Test files mirror source file name with `.test` or `.spec` suffix
- Index files should be avoided (prefer explicit names)
- Approved artifacts use version suffixes: `.v1.md`, `.v2.md`, etc.
- Canonical project state files use fixed names inside `.ai-friday/`

### 3.2 By Language

| Language | Convention | Examples |
|----------|------------|----------|
| Python modules | snake_case | `user_service.py`, `api_routes.py` |
| TypeScript modules | kebab-case | `user-service.ts`, `api-routes.ts` |
| React components | PascalCase | `UserCard.tsx`, `Navbar.tsx` |
| CSS/SCSS modules | kebab-case | `user-card.module.css` |
| Configuration | kebab-case | `vite.config.ts`, `docker-compose.yml` |
| Documentation | kebab-case | `architecture.md`, `api-docs.md` |
| Artifact versions | kebab-case with version suffix | `requirements.v1.md`, `architecture.v2.md` |

### 3.3 Special Files

| File | Name | Reason |
|------|------|--------|
| Entry point | `main.py` / `main.tsx` | Industry standard |
| App component | `App.tsx` | Convention |
| Route definition | `routes.ts` / `router.py` | Clarity |
| Service definition | `*.service.ts` / `*_service.py` | Pattern clarity |
| Type definitions | `types.ts` / `models.py` | Convention |

---

## 4. Code Naming

### 4.1 Identifiers

| Element | Convention | Example |
|---------|------------|---------|
| Classes | PascalCase | `UserService`, `ApiClient` |
| Interfaces | PascalCase (no prefix) | `UserProps`, `ApiResponse` |
| Types | PascalCase | `UserStatus`, `ApiError` |
| Functions | camelCase | `getUser()`, `validateInput()` |
| Methods | camelCase | `fetchData()`, `processOrder()` |
| Variables | camelCase | `userName`, `apiResponse` |
| Constants | UPPER_SNAKE_CASE | `MAX_RETRIES`, `API_BASE_URL` |
| Enum values | UPPER_SNAKE_CASE | `ADMIN`, `USER`, `GUEST` |
| Private members | Prefix with `_` | `_internalMethod()`, `_cache` |
| Boolean variables | Prefix with `is`, `has`, `should` | `isActive`, `hasPermission` |

### 4.2 Python-Specific

```python
# ✅ Good naming
class UserService:
    """Service for user-related operations."""
    
    def get_active_users(self) -> list[User]:
        """Return all active users."""
        pass

# ❌ Bad naming
class usr_svc:
    def get_act_usr(self):
        pass
```

### 4.3 TypeScript-Specific

```typescript
// ✅ Good naming
interface UserProfile {
  readonly id: string;
  displayName: string;
  isEmailVerified: boolean;
}

type UserStatus = 'active' | 'inactive' | 'suspended';

// ❌ Bad naming
interface user_profile {
  id: string;
  DisplayName: string;
  email_verified: boolean;
}
```

---

## 5. API Naming

### 5.1 REST Endpoints

| Resource | Endpoint | Convention |
|----------|----------|------------|
| Collection | `/api/v1/users` | Plural noun |
| Single item | `/api/v1/users/{id}` | ID path param |
| Nested | `/api/v1/users/{id}/posts` | Resource hierarchy |
| Actions | `/api/v1/users/{id}/activate` | Verb for actions |

### 5.2 HTTP Methods

| Action | Method | Response |
|--------|--------|----------|
| List | `GET` | 200 + array |
| Create | `POST` | 201 + object |
| Update | `PUT` / `PATCH` | 200 + object |
| Delete | `DELETE` | 204 (no content) |

---

## 6. Database Naming

### 6.1 Tables & Columns

| Element | Convention | Example |
|---------|------------|---------|
| Table names | snake_case, plural | `users`, `post_comments` |
| Primary key | `id` | Always `id` |
| Foreign key | `{table}_id` | `user_id`, `post_id` |
| Column names | snake_case | `created_at`, `first_name` |
| Join tables | `{table1}_{table2}` | `users_roles` |
| Indexes | `idx_{table}_{column}` | `idx_users_email` |

---

## 7. Environment Variable Naming

| Convention | Example | Description |
|------------|---------|-------------|
| UPPER_SNAKE | `API_KEY` | All env vars |
| Prefix with app | `APP_DATABASE_URL` | Avoid conflicts |
| Group with prefix | `DB_HOST`, `DB_PORT` | Related vars |

---

## 8. Documentation Naming

| Document | Name | Purpose |
|----------|------|---------|
| README | `README.md` | Project overview |
| API docs | `api.md` or `api-docs.md` | API reference |
| Architecture | `architecture.md` | System design |
| Changelog | `CHANGELOG.md` | Version history |
| Contributing | `CONTRIBUTING.md` | Contribution guide |
| License | `LICENSE` | License information |
| Project state | `project.json`, `status.json`, `changelog.md` | Artifact-first workflow state |

---

## 9. Anti-Patterns to Avoid

- **Hungarian notation** — `strName`, `intCount` (redundant with type systems)
- **Abbreviations** — `usr`, `svc`, `mgr` (always spell out)
- **Single-letter names** — `x`, `y`, `z` (except loop counters)
- **Leading underscores for public** — `_name` means private
- **Double underscores** — Python name mangling is rarely needed
- **Same name, different case** — `user`, `User`, `USER` in same scope

