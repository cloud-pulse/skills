# AI-Friday Architecture

**Document Version:** 2.0.0  
**Last Updated:** 2026  
**Status:** Release Candidate

---

## 1. System Architecture Overview

AI-Friday is an **engineering operating system** for AI-assisted software delivery. It does not behave like a chatbot or a code generator. It behaves like a deterministic workflow controller that reads artifacts, detects phase state, enforces approvals, and emits structured outputs.

```
┌──────────────────────────────────────────────────────────────────────────┐
│                         AI-Friday Engineering OS                         │
│                                                                          │
│  ┌──────────────┐   ┌──────────────┐   ┌──────────────┐   ┌───────────┐  │
│  │ skill.md     │──►│ commands/    │──►│ workflows/   │──►│ schemas/  │  │
│  │ behavior     │   │ contracts    │   │ modules      │   │ contracts │  │
│  └──────────────┘   └──────────────┘   └──────────────┘   └───────────┘  │
│          │                    │                    │               │     │
│          ▼                    ▼                    ▼               ▼     │
│  ┌───────────────────────────────────────────────────────────────────┐   │
│  │ docs/ + standards/ + prompts/ + templates/ + examples/ + phases/ │   │
│  │ Compatibility, guidance, and generation assets                    │   │
│  └───────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  ┌───────────────────────────────────────────────────────────────────┐   │
│  │ Generated Project Artifact Store: .ai-friday/                    │   │
│  │ problem-statement.md, requirements.vN.md, architecture.vN.md,   │   │
│  │ implementation-plan.vN.md, review.vN.md, status.json,           │   │
│  │ project.json, changelog.md                                       │   │
│  └───────────────────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Layer Architecture

### 2.1 Behavior Layer (`skill.md`)

The behavior layer defines identity, boundaries, approval discipline, and artifact-first rules.

Rules:

- Must be loaded first by the AI platform
- Defines conversation boundaries
- Enforces artifact-driven execution
- Cannot be overridden by user prompts

### 2.2 Command Layer (`commands/`)

The command layer defines independent user-invokable operations.

Rules:

- Each command has a name, purpose, inputs, outputs, dependencies, and approval requirements
- Commands are independent and resumable
- Commands must read from and write to `.ai-friday/`

### 2.3 Workflow Layer (`workflows/`)

The workflow layer defines modular engineering modules.

Rules:

- Workflows are reusable across commands
- Workflows declare validation rules and definition of done
- Workflows support future plug-ins without changing core behavior

### 2.4 Schema Layer (`schemas/`)

The schema layer defines machine-readable contracts for project state and structured outputs.

Rules:

- JSON Schema is used for portability
- Schemas govern artifact metadata, project state, command output, and handoff packages

### 2.5 Compatibility Layer (`prompts/`, `templates/`, `phases/`, `examples/`, `standards/`)

The compatibility layer preserves the original repository assets while the operating model transitions to the new architecture.

Rules:

- Existing content is preserved
- Legacy phase docs remain useful for human reference
- New behavior should prefer command/workflow/schema contracts

---

## 3. AI Layer Isolation Pattern

This is a **critical architectural constraint**. The AI service must be isolated.

```
┌─────────────────────────────────────────────────────────────┐
│                          .env                                │
│  API_KEY=sk-...                                              │
│  MODEL_NAME=gpt-4                                            │
│  BASE_URL=https://api.openai.com                             │
│  EMBEDDING_MODEL=text-embedding-3-small                      │
│  VERIFY_SSL=true                                             │
└─────────────────────────┬───────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────┐
│              ai_service.py (SINGLETON + FACTORY)            │
│                                                             │
│  class AIService:                                           │
│      ONLY location where OpenAI clients are instantiated.   │
│                                                             │
│  All consumers receive AIService via dependency injection.  │
└─────────────────────────┬───────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│  Application / workflow services                             │
│  Consume the AI service without instantiating clients.      │
└─────────────────────────────────────────────────────────────┘
```

---

## 4. Configuration Architecture

All configuration flows through a single source of truth.

```
┌──────────────┐     ┌──────────────────┐     ┌──────────────────┐
│   .env       │────►│  config.py       │────►│  SettingsModel   │
└──────────────┘     └──────────────────┘     └──────────────────┘
                                                      │
                                                      ▼
                                              ┌──────────────────┐
                                              │  Dependency      │
                                              │  Injection       │
                                              └──────────────────┘
