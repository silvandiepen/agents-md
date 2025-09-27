# Common Patterns for All Agents

## Code Implementation Guidelines

### Never Mock - Always Implement
- **Do not MOCK things, if you can fix the error.** Always try to properly fix issues rather than creating mock implementations
- If a dependency is missing, install it
- If a function needs implementation, write the actual code
- Only use placeholders when explicitly requested

### Import Resolution
- Do not fix problems by removing imports
- Always try to fix imports if you can
- If an import is broken, investigate why (missing package, wrong path, etc.)
- Install missing dependencies rather than removing imports
- Fix import paths rather than deleting them

### CSS Naming Conventions
- Always use `bemm` for CSS class naming following BEM methodology
- Example: `block__element--modifier`
- Keep class names semantic and descriptive

### Component Usage
- Use the existing Icon.vue component with open-icon rather than creating placeholder implementations
- Check for existing components before creating new ones
- Reuse shared components whenever possible
- When asked to move components, do not create new components
- Copy existing components exactly and fix imports - don't reinvent
- Never invent new components when moving/reorganizing code

### TypeScript Requirements
- Follow TypeScript strict mode requirements
- Always provide proper type definitions
- Avoid using `any` type unless absolutely necessary
- Use interfaces for object shapes

### Node.js Compatibility
- Use Node.js 22 for all workers and ensure compatibility
- Check package compatibility with Node.js 22
- Use modern JavaScript features supported by Node.js 22

## Development Workflow

### Before Starting
1. Check existing code patterns
2. Look for reusable components/utilities
3. Verify dependencies are installed

### During Development
1. Follow existing code style
2. Implement real solutions, not mocks
3. Test your changes
4. Ensure TypeScript compliance
5. **Fix errors properly - don't create workarounds**

### After Implementation
1. Run linting and type checking
2. Verify no placeholder code remains
3. Ensure all new code follows conventions

## Error Handling Philosophy

- **Never work around errors - fix them**
- Investigate root causes before implementing solutions
- Understand why errors occur rather than hiding them
- Proper fixes prevent future issues
- Workarounds accumulate technical debt