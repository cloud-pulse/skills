# Artifact State Example

**Purpose:** Example of project-local artifact state for a generated project
**Compatibility Note:** This example shows the canonical `.ai-friday/` structure used by the artifact-first operating model.

---

## `.ai-friday/project.json`

```json
{
  "project_name": "Task Manager",
  "current_phase": "implementation",
  "artifact_root": ".ai-friday",
  "approved_artifacts": [
    "requirements.v1.md",
    "architecture.v1.md"
  ],
  "pending_artifacts": [
    "implementation-plan.v1.md",
    "review.v1.md"
  ],
  "open_questions": [
    "Should the dashboard include role-based views?"
  ],
  "technology_stack": [
    "React",
    "TypeScript",
    "Vite",
    "FastAPI",
    "Pydantic"
  ]
}
```

## `.ai-friday/status.json`

```json
{
  "summary": "Architecture approved; implementation planning in progress.",
  "current_phase": "implementation",
  "next_command": "/aifriday implementation",
  "approval_status": "architecture approved",
  "definition_of_done": "Implementation plan approved and backend/frontend work completed",
  "risks": [
    "API contract may change during implementation",
    "Frontend scope may need pagination details"
  ]
}
```

## `.ai-friday/changelog.md`

```markdown
# Changelog

| Date | Artifact | Previous Version | New Version | Reason | Summary | Approval Status | Git Commit |
|------|----------|------------------|-------------|--------|---------|-----------------|-----------|
| 2026-07-27 | requirements | none | requirements.v1.md | initial capture | Captured baseline requirements | approved | abc1234 |
| 2026-07-27 | architecture | none | architecture.v1.md | design completed | Defined Clean Architecture structure | approved | def5678 |
```

---

## Notes

- `project.json` and `status.json` are the primary state files for deterministic continuation
- Approved artifacts should never be overwritten; create a new version instead
- The next assistant should read these files before taking any action
