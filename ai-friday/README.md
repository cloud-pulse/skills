# AI-Friday Engineering Skill Framework

**Version:** 1.0.0  
**Status:** Release Candidate  
**Audience:** Senior AI Engineers & Software Architects  
**License:** MIT

---

## Overview

AI-Friday is a **reusable meta-framework** that guides AI agents through the complete software development lifecycle for production-grade applications. It enforces Clean Architecture, SOLID principles, security standards, and a rigorous approval-gated workflow—ensuring that no code is generated before architecture is approved.

This framework is **project-agnostic**. It does not contain application logic. Instead, it describes **how the AI should behave** while building any software project.

---

## Philosophy

| Principle | Description |
|-----------|-------------|
| **Architecture First** | Never generate code before architecture approval. |
| **Separation of Concerns** | AI layer, business logic, and infrastructure must be isolated. |
| **Reusability** | Every component is designed to be reused across projects. |
| **Production Readiness** | Security, logging, error handling, and configuration are non-negotiable. |
| **Approval Gating** | Every major phase requires explicit user approval before proceeding. |

---

## Quickstart

```bash
# 1. Clone or copy the framework into your project
cp -r ai-friday /path/to/your/project/.ai-friday

# 2. Load the skill definition
#    (Method depends on your AI platform)
load_skill --file .ai-friday/skill.md

# 3. Begin a new project
#    The framework will guide you step-by-step
```

---

## Framework Structure

```
ai-friday/
├── README.md                           # This file
├── architecture.md                     # Full architecture documentation
├── skill.md                            # Core AI skill definition
├── instructions.md                     # How to invoke and use the framework
│
├── standards/                          # Quality & compliance checklists
├── prompts/                            # System prompts for each phase
├── templates/                          # Reusable project templates
├── phases/                             # Detailed phase workflows
├── examples/                           # Example outputs
└── config/                             # AI layer configuration
```

---

## Workflow

```
Requirements → Analysis → Architecture → [Approval Gate]
    ↓ (rejected) ← ← ← ← ← ← ← ← ← ← ← ← ← ← ← ←
    ↓ (approved)
Implementation Plan → Backend → Frontend → Review
    ↓ (issues found) → Architecture Revision → Re-approval
    ↓ (passed)
Documentation → Presentation → Finish
```

---

## When to Use This Framework

| Scenario | Recommended |
|----------|-------------|
| Building a new production-grade application | ✅ Yes |
| Adding a feature to an existing project | ✅ Yes (subset of phases) |
| Code review and audit | ✅ Yes (standards + review phase) |
| General chatbot conversation | ❌ No (politely refused) |
| Non-software questions | ❌ No (politely refused) |

---

## Tech Stack (Default)

- **Frontend:** React, TypeScript, Vite, npm, TailwindCSS, shadcn/ui, React Query, React Router
- **Backend:** Python, FastAPI, Pydantic, Uvicorn, OpenAI-compatible SDK, LangChain Embeddings
- **AI Layer:** Isolated single service with dependency injection

---

## Contribution

This framework is designed to be extended. To add a new standard, prompt, or phase:

1. Follow the naming conventions in `standards/naming-conventions.md`
2. Maintain the approval-gated workflow pattern
3. Keep all content project-agnostic
4. Submit via the standard review process

---

## License

MIT — Free to use, modify, and distribute.

