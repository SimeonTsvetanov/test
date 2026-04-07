---
name: new github issue
description: Create a new GitHub issue or start work on an existing one
argument-hint: "Describe the problem, or paste a GitHub issue link"
agent: agent
tools: [github-mcp/*, fetch, vscode_askQuestions]
---
# GitHub Issue Workflow

**If the user provides a GitHub issue link:**
1. Read the issue details and summarize what needs to be done
2. Propose an implementation plan → start work after confirmation

**If the user describes a new problem:**
1. Ask clarifying questions (expected behavior, steps to reproduce, priority)
2. Create the issue with gathered details → confirm with issue URL
