# WORKFLOWS MAP

## 1. Conditions

### Scope
- This file is the operational source of truth for workflow logic.
- Workflow JSON exports are read-only backups.
- Active logic is documented first.

### Update Policy
- After each workflow change in n8n UI, update this map in the same task.
- Keep entries short, specific, and practical.

### Numbering
- Sequential path: 1, 2, 3
- Parallel path on same level: 1.1, 1.2, 1.3

### Branching Rule
- When flow splits, add a short Branch Note with why the split exists.

### Sub-workflow Rule
- At call point, document:
  - which sub-workflow is called
  - what input is sent
  - what output is expected
- Add full sub-workflow mapping in this same file.

---

## 2. Workflows

## Main Workflow: <Name>
Description: <1-2 short sentences>
Status: <Active | In Dev>
Last Updated: <YYYY-MM-DD>

### Flow
### 1. <Node Name> (<Category>)
| Field | Value |
|---|---|
| Type | <Exact node type> |
| Role | <Why this node exists> |
| Status | <Active or Disabled with reason> |
| Goal | <Main purpose> |
| Input | <Incoming fields, source, or trigger> |
| Output | <Outgoing fields or payload> |

### 2. <Node Name> (<Category>)
| Field | Value |
|---|---|
| Type | <Exact node type> |
| Role | <Why this node exists> |
| Status | <Active or Disabled with reason> |
| Goal | <Main purpose> |
| Input | <Incoming fields, source, or trigger> |
| Output | <Outgoing fields or payload> |

### Branch Note (if needed)
Split starts at node <X>.
- Arm A: <purpose>
- Arm B: <purpose>

### Sub-workflow Call (if needed)
Call node: <Node Name>
Sub-workflow: <Sub Workflow Name>
Input sent: <Payload>
Output expected: <Payload>

---

## Sub-workflow: <Name>
Description: <1-2 short sentences>
Status: <Active | In Dev>
Last Updated: <YYYY-MM-DD>

### Flow
### 1. <Node Name> (<Category>)
| Field | Value |
|---|---|
| Type | <Exact node type> |
| Role | <Why this node exists> |
| Status | <Active or Disabled with reason> |
| Goal | <Main purpose> |
| Input | <Incoming fields, source, or trigger> |
| Output | <Outgoing fields or payload> |