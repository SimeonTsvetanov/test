---
name: Agents Directory Rules
description: Full operating rules for working with agent assets in the Agents directory, including structure, editing flow, quality checks, and review discipline.
applyTo: "Agents/**"
---

# Agents Directory Instruction

## Purpose
This directory stores all prompt-related assets for each n8n agent in the project.
Its goal is to make agent behavior transparent, versioned, and easy to review before applying changes in n8n.

## Why This Directory Exists
- To avoid editing agent prompts directly in live workflows without review.
- To keep a clean change history for System Message, User Message, and parser logic.
- To enable safe collaboration: anyone can inspect and improve agent behavior through file diffs.

## Expected Structure
Each n8n agent must have its own subfolder named after the agent.
Typical files:
- System Message.md
- User Message.md
- OutputParser.js (only if the agent uses parser logic)
- Optional tool-description files in .md format (one file per tool when needed)

## Working Method
1. Read existing files in the target agent folder first.
2. Keep the current intent and role of the agent unless explicitly asked to change them.
3. Propose focused edits only to relevant files.
4. Keep formatting and section structure stable for easier review.
5. Summarize what changed and why.

## Content Quality Rules
- Write instructions that are explicit and testable.
- Prefer concrete constraints over vague wording.
- Keep prompts concise; remove redundant text.
- Include clear output expectations when behavior must be strict.
- Avoid hidden assumptions; state important assumptions directly.

## Consistency Rules
- System and User messages must not conflict.
- If OutputParser.js exists, output format in prompts must match parser expectations.
- Tool descriptions must align with the actual task and boundaries.

## Safety Boundaries
- Do not invent capabilities the agent does not have.
- Do not silently broaden scope (permissions, responsibilities, or tool usage).
- Do not modify unrelated agent folders.

## Review Checklist
Before finalizing changes, verify:
- Is the agent role still clear and focused?
- Are prompts shorter and clearer than before?
- Is output format unambiguous?
- Are edge cases and failure behavior addressed when relevant?
- Can the user quickly review and apply changes safely?