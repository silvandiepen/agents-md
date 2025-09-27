# Git Conventions for Agents

## Commit Guidelines

### Conventional Commits
Always use conventional commit format:
- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation changes
- `style:` Code style changes (formatting, semicolons, etc)
- `refactor:` Code refactoring without changing functionality
- `test:` Adding or updating tests
- `chore:` Maintenance tasks, dependency updates

### Examples
```
feat: add user authentication module
fix: resolve memory leak in data processing
docs: update API documentation
refactor: simplify error handling logic
```

### Commit Rules
1. **Group by Feature**: Each commit should contain related changes only
2. **Atomic Commits**: One logical change per commit
3. **Clear Messages**: Be descriptive about what and why
4. **No Co-authors**: Never include Claude as co-author in commits

### Before Committing
- Run linting and type checking
- Ensure all tests pass
- Review changes with `git diff`
- Stage only related files

### Commit Message Structure
```
<type>(<scope>): <subject>

<body>

<footer>
```

- **type**: The commit type (feat, fix, etc.)
- **scope**: Optional, the area of code affected
- **subject**: Brief description (50 chars max)
- **body**: Detailed explanation if needed
- **footer**: References to issues, breaking changes

### Bad Examples to Avoid
❌ "fix stuff"
❌ "update code"
❌ "WIP"
❌ Including multiple unrelated changes
❌ Adding "Co-authored-by: Claude"

### Good Examples
✅ "feat: implement JWT token validation"
✅ "fix: prevent null pointer in user service"
✅ "refactor: extract validation logic to utils"