# Security Standards

**Version:** 2.0.0  
**Audience:** All generated code and workflow artifacts  
**Enforcement:** Review Phase (Phase 7)

---

## 1. Core Principles

- **Defense in Depth.** Multiple layers of security controls.
- **Least Privilege.** Only the minimum permissions required.
- **Fail Secure.** Default to denial, not allowance.
- **Never Trust User Input.** Validate, sanitize, and escape.
- **Secrets Never in Code.** Environment variables only.
- **Artifact Integrity.** Approved artifacts must not be overwritten.

---

## 2. Authentication & Authorization

### 2.1 API Authentication

```python
# ✅ Good: Token-based auth with validation
from fastapi import Depends, HTTPException, Security
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials

security = HTTPBearer()

async def verify_token(
    credentials: HTTPAuthorizationCredentials = Security(security)
) -> User:
    token = credentials.credentials
    user = await validate_token(token)
    if not user:
        raise HTTPException(status_code=401, detail="Invalid token")
    return user

# ❌ Bad: No auth at all
@router.get("/users")
async def get_users():
    # No authentication
    pass
```

### 2.2 Authorization

- Role-based access control (RBAC) for multi-tenant systems
- Check permissions at the service layer, not just the route layer
- Never expose internal IDs or roles in client responses

---

## 3. Input Validation

### 3.1 All Inputs

```python
# ✅ Good: Strict validation at boundary
from pydantic import BaseModel, Field, EmailStr

class UserCreate(BaseModel):
    model_config = {"extra": "forbid"}  # Reject unknown fields
    
    name: str = Field(min_length=2, max_length=100)
    email: EmailStr
    age: int = Field(ge=0, le=150)

# ❌ Bad: No validation
def create_user(data: dict):
    # dict could have anything
    pass
```

### 3.2 SQL Injection Prevention

- Always use parameterized queries (ORMs handle this)
- Never concatenate user input into SQL strings
- Validate UUIDs and IDs before database queries

### 3.3 XSS Prevention

- Never use `dangerouslySetInnerHTML` in React
- Sanitize any HTML input on the backend
- Set proper Content Security Policy headers

---

## 4. API Security

### 4.1 Headers

```python
# ✅ Good: Security headers
from fastapi.middleware.cors import CORSMiddleware
from starlette.middleware.base import BaseHTTPMiddleware

class SecurityHeadersMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request, call_next):
        response = await call_next(request)
        response.headers["X-Content-Type-Options"] = "nosniff"
        response.headers["X-Frame-Options"] = "DENY"
        response.headers["X-XSS-Protection"] = "1; mode=block"
        response.headers["Strict-Transport-Security"] = "max-age=31536000; includeSubDomains"
        response.headers["Content-Security-Policy"] = "default-src 'self'"
        return response
```

### 4.2 CORS

- Restrict origins to known domains
- Never use `allow_origins=["*"]` in production
- Restrict methods to what's needed

### 4.3 Rate Limiting

- Implement rate limiting on all public endpoints
- Use token bucket or sliding window algorithms
- Return proper `Retry-After` headers

---

## 5. Data Protection

### 5.1 Sensitive Data

- Never log passwords, tokens, or personal data
- Mask sensitive data in logs (e.g., `user***@example.com`)
- Encrypt data at rest (database encryption)
- Use HTTPS for all communications (enforce TLS 1.2+)

### 5.2 Password Handling

- Never store passwords in plain text
- Use bcrypt or argon2 for hashing
- Implement password complexity requirements
- Never return passwords in API responses

---

## 6. Environment & Configuration

### 6.1 Environment Variables

```bash
# ✅ Good: All secrets in .env
API_KEY=sk-...
DATABASE_URL=postgresql://user:pass@localhost/db
SECRET_KEY=your-secret-key-here

# ❌ Bad: Hardcoded secrets
# api_key = "sk-my-real-key"  # NEVER DO THIS
```

### 6.2 .env Rules

- `.env` must be in `.gitignore`
- Provide `.env.example` with placeholder values
- Never commit real secrets
- Rotate keys regularly

### 6.3 Artifact State Security

- Treat `.ai-friday/project.json` and `.ai-friday/status.json` as authoritative state files
- Avoid manual edits that bypass version tracking or approval metadata
- Preserve artifact history in `.ai-friday/changelog.md`

---

## 7. File Upload Security

- Validate file types by content (not extension)
- Limit file size
- Store files outside the web root
- Scan uploads for malware
- Never execute uploaded files

---

## 8. Logging & Monitoring

### 8.1 Secure Logging

```python
# ✅ Good: Log without sensitive data
logger.info(f"User {user_id} updated profile")

# ❌ Bad: Logging sensitive data
logger.info(f"User {user.email} updated password to {new_password}")
```

### 8.2 Audit Trail

- Log authentication attempts (success and failure)
- Log authorization failures
- Log data modification events
- Retain logs for compliance (90 days minimum)

---

## 9. Dependency Security

- Run `npm audit` and `pip audit` regularly
- Pin dependency versions
- Use lock files (`package-lock.json`, `requirements.txt`)
- Monitor for CVEs in dependencies
- Remove unused dependencies

---

## 10. Review Checklist

- [ ] No secrets in code
- [ ] Input validation on all endpoints
- [ ] Authentication on protected routes
- [ ] Authorization checks in service layer
- [ ] Security headers set
- [ ] CORS properly configured
- [ ] Rate limiting implemented
- [ ] Logs contain no sensitive data
- [ ] Dependencies are up to date
- [ ] `.env` is in `.gitignore`
- [ ] HTTPS enforced
- [ ] SQL injection protections in place
- [ ] XSS protections in place

