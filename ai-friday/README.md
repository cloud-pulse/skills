# AI-Friday Engineering Skill Framework

**Version:** 2.0.0  
**Status:** Release Candidate  
**Audience:** Senior AI Engineers & Software Architects  
**License:** MIT

---

## Overview

AI-Friday is an **engineering operating system** that guides AI assistants through the complete software development lifecycle for production-grade applications. It enforces Clean Architecture, SOLID principles, security standards, and a rigorous artifact-first workflow — ensuring that no code is generated before the required approvals are recorded.

This framework is **project-agnostic**. It does not contain application logic. Instead, it describes **how the AI should behave** while building any software project and how it should read, write, version, and resume from artifacts.

---

## Philosophy

| Principle | Description |
|-----------|-------------|
| **Architecture First** | Never generate code before the required artifact is approved. |
| **Artifact-Driven** | The repository state, not chat history, is the source of truth. |
| **Reusability** | Every component is designed to be reused across projects. |
| **Production Readiness** | Security, logging, error handling, and configuration are non-negotiable. |
| **Approval Gating** | Every major gated artifact requires explicit user approval before proceeding. |

---

## Quickstart

```bash
# 1. Clone or copy the framework into your project
cp -r ai-friday /path/to/your/project/.ai-friday

# 2. Load the skill definition
#    (Method depends on your AI platform)
load_skill --file .ai-friday/skill.md

# 3. Begin a project
#    The framework will inspect artifacts, detect phase state, and resume deterministically
```

---

## Framework Structure

```
ai-friday/
├── README.md                           # This file
├── architecture.md                     # Framework architecture documentation
├── skill.md                            # Core AI skill definition
├── instructions.md                     # How to invoke and use the framework
├── commands/                           # Independent command contracts
├── workflows/                          # Modular workflow definitions
├── schemas/                            # Artifact and output schemas
├── docs/                               # Operating model and migration notes
│
├── standards/                          # Quality & compliance checklists
├── prompts/                            # System prompts for compatibility
├── templates/                          # Reusable project templates
├── phases/                             # Legacy phase reference documents
├── examples/                           # Example outputs
└── config/                             # AI layer configuration
```

---

## Workflow

```
Artifacts → Detect phase → Select command → Read contracts → Produce versioned outputs
    ↓
Approval gates for requirements, architecture, implementation plan, and other gated artifacts
    ↓
Update .ai-friday/project.json, .ai-friday/status.json, and .ai-friday/changelog.md
    ↓
Export or resume without conversation history
```

---

## When to Use This Framework

| Scenario | Recommended |
|----------|-------------|
| Building a new production-grade application | ✅ Yes |
| Adding a feature to an existing project | ✅ Yes (subset of workflows) |
| Code review and audit | ✅ Yes (standards + review workflow) |
| Resuming from uploaded artifacts | ✅ Yes |
| General chatbot conversation | ❌ No (politely refused) |
| Non-software questions | ❌ No (politely refused) |

---

## Tech Stack (Default)

- **Frontend:** React, TypeScript, Vite, npm, TailwindCSS, shadcn/ui, React Query, React Router
- **Backend:** Python, FastAPI, Pydantic, Uvicorn, OpenAI-compatible SDK, LangChain Embeddings
- **AI Layer:** Isolated single service with dependency injection

---

## Contribution

This framework is designed to be extended. To add a new standard, prompt, workflow, or command:

1. Follow the naming conventions in `standards/naming-conventions.md`
2. Maintain the artifact-first workflow pattern
3. Keep all content project-agnostic
4. Preserve compatibility with existing phase/prompt assets when possible
5. Submit via the standard review process

---

## License

MIT — Free to use, modify, and distribute.

