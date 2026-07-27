---
name: analysis
purpose: Resolve ambiguity and surface risks before architecture
inputs:
  - requirements artifact
optional_inputs:
  - imported source code
outputs:
  - requirements analysis notes
  - open questions
dependencies:
  - requirements
approval_required: false
validation_rules:
  - Gaps and assumptions are listed
definition_of_done:
  - Requirements are actionable or blocked by explicit questions
next_available_workflows:
  - architecture
---

Clarify the requirements before designing the system.
