---
name: Code Nodes Directory Rules
description: Full operating rules for working with n8n Code Node source files in the Code Nodes directory, including editing standards, validation mindset, and safe change control.
applyTo: "Code Nodes/**"
---

# Code Nodes Directory Instruction

## Purpose
This directory stores source code for n8n Code nodes as separate files.
Its goal is to improve readability, version control, and safe iterative improvements before copying code into n8n.

## Why This Directory Exists
- To make large code-node changes easier to review with diffs.
- To separate code quality work from workflow JSON editing.
- To keep reusable logic visible and maintainable over time.

## File Organization Rules
- One file should represent one code node whenever possible.
- File names should clearly map to node purpose.
- Keep related helper logic in the same file unless explicitly asked to split.

## Editing Workflow
1. Read the full target file before changing anything.
2. Preserve existing behavior unless a behavioral change is requested.
3. Make minimal, targeted edits.
4. Keep style consistent with existing code.
5. Provide a short change summary and rationale.

## Code Quality Standards
- Prioritize correctness, clarity, and predictable output.
- Use clear variable names and defensive checks where needed.
- Add short comments only for non-obvious logic.
- Avoid unnecessary refactors during task-specific requests.
- Do not add dependencies unless clearly justified.

## n8n-Focused Validation Mindset
When relevant, document:
- Expected input shape (fields and types)
- Expected output shape
- Error/fallback behavior
- Edge cases (missing fields, null values, empty arrays, malformed payloads)

## Safety Rules
- Do not modify unrelated files.
- Do not change public behavior silently.
- Flag uncertainty explicitly instead of guessing.
- If local execution is not possible, provide a concrete n8n test checklist.

## Recommended Output Pattern
For code-node tasks, respond in this order:
1. Short summary
2. Exact code changes
3. Validation checklist for n8n testing
4. Known risks or assumptions (if any)

## Review Checklist
Before finalizing:
- Is the logic simpler or clearer than before?
- Are input/output expectations explicit?
- Are edge cases covered for the requested scenario?
- Is the change minimal and easy to copy into n8n?
- Is the explanation sufficient for quick manual verification?