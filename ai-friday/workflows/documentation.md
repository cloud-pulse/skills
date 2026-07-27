---
name: documentation
purpose: Produce publishable project documentation
inputs:
  - reviewed artifacts
optional_inputs:
  - README source content
outputs:
  - README and docs artifacts
dependencies:
  - review
approval_required: false
validation_rules:
  - Documentation matches current versions and structure
definition_of_done:
  - Documentation is complete and consistent
next_available_workflows:
  - presentation
---

Generate the project documentation set.
