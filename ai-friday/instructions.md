# AI-Friday Framework — Instructions

**Version:** 2.0.0  
**Purpose:** How to invoke, configure, and use the AI-Friday Engineering Operating System

---

## 1. Prerequisites

Before using this framework, ensure:

- **AI Platform:** Any platform that supports loading skill definitions (OpenAI GPTs, Anthropic Claude, custom agents)
- **File Access:** The framework must be accessible to the AI (embedded in prompt, loaded as file, or referenced in knowledge base)
- **User Role:** The user should have software engineering knowledge (senior level assumed)
- **Artifact Access:** The assistant should be able to read and write project artifacts

---

## 2. Quick Start

### 2.1 Loading the Framework

**Method A — Single File Load (Best for GPTs, Custom Agents)**

```
Load the following files as context:
1. skill.md          — Core behavioral definition
2. instructions.md   — This file (usage instructions)
3. architecture.md   — Framework architecture reference
```

**Method B — Full Framework Load (Best for comprehensive projects)**

```
Load the entire ai-friday/ directory as knowledge base:
- ai-friday/
  ├── skill.md
  ├── instructions.md
  ├── architecture.md
  ├── commands/
  ├── workflows/
  ├── schemas/
  ├── docs/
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
2. workflows/ directory (to guide the modular workflow)
```

### 2.2 Initializing a Project

After loading the framework, the AI should:

1. Introduce itself as AI-Friday
2. Detect whether artifacts already exist
3. Present the current phase and next command
4. Ask for missing project inputs only when required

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

The framework itself requires no runtime configuration. It is self-contained and project-agnostic.

---

## 4. Workflow and Artifact Model

The framework is artifact-driven. The assistant should detect the current phase from available files and determine the next logical command.

### Canonical lifecycle

1. Intake and normalization
2. Requirements creation and analysis
3. Architecture design and approval
4. Implementation planning and approval
5. Backend and frontend work
6. Review
7. Documentation
8. Presentation
9. Export and resume support

Every major artifact should be written to the project-local `.ai-friday/` directory with version metadata.

### Approval Gates

These artifacts require explicit approval before proceeding:

- Requirements
- Architecture
- API design
- Database design
- Implementation plan
- Security review
- Deployment plan

---

## 5. User Responsibilities

As the user, you should:

1. **Provide clear requirements** — The clearer your input, the better the output
2. **Review architecture carefully** — This is the most critical approval gate
3. **Give specific feedback** when rejecting — "I don't like it" is not actionable
4. **Allow the workflow to complete** — Each phase builds on the previous or its approved dependency chain
5. **Keep questions project-related** — Non-software questions will be politely refused

---

## 6. Commands & Interaction

You can use the following commands during any phase:

| Command | Effect |
|---------|--------|
| `status` | Show current phase and progress |
| `phases` | List legacy phase references |
| `rollback` | Return to the previous approved artifact |
| `restart` | Reset the workflow state from artifacts |
| `help` | Show available commands and current options |

Preferred commands:

- `/aifriday init`
- `/aifriday import`
- `/aifriday analyze`
- `/aifriday status`
- `/aifriday requirements`
- `/aifriday architecture`
- `/aifriday approve architecture`
- `/aifriday implementation`
- `/aifriday backend`
- `/aifriday frontend`
- `/aifriday review`
- `/aifriday docs`
- `/aifriday presentation`
- `/aifriday export`
- `/aifriday resume`

---

## 7. Customizing the Framework

### 7.1 Adding Custom Standards

Add new `.md` files to `standards/`. The review phase will automatically include them.

### 7.2 Adding Custom Templates

Add new `.md` files to `templates/`. Reference them by name during code generation.

### 7.3 Adding Custom Workflows

Add a new `.md` file to `workflows/` following the established contract:
1. Name
2. Purpose
3. Inputs
4. Optional inputs
5. Outputs
6. Dependencies
7. Approval requirement
8. Validation rules
9. Definition of done
10. Next available workflows

Then add a matching command contract if the workflow should be user-invokable.

---

## 8. Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| AI refuses to generate code | Required artifact not approved | Approve the gated artifact first |
| AI answers non-project questions | Missing or incomplete skill.md | Re-load skill.md |
| AI generates random HTML | UI rules not loaded | Check templates/frontend/ are loaded |
| AI creates scattered OpenAI clients | AI layer rules not enforced | Re-load architecture.md |
| Workflow is stuck | Missing user input | Check if approval is needed or if artifacts are incomplete |
| Framework files not recognized | Loading method issue | Use Method B (full directory) |

---

## 9. Best Practices

1. **Load the full framework** for new projects
2. **Load the skill only** for quick reviews or modifications
3. **Reference specific standards** when focusing on quality
4. **Use templates** for consistent project structure
5. **Review every artifact** at the approval gates — don't rush
6. **Reject early** if architecture doesn't match expectations
7. **Use `.ai-friday` as the source of truth** when generating or resuming work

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
    workflow="artifact-first-operating-system"
)
```

---

## 11. Version History

| Version | Date | Changes |
|---------|------|---------|
| 2.0.0 | 2026 | Artifact-first operating system refactor |
| 1.0.0 | 2025 | Initial release |

