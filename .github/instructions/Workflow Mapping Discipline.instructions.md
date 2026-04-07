---
name: Workflow Mapping Discipline
description: "Use when: analyzing n8n workflows, adding/removing nodes, changing node order, introducing branches, or calling sub-workflows. Keep WORKFLOWS-MAP.md in the project root as the single operational map."
applyTo: "WORKFLOWS-MAP.md"
---

# Workflow Mapping Rules

- WORKFLOWS-MAP.md is the operational source of truth for workflow logic.
- Update this file whenever workflow logic changes in n8n UI.
- Workflow JSON exports remain read-only backups; do not use them as the editable logic source.

## What to Document

- Workflow name + short description (1-2 short sentences).
- Active flow first (disabled nodes only when relevant for PROD/DEV switching).
- Node-by-node map for active logic.

For each active node, document:

1. Node Name (Category)
- Type: exact node type
- Role: why this node exists
- Status: Active or Disabled (with reason)
- Goal: what this node achieves
- Input: exact inbound fields/data/trigger
- Output: exact outbound fields/data

## Numbering Rules

- Sequential chain: 1 -> 2 -> 3
- Parallel same-level nodes: 1.1, 1.2, 1.3
- Add a short Branch Note where a new arm starts (1-2 sentences, why split exists).

## Sub-workflow Rules

- At the call node, state:
  - which sub-workflow is called
  - what payload is sent
  - what output is expected back
- In the same WORKFLOWS-MAP.md file, add a dedicated section for that sub-workflow with the same mapping schema.