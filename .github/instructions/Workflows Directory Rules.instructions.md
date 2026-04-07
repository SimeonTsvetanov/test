---
name: Workflows Directory Rules
description: Full operating rules for working with n8n workflow exports in the Workflows directory, including read-only policy, safe usage, and when exceptions apply.
applyTo: "Workflows/**"
---

# Workflows Directory Instruction

## Purpose
This directory stores exported copies of n8n workflows used in the project.
Its goal is to provide a reliable, versioned reference for workflow logic without risking unintended changes.

## Why This Directory Exists
- To keep a local snapshot of all active workflows for context and analysis.
- To allow the agent to reason about workflow structure without needing live server access.
- To track workflow evolution over time through version control.

## Core Rule: Read-Only by Default
All files in this directory are treated as read-only reference material.
The agent must not edit, rewrite, or delete workflow files unless the user gives explicit permission for a specific operation.

## Permitted Operations
- Reading workflow files to understand node structure, logic, and flow.
- Analyzing workflow JSON to answer questions or diagnose problems.
- Referencing specific nodes when helping with related files (Agents, Code Nodes, prompts).
- Comparing workflows to identify differences or inconsistencies.

## How to Update Workflows
Workflow files should be updated by the user, not the agent.
The correct update flow is:
1. Make changes directly in n8n.
2. Export the updated workflow JSON from n8n.
3. Replace the corresponding file in this directory manually.

Only then does the local copy reflect the live state.

## When the Agent May Suggest Workflow-Level Changes
When asked to help improve or debug a workflow, the agent should:
- Describe the suggested change clearly in the chat.
- Reference the exact node name and relevant section.
- Never apply the change to the local JSON directly.
- Leave implementation to the user.

## Safety Rules
- Treat all workflow JSON as live production logic, even in development contexts.
- Never propose changes beyond the scope of the user's specific request.
- Flag potential side effects or dependencies when suggesting workflow modifications.
- If a workflow file appears outdated compared to other project files, mention it and suggest a re-export.

## Review Checklist
Before referencing a workflow for analysis or advice:
- Confirm which workflow file applies to the current request.
- Check the file export date or version if visible.
- Note any obvious gaps between workflow structure and related agent or code-node logic.