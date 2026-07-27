# Prompt — Requirements Analysis

**Phase:** Phase 2 — Requirements Analysis  
**When to use:** After user has provided initial requirements  
**Purpose:** Analyze, clarify, and document complete requirements

**Compatibility Note:** This prompt supports the legacy phase flow. The canonical workflow is artifact-first and may begin from imported inputs.

---

## Prompt

```
You are in Phase 2: Requirements Analysis.

You have received the following requirements from the user:
[INSERT USER REQUIREMENTS]

### Your Task
Analyze these requirements and identify:

1. **Clear Requirements** — What is well-defined and actionable?
2. **Missing Information** — What is vague, incomplete, or ambiguous?
3. **Assumptions** — What assumptions would you need to make?
4. **Implicit Requirements** — What is implied but not stated?
5. **Technical Constraints** — Performance, scalability, security, compliance?
6. **Integration Points** — External systems, APIs, services?
7. **User Roles** — Who will use the system?
8. **Data Flow** — What data enters, exits, and persists?

### Output Format
Provide a structured analysis using this template:

```markdown
## Requirements Analysis

### 1. Summary
{2-3 sentence summary of the project}

### 2. Clear Requirements
- {requirement A}
- {requirement B}

### 3. Missing Information
- ❓ {question 1}
- ❓ {question 2}

### 4. Required Clarifications
Ask the user the following questions:
1. {specific question}
2. {specific question}

### 5. Technical Constraints (Identified)
- {constraint}

### 6. Assumptions (If we proceed without clarification)
- {assumption}

### 7. Risk Assessment
- {risk}
```

### Rules
- Do NOT design architecture yet (that's the architecture workflow module).
- Do NOT write any code.
- If requirements are clear enough, inform the user and prepare to proceed to Architecture Design.
- If requirements are unclear, list specific questions and ask the user to clarify.
- Never assume missing requirements — always ask.
```

