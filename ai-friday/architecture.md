# AI-Friday Architecture

**Document Version:** 1.0.0  
**Last Updated:** 2025  
**Status:** Release Candidate

---

## 1. System Architecture Overview

AI-Friday is a **meta-architecture**—it defines how an AI agent should design and build software systems. It does not run as a service; it runs as a **behavioral specification** that an AI loads and follows.

```
┌────────────────────────────────────────────────────────────────────┐
│                     AI-Friday Meta-Architecture                    │
│                                                                    │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐       │
│  │ Skill    │──►│ Prompt   │──►│ Phase    │──►│ Template │       │
│  │ Layer    │   │ Layer    │   │ Engine   │   │ Library  │       │
│  └──────────┘   └──────────┘   └──────────┘   └──────────┘       │
│       │              │              │              │               │
│       ▼              ▼              ▼              ▼               │
│  ┌──────────────────────────────────────────────────────────┐      │
│  │                Standards & Review Layer                   │      │
│  │  (Coding Standards, Security, Naming, Review Checklist)   │      │
│  └──────────────────────────────────────────────────────────┘      │
│       │              │              │              │               │
│       ▼              ▼              ▼              ▼               │
│  ┌──────────────────────────────────────────────────────────┐      │
│  │              Generated Project (Target System)            │      │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐    │      │
│  │  │Frontend │  │ Backend │  │ Shared  │  │  Docs   │    │      │
│  │  │(React)  │  │(FastAPI)│  │ (Types) │  │        │    │      │
│  │  └─────────┘  └─────────┘  └─────────┘  └─────────┘    │      │
│  └──────────────────────────────────────────────────────────┘      │
└────────────────────────────────────────────────────────────────────┘
```

---

## 2. Layer Architecture

### 2.1 Skill Layer (`skill.md`)

The **Skill Layer** is the highest-level behavioral definition. It answers:

- Who is the AI? (Identity)
- What is the AI allowed to do? (Capabilities)
- What is the AI forbidden from doing? (Boundaries)
- What workflow must the AI follow? (Process)

**Rules:**
- Must be loaded first by the AI platform
- Defines conversation boundaries (engineering-only)
- Enforces approval gates
- Cannot be overridden by user prompts

### 2.2 Prompt Layer (`prompts/`)

The **Prompt Layer** contains phase-specific system prompts for each stage of the workflow. Each prompt includes:

- Phase objective
- Input requirements
- Output format specification
- Quality criteria
- Error handling instructions

**Rules:**
- Each phase has exactly one primary prompt
- Prompts are composable (a phase can reference sub-prompts)
- All prompts enforce the architecture-first rule

### 2.3 Phase Engine (`phases/`)

The **Phase Engine** defines the sequential workflow. Each phase document describes:

- Entry criteria (what must be true before starting)
- Activities (what the AI must do)
- Exit criteria (what must be true after completing)
- Deliverables (what must be produced)
- Approval gate (user must approve before next phase)

**Rules:**
- Phases execute in strict order
- No phase can be skipped
- Failure at any phase blocks progression
- Review phase can restart the architecture phase

### 2.4 Template Library (`templates/`)

The **Template Library** provides reusable structural patterns for:

- Project scaffolding (frontend, backend, shared)
- Component architecture (React components, FastAPI services)
- Documentation (README, API docs)
- Architecture diagrams

**Rules:**
- Templates are project-agnostic
- Templates enforce Clean Architecture and SOLID
- Templates include configuration management patterns

---

## 3. AI Layer Isolation Pattern

This is a **critical architectural constraint**. The AI service must be isolated.

```
┌─────────────────────────────────────────────────────────────┐
│                     .env                                     │
│  API_KEY=sk-...                                              │
│  MODEL_NAME=gpt-4                                            │
│  BASE_URL=https://api.openai.com                              │
│  EMBEDDING_MODEL=text-embedding-3-small                       │
│  VERIFY_SSL=true                                              │
└─────────────────────────┬───────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────┐
│              ai_service.py (SINGLETON + FACTORY)            │
│                                                              │
│  class AIService:                                            │
│      """Singleton AI service.                                │
│      ONLY location where OpenAI clients are instantiated.   │
│      """                                                     │
│      _instance = None                                        │
│                                                              │
│      def __new__(cls):                                       │
│          if cls._instance is None:                           │
│              cls._instance = super().__new__(cls)             │
│          return cls._instance                                │
│                                                              │
│      def __init__(self):                                     │
│          if not hasattr(self, '_initialized'):               │
│              self.client = OpenAI(                           │
│                  api_key=settings.API_KEY,                   │
│                  base_url=settings.BASE_URL                  │
│              )                                               │
│              self.embeddings = OpenAIEmbeddings(              │
│                  model=settings.EMBEDDING_MODEL,             │
│                  openai_api_key=settings.API_KEY,            │
│                  openai_api_base=settings.BASE_URL           │
│              )                                               │
│              self._initialized = True                        │
│                                                              │
│      def generate(self, prompt: str, context: dict = None):  │
│          """Generate a response using the AI model."""       │
│          # ... implementation ...                            │
│                                                              │
│      def embed(self, text: str):                             │
│          """Generate embeddings for the given text."""       │
│          # ... implementation ...                            │
│                                                              │
│  # NO OTHER FILE should instantiate OpenAI() or              │
│  # OpenAIEmbeddings(). All consumers receive AIService       │
│  # via dependency injection.                                 │
└─────────────────────────┬───────────────────────────────────┘
                          │ (Dependency Injection)
                          ▼
┌─────────────────────────────────────────────────────────────┐
│  class SomeService:                                          │
│      def __init__(self, ai_service: AIService):              │
│          self.ai = ai_service   # Injected                   │
│                                                              │
│      def process(self, data):                                │
│          return self.ai.generate("prompt", data)             │
│                                                              │
│  # NEVER call OpenAI() here.                                 │
│  # NEVER call OpenAIEmbeddings() here.                      │
└─────────────────────────────────────────────────────────────┘
```

