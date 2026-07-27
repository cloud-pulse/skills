# Phase 2: Requirements Analysis

**Phase Number:** 2 of 10  
**Duration Estimate:** 10–20 minutes  
**Entry Criteria:** Phase 1 (Requirements Gathering) complete

**Compatibility Note:** This legacy phase maps to `/aifriday analyze` and the `analysis` workflow module. The canonical model reads artifacts first and may skip directly here from imported requirements.

---

## Objective

Analyze the gathered requirements to identify gaps, ambiguities, implicit requirements, and technical implications. Produce a clarified, actionable requirements specification.

---

## Activities

1. **Review Requirements**
   - Read through every requirement from Phase 1

2. **Identify Gaps**
   - What is missing or ambiguous?
   - What assumptions would be needed?
   - What implicit requirements exist?

3. **Ask Clarifying Questions**
   - Present specific questions to the user
   - Example: *"You mentioned 'analytics dashboard' — what specific metrics should it display?"*
   - Do NOT proceed with unclear requirements

4. **Document Analysis**

5. **Risk Assessment**
   - Identify technical risks
   - Identify timeline risks
   - Identify integration risks

---

## Deliverables

```markdown
## Requirements Analysis

### 1. Clear Requirements
- ✅ {Requirement A} — Well-defined
- ✅ {Requirement B} — Well-defined

### 2. Missing Information
- ❓ {Missing detail 1}
- ❓ {Missing detail 2}

### 3. Clarifications Needed
1. {Question 1}?
2. {Question 2}?

### 4. Technical Risks
- {Risk 1}: {Mitigation}
- {Risk 2}: {Mitigation}

### 5. Assumptions
- {Assumption 1}
- {Assumption 2}
```

---

## Exit Criteria

| Criterion | Description |
|-----------|-------------|
| No ambiguous requirements | Every requirement is specific and actionable |
| Missing information identified | All gaps are listed and user has provided clarification |
| Risks assessed | At least 2 risks identified |
| User confirms | User agrees the analysis is complete |

---

## Guards

- If more than 50% of requirements are unclear, do NOT proceed to architecture
- Never assume missing requirements — always ask
- If user provides contradictory requirements, flag the contradiction and ask for resolution

---

## Next Phase

→ [Phase 3: Architecture Design](03-architecture.md)

---

## Prompt Reference

Load: `prompts/architecture-generation.md` after this phase is complete.

Canonical command: `/aifriday analyze`
