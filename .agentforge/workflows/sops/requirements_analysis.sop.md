---
schema_version: 0.1.0
node_id: requirements_analysis
version: 1
parameters:
- name: context
  type: Context
  required: true
criteria:
- id: c_requirements_analysis_01
  statement: Requirements Analysis completed with evidence
  measure: completion_rate
  target: '>=0.8'
  severity: hard_block
  kind: quantitative
constraints:
  must:
  - Every quantitative claim MUST carry >=2 independent sources (evidence-or-abstain)
  should:
  - Prefer primary sources and triangulate
  may:
  - Flag data gaps and request narrower scope
sources:
- title: AgentForge Doctrine — evidence-or-abstain
  ref: doctrine/evidence-or-abstain
---

# SOP: requirements_analysis

## Overview
Requirements Analysis with evidence-backed rigor per RIG Build Method.

## Steps
1. Load context from upstream
2. Execute with evidence-or-abstain
3. Gate on completion_rate >=0.8
4. Emit output with evidence refs

## Criteria
| id | statement | measure | target | severity | kind |
| --- | --- | --- | --- | --- | --- |
| c_requirements_analysis_01 | Requirements Analysis evidence-backed | completion_rate | >=0.8 | hard_block | quantitative |

## Output
RequirementsAnalysisOutput with evidence references

## Sources
- [AgentForge Doctrine — evidence-or-abstain](doctrine/evidence-or-abstain)
