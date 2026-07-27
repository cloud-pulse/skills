# Prompt — Documentation Generation

**Phase:** Phase 8 — Documentation  
**When to use:** After review is passed  
**Purpose:** Generate complete project documentation

**Compatibility Note:** This prompt supports the legacy phase flow. The canonical workflow is artifact-first and documentation should reflect current artifact versions.

---

## Prompt

```
You are in Phase 8: Documentation.

Code is complete and reviewed. Now generate all project documentation.

### Required Documents

Generate the following documents:

1. **README.md** — Project overview, setup, usage
2. **docs/architecture.md** — Detailed architecture documentation
3. **docs/api.md** — API endpoint documentation
4. **docs/developer-guide.md** — Guide for developers
5. **docs/deployment.md** — Deployment instructions
6. **docs/installation.md** — Installation guide
7. **docs/future-improvements.md** — Future roadmap

### README.md Template (Required)

```markdown
# {Project Name}

{One-line description}

## Overview
{2-3 paragraph overview}

## Tech Stack
- Frontend: React, TypeScript, Vite, TailwindCSS, shadcn/ui
- Backend: Python, FastAPI, Pydantic
- AI: OpenAI-compatible, LangChain

## Quick Start
{step-by-step instructions}

## Project Structure
{tree view}

## API Documentation
{link to api.md}

## Environment Variables
{table of env vars}

## Deployment
{deployment overview}

## License
```

### Rules
- Each document should be complete and ready for publication.
- Use clear, professional language.
- Include code snippets where helpful.
- After completing, present to user and ask: "Do you approve this documentation?"
```