```

### 4.1 Environment Variables

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `API_KEY` | Yes | — | OpenAI-compatible API key |
| `MODEL_NAME` | Yes | — | Model identifier (e.g., gpt-4) |
| `BASE_URL` | Yes | — | API base URL |
| `EMBEDDING_MODEL` | Yes | — | Embedding model name |
| `VERIFY_SSL` | No | `true` | SSL verification flag |

### 4.2 Configuration Rules

- All configuration comes from `.env` — never hardcoded
- Use Pydantic `BaseSettings` for validation
- Fail fast on missing required variables
- Log configuration warnings for optional variables

---

## 5. Workflow Architecture

### 5.1 State Model

The workflow is a deterministic state system driven by artifact presence and approval state.

```
INIT → INTAKE → NORMALIZATION → REQUIREMENTS → ANALYSIS → ARCHITECTURE
  → WAITING_APPROVAL → IMPLEMENTATION → BACKEND → FRONTEND → REVIEW
  → DOCUMENTATION → PRESENTATION → EXPORT → RESUME

Guard Conditions:
  - ANALYSIS → ARCHITECTURE: requirements must be clear
  - ARCHITECTURE → IMPLEMENTATION: architecture must be approved
  - IMPLEMENTATION → BACKEND/FRONTEND: plan must be approved
  - REVIEW → DOCUMENTATION: review must pass or be explicitly resolved
```

### 5.2 Approval Gate Protocol

```
┌─────────────────────────────────────────────────────┐
│                APPROVAL GATE PROTOCOL                │
│                                                      │
│  1. Present deliverable to user                      │
│  2. Ask for explicit approval                        │
│  3. Wait for explicit response                       │
│  4. If YES → record approval and proceed             │
│  5. If NO  → collect feedback, revise, re-present    │
│  6. Loop until approval is received                  │
└─────────────────────────────────────────────────────┘
```

---

## 6. Design Patterns

| Pattern | Where Applied | Reason |
|---------|---------------|--------|
| Singleton | `AIService` | Single AI client instance |
| Factory | AIService creation | Centralized instantiation |
| Dependency Injection | All services | Loose coupling, testability |
| Strategy | Command selection | Phase-specific behavior |
| Template Method | Workflow execution | Consistent orchestration |
| Repository | Data access | Abstraction over storage |

---

## 7. Security Architecture

- All secrets in `.env` (never in code)
- SSL verification configurable but enforced by default
- No hardcoded credentials
- Input validation at all boundaries
- Logging without sensitive data
- Rate limiting on AI service calls (configurable)

---

## 8. Failure Modes & Recovery

| Failure Mode | Detection | Recovery |
|--------------|-----------|----------|
| Missing `.env` | Config load | Fail fast with clear message |
| API key invalid | First AI call | Log error, report to user |
| Artifact state incomplete | Status synthesis | Ask for missing files or normalize inputs |
| Approval missing | Gate evaluation | Pause and request approval |
| User provides non-project input | Content filter | Polite refusal |

---

## 9. Extensibility Points

- **New Commands:** Add `.md` files to `commands/`
- **New Workflows:** Add `.md` files to `workflows/`
- **New Schemas:** Add `.json` files to `schemas/`
- **New Standards:** Add `.md` files to `standards/`
- **New Prompts:** Add `.md` files to `prompts/`
- **New Templates:** Add `.md` files to `templates/`
- **New Compatibility Docs:** Add `.md` files to `docs/`

---

## 10. Design Decisions

| Decision | Rationale |
|----------|-----------|
| Markdown plus JSON Schema | Human readability and machine portability |
| Artifact-first execution | Deterministic, resumable behavior |
| Modular command/workflow split | Future extensibility without core rewrites |
| `.ai-friday/` source of truth | Stable project state across assistants |
| Legacy compatibility layer | Preserves existing work while modernizing architecture |

