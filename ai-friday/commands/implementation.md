---
command: /aifriday implementation
purpose: Produce a versioned implementation plan from approved architecture
inputs:
  - approved architecture artifact
optional_inputs:
  - scope constraints
outputs:
  - implementation-plan.vN.md
dependencies:
  - /aifriday approve architecture
approval_required: true
validation_rules:
  - All major work items are decomposed into actionable steps
definition_of_done:
  - Plan is versioned and ready for explicit approval
next_available_commands:
  - /aifriday backend
  - /aifriday frontend
---

Break the approved architecture into sequential executable work.
