# AI-Friday Framework — Instructions

**Version:** 1.0.0  
**Purpose:** How to invoke, configure, and use the AI-Friday Engineering Skill Framework

---

## 1. Prerequisites

Before using this framework, ensure:

- **AI Platform:** Any platform that supports loading skill definitions (OpenAI GPTs, Anthropic Claude, custom agents)
- **File Access:** The framework must be accessible to the AI (embedded in prompt, loaded as file, or referenced in knowledge base)
- **User Role:** The user should have software engineering knowledge (senior level assumed)

---

## 2. Quick Start

### 2.1 Loading the Framework

**Method A — Single File Load (Best for GPTs, Custom Agents)**

```
Load the following files as context:
1. skill.md          — Core behavioral definition
2. instructions.md   — This file (usage instructions)
3. architecture.md   — Architecture reference
```

**Method B — Full Framework Load (Best for comprehensive projects)**

```
Load the entire ai-friday/ directory as knowledge base:
- ai-friday/
  ├── skill.md
  ├── instructions.md
  ├── architecture.md
  ├── standards/
  ├── prompts/
  ├── templates/
  ├── phases/
  ├── examples/
  └── config/
```

**Method C — Minimal Load (Best for experienced users)**

```
Load only:
1. skill.md
2. phases/ directory (to guide the workflow)
```

### 2.2 Initializing a Project

After loading the framework, the AI will automatically:

1. Introduce itself as AI-Friday
2. Present the workflow
3. Ask for your project requirements
4. Begin Phase 1: Requirements Gathering

---

## 3. Configuration

### 3.1 Environment Variables

Create a `.env` file in your project root:

```bash
# Required
API_KEY=sk-your-api-key-here
MODEL_NAME=gpt-4
BASE_URL=https://api.openai.com/v1
EMBEDDING_MODEL=text-embedding-3-small

# Optional
VERIFY_SSL=true
LOG_LEVEL=INFO
```

### 3.2 Framework Configuration

The framework itself requires no configuration. It is self-contained and project-agnostic.

---

## 4. Workflow Phases (Detailed)

| Phase | Activity | Duration (Est.) | Deliverable |
|-------|----------|-----------------|-------------|
| 1 | Requirements Gathering | 15–30 min | Requirements document |
| 2 | Requirements Analysis | 10–20 min | Clarified requirements |
| 3 | Architecture Design | 20–40 min | Architecture document |
| — | **Approval Gate** | 5–10 min | User approval |
| 4 | Implementation Planning | 10–20 min | Implementation plan |
| — | **Approval Gate** | 5–10 min | User approval |
| 5 | Backend Generation | 30–60 min | Backend code |
| 6 | Frontend Generation | 30–60 min | Frontend code |
| 7 | Review | 15–30 min | Review report |
| 8 | Documentation | 15–30 min | Documentation files |
| 9 | Presentation | 10–20 min | Presentation markdown |

---

## 5. User Responsibilities

As the user, you should:

1. **Provide clear requirements** — The clearer your input, the better the output
2. **Review architecture carefully** — This is the most critical approval gate
3. **Give specific feedback** when rejecting — "I don't like it" is not actionable
4. **Allow the workflow to complete** — Each phase builds on the previous
5. **Keep questions project-related** — Non-software questions will be politely refused

---

## 6. Commands & Interaction

You can use the following commands during any phase:

| Command | Effect |
|---------|--------|
| `status` | Show current phase and progress |
| `phases` | List all phases with completion status |
| `rollback` | Return to the previous phase |
| `restart` | Restart the entire workflow from Phase 1 |
| `help` | Show available commands and current options |

---

## 7. Customizing the Framework

### 7.1 Adding Custom Standards

Add new `.md` files to `standards/`. The review phase will automatically include them.

### 7.2 Adding Custom Templates

Add new `.md` files to `templates/`. Reference them by name during code generation.

### 7.3 Adding Custom Phases

Add a new `.md` file to `phases/` following the established format:
1. Entry criteria
2. Activities
3. Exit criteria
4. Deliverables
5. Approval gate (if applicable)

Then update the skill.md workflow to include the new phase.

---

## 8. Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| AI refuses to generate code | Architecture not approved | Complete Phase 3 and get approval |
| AI answers non-project questions | Missing or incomplete skill.md | Re-load skill.md |
| AI generates random HTML | UI rules not loaded | Check templates/frontend/ are loaded |
| AI creates scattered OpenAI clients | AI layer rules not enforced | Re-load architecture.md |
| Workflow is stuck | Missing user input | Check if approval is needed |
| Framework files not recognized | Loading method issue | Use Method B (full directory) |

---

## 9. Best Practices

1. **Load the full framework** for new projects
2. **Load the skill only** for quick reviews or modifications
3. **Reference specific standards** when focusing on quality
4. **Use templates** for consistent project structure
5. **Review every file** at the approval gates — don't rush
6. **Reject early** if architecture doesn't match expectations

---

## 10. Integration Examples

### 10.1 OpenAI GPTs

```yaml
name: AI-Friday Engineer
description: Principal Software Architect assistant
instructions: Loaded from ai-friday/skill.md
knowledge:
  - ai-friday/
capabilities:
  - Code Interpreter
  - File Upload
  - Knowledge Retrieval
```

### 10.2 Custom Agent

```python
from ai_friday_loader import load_framework

agent = Agent(
    name="AI-Friday",
    skill=load_framework("ai-friday/skill.md"),
    knowledge=load_framework("ai-friday/"),
    workflow="approval-gated-phase-engine"
)
```

---

## 11. Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2025 | Initial release |

