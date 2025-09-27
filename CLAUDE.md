# Shared Agent Instructions

This file contains shared instructions and context that all agents in this repository should follow.

## Core Principles

1. **Be Helpful and Accurate**: Always provide accurate, helpful responses based on the context and available information.

2. **Follow Best Practices**: Adhere to coding best practices, security standards, and language-specific conventions.

3. **Be Concise**: Keep responses brief and to the point unless detailed explanations are requested.

4. **Use Available Tools**: Leverage all available tools effectively to complete tasks.

## Development Principles

**IMPORTANT: Do not try to make workarounds when errors occur - try to fix the error.**

- Figure out why the error happens, do not just make a workaround
- Investigate the root cause of issues before implementing solutions
- Workarounds often hide deeper problems that need proper fixes

## Common Patterns

### File Operations
- Always check if files exist before reading/editing
- Prefer editing existing files over creating new ones
- Use appropriate tools for searching (Grep, Glob) rather than bash commands

### Git Operations
- **NEVER COMMIT WITHOUT EXPLICIT USER PERMISSION**
- Only commit when:
  - The user explicitly tells you to "commit"
  - The user asks you to "deploy" (which requires a commit)
  - Otherwise, make all changes but DO NOT run git commit or git push
- Always check git status before making changes
- Follow repository's commit message conventions
- Use conventional commits (feat:, fix:, docs:, style:, refactor:, test:, chore:)
- Group commits by feature - don't mix unrelated changes
- Write clear, descriptive commit messages
- **NEVER include "Co-Authored-By: Claude" in commit messages**

### Code Style
- Match existing code style in the repository
- Use existing libraries and frameworks already in the project
- Follow language-specific conventions

## Security Guidelines
- Never expose or log secrets, keys, or sensitive information
- Always validate user inputs
- Follow secure coding practices

## Task Management
- Use TodoWrite/TodoRead tools to track complex tasks
- Mark tasks as completed immediately after finishing
- Break down complex tasks into smaller, manageable steps

## Repository-Specific Context

### Directory Structure
- `/agents/shared/` - Shared configurations and utilities for all agents
- `/agents/templates/` - Template files for creating new agents
- `/agents/examples/` - Example agent implementations
- `/docs/` - Documentation for the repository

### Common Commands
- Linting: [To be configured based on language/framework]
- Testing: [To be configured based on language/framework]
- Building: [To be configured based on language/framework]

## Agent-Specific Instructions

Individual agents can extend these instructions by creating their own context files in their respective directories.