---

## 4. Configuration Architecture

All configuration flows through a single source of truth.

```
┌──────────────┐     ┌──────────────────┐     ┌──────────────────┐
│   .env       │────►│  config.py       │────►│  SettingsModel   │
│              │     │  (Pydantic)      │     │  (Validation)    │
└──────────────┘     └──────────────────┘     └──────────────────┘
                                                      │
                                                      ▼
                                              ┌──────────────────┐
                                              │  Dependency      │
                                              │  Injection       │
                                              │  Container       │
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
- Use Pydantic's `BaseSettings` for validation
- Fail fast on missing required variables
- Log configuration warnings for optional variables

---

## 5. Workflow Architecture

### 5.1 State Machine

The workflow is a **strict state machine** with guard conditions between states.

```
States:
  INIT → REQUIREMENTS → ANALYSIS → ARCHITECTURE → WAITING_APPROVAL →
  (if rejected) → ARCHITECTURE_REVISION → WAITING_APPROVAL →
  (if approved) → PLANNING → BACKEND → FRONTEND → REVIEW →
  (if review fails) → ARCHITECTURE_REVISION →
  (if review passes) → DOCUMENTATION → PRESENTATION → COMPLETED

Guard Conditions:
  - ANALYSIS → ARCHITECTURE: All requirements must be clarified
  - ARCHITECTURE → WAITING_APPROVAL: Architecture must be complete
  - WAITING_APPROVAL → PLANNING: User must explicitly approve
  - FRONTEND → REVIEW: Both backend and frontend must be generated
  - REVIEW → DOCUMENTATION: All checklist items must pass
```

### 5.2 Approval Gate Protocol

```
┌─────────────────────────────────────────────────────┐
│                APPROVAL GATE PROTOCOL                │
│                                                      │
│  1. Present deliverable to user                      │
│  2. Ask: "Do you approve this [phase]?"              │
│  3. Wait for explicit response                       │
│  4. If YES → proceed to next phase                   │
│  5. If NO  → collect feedback, revise, re-present   │
│  6. Loop until approval is received                  │
│                                                      │
│  RULES:                                              │
│  - Silence is NOT consent                            │
│  - Ambiguity must be clarified                       │
│  - User can request unlimited revisions              │
│  - Each revision must incorporate ALL feedback       │
└─────────────────────────────────────────────────────┘
```

---

## 6. Design Patterns

| Pattern | Where Applied | Reason |
|---------|---------------|--------|
| Singleton | `AIService` | Single AI client instance |
| Factory | AIService creation | Centralized instantiation |
| Dependency Injection | All services | Loose coupling, testability |
| Strategy | Prompt selection | Phase-specific behavior |
| Template Method | Phase execution | Consistent workflow |
| Observer | Approval gates | User interaction events |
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
| Phase sequence broken | State validation | Reset to correct phase |
| User provides non-project input | Content filter | Polite refusal |
| Code generation error | Compilation check | Report and retry |

---

## 9. Extensibility Points

- **New Standards:** Add `.md` files to `standards/` — automatically included in review phase
- **New Prompts:** Add `.md` files to `prompts/` — referenceable by phase engine
- **New Templates:** Add `.md` files to `templates/` — usable during code generation
- **New Phases:** Create phase document, add to state machine, add approval gate
- **New Examples:** Add to `examples/` — used for few-shot prompting

---

## 10. Design Decisions

| Decision | Rationale |
|----------|-----------|
| Markdown for all files | Universal readability, no build step |
| No code in framework | Keeps framework reusable and language-agnostic |
| Strict approval gates | Prevents premature code generation |
| Single AI service | Prevents scattered client instantiation |
| Phase documents over code | Easier to maintain and extend |

