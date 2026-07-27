---
name: normalization
purpose: Convert heterogeneous inputs into canonical AI-Friday artifacts
inputs:
  - problem.txt
  - README.md
  - architecture.md
  - OpenAPI
  - SQL schema
  - source code
optional_inputs:
  - uploaded documentation
outputs:
  - normalized markdown artifacts
  - versioned artifact metadata
dependencies:
  - intake
approval_required: false
validation_rules:
  - Input type is recognized
definition_of_done:
  - All usable inputs are converted into standard artifacts
next_available_workflows:
  - requirements
  - analysis
---

Normalize source material into the repository contract.
