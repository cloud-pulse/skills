# Phase 9: Presentation

**Phase Number:** 9 of 10  
**Duration Estimate:** 10–20 minutes  
**Entry Criteria:** Phase 8 (Documentation) complete and approved

**Compatibility Note:** This legacy phase maps to `/aifriday presentation` and the `presentation` workflow module. The presentation should be derived from versioned project artifacts.

---

## Objective

Generate a slide-by-slide presentation that summarizes the project for stakeholders. The presentation is generated in markdown format, designed to be convertible to PowerPoint.

---

## Activities

1. **Create Presentation Structure**
   - Title slide
   - Problem statement
   - Solution overview
   - Architecture highlights
   - Key features
   - Tech stack
   - Demo plan
   - Next steps
   - Q&A

2. **Generate presentation.md**
   - Slide-by-slide markdown
   - Each slide has a title, content, and notes
   - Use horizontal rules (`---`) as slide separators

---

## Deliverables

```markdown
# presentation.md

## Slide 1: Title Slide
---
## Slide 2: Problem Statement
---
## Slide 3: Solution Overview
---
## Slide 4: Architecture
---
## Slide 5: Key Features
---
## Slide 6: Tech Stack
---
## Slide 7: Demo
---
## Slide 8: Next Steps
---
## Slide 9: Q&A
```

### Example Slide Format

```markdown
---
## Slide 4: System Architecture

**Clean Architecture Layers**

- **Domain Layer:** Business entities and rules
- **Application Layer:** Use cases and services
- **Infrastructure Layer:** External integrations, AI service
- **Presentation Layer:** React frontend + FastAPI routes

*Speaker Notes: Explain the dependency direction — inner layers don't depend on outer layers.*
```

---

## Exit Criteria

| Criterion | Description |
|-----------|-------------|
| All slides present | Title through Q&A |
| Architecture slide | Key architectural highlights |
| Feature slide | Core features listed |
| User confirms | User agrees presentation is complete |

---

## Guards

- Presentation is for technical stakeholders — focus on architecture and features
- Keep slides concise — bullet points, not paragraphs
- Include speaker notes for each slide

---

## Next Phase

→ [Phase 10: Completion](10-completion.md)

---

## Prompt Reference

Use the presentation format described above. See `examples/example-presentation.md` for reference.

Canonical command: `/aifriday presentation`
