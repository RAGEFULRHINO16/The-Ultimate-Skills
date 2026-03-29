---
name: awesome-claude-skills
description: A collection of various coding skills, slash commands, and CLAUDE.md project guidelines adapted from the awesome-claude-code repository. Use when you need assistance with specific domains, creating pull requests, testing, code review, or adopting project-specific best practices.
---

# Awesome Claude Skills

This skill bundles dozens of specialized instructions, slash commands, and project-specific workflows originally designed for Claude Code, so you can leverage them.

## Slash Commands (Workflows)

When tasked with a specific operation, refer to the corresponding `cmd_*.md` file in the `references/` folder to understand the workflow and constraints:

- **Git & GitHub Workflows**:
  - [cmd_commit.md](references/cmd_commit.md) - Commit standards and format
  - [cmd_create-pr.md](references/cmd_create-pr.md) - Creating pull requests
  - [cmd_create-pull-request.md](references/cmd_create-pull-request.md) - Comprehensive PR guidance
  - [cmd_fix-github-issue.md](references/cmd_fix-github-issue.md) - Issue fixing methodology
  - [cmd_create-worktrees.md](references/cmd_create-worktrees.md) - Git worktrees management
  - [cmd_husky.md](references/cmd_husky.md) - Husky git hooks setup
  - [cmd_update-branch-name.md](references/cmd_update-branch-name.md) - Branch naming conventions
  - [cmd_pr-review.md](references/cmd_pr-review.md) - PR review guidelines
- **Documentation & Context**:
  - [cmd_update-docs.md](references/cmd_update-docs.md) - Updating documentation
  - [cmd_initref.md](references/cmd_initref.md) - Initialize reference docs
  - [cmd_context-prime.md](references/cmd_context-prime.md) - Priming project context
  - [cmd_load-llms-txt.md](references/cmd_load-llms-txt.md) - Loading LLM txt context
- **Product & Task Management**:
  - [cmd_todo.md](references/cmd_todo.md) - Todo management
  - [cmd_create-prd.md](references/cmd_create-prd.md) - Product Requirements Docs
  - [cmd_create-prp.md](references/cmd_create-prp.md) - Product Requirement Plans
  - [cmd_create-jtbd.md](references/cmd_create-jtbd.md) - Jobs To Be Done
- **Development & Analysis**:
  - [cmd_optimize.md](references/cmd_optimize.md) - Performance optimization
  - [cmd_clean.md](references/cmd_clean.md) - Code cleanup
  - [cmd_testing_plan_integration.md](references/cmd_testing_plan_integration.md) - Testing integration
  - [cmd_act.md](references/cmd_act.md)
  - [cmd_create-hook.md](references/cmd_create-hook.md)
  - [cmd_release.md](references/cmd_release.md)

## CLAUDE.md Reference Files (Project Guidelines)

These files contain project-specific or domain-specific architectural standards, coding conventions, and testing commands. Read the relevant file when working within a similar tech stack or domain:

- [claude_md_AWS-MCP-Server.md](references/claude_md_AWS-MCP-Server.md)
- [claude_md_Basic-Memory.md](references/claude_md_Basic-Memory.md)
- [claude_md_Cursor-Tools.md](references/claude_md_Cursor-Tools.md)
- [claude_md_SG-Cars-Trends-Backend.md](references/claude_md_SG-Cars-Trends-Backend.md)
- [claude_md_JSBeeb.md](references/claude_md_JSBeeb.md)
- [claude_md_Network-Chronicles.md](references/claude_md_Network-Chronicles.md)
- [claude_md_Course-Builder.md](references/claude_md_Course-Builder.md)
- [claude_md_Pareto-Mac.md](references/claude_md_Pareto-Mac.md)
- [claude_md_claude-code-mcp-enhanced.md](references/claude_md_claude-code-mcp-enhanced.md)
- (and others like `claude_md_AI-IntelliJ-Plugin.md`, `claude_md_Giselle.md`, `claude_md_LangGraphJS.md`, etc. Check `references/` for the full list if needed.)

## How to Apply These

1. When a user asks you to perform a task covered by one of these areas (e.g. "Create a PR", "Optimize this code", "Apply AWS MCP guidelines"), read the corresponding reference file.
2. Follow the specific constraints, workflows, and prompts contained within the reference file for the current task.
