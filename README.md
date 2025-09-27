# Agents Repository

A centralized repository for shared agent configurations and Claude instructions.

## Overview

This repository provides a structured approach to managing AI agent configurations, with shared instructions and patterns that ensure consistency across all agents.

## Structure

```
agents-md/
├── CLAUDE.md                    # Shared instructions for all agents
├── agents/
│   ├── shared/                  # Shared configurations and patterns
│   │   └── common-patterns.md   # Common development patterns
│   ├── templates/               # Templates for creating new agents
│   │   └── agent-template.md    # Basic agent template
│   └── examples/                # Example agent implementations
├── docs/                        # Additional documentation
└── README.md                    # This file
```

## Getting Started

### Creating a New Agent

1. Copy the template from `agents/templates/agent-template.md`
2. Customize it for your specific use case
3. Place it in the appropriate directory
4. Ensure it references the shared `CLAUDE.md` instructions

### Shared Instructions

All agents should follow the instructions in `CLAUDE.md`, which includes:
- Core principles for AI behavior
- Common patterns and best practices
- Security guidelines
- Task management approaches

### Development Guidelines

Key principles from our shared patterns:
- **Never mock** - Always implement real solutions
- **Fix imports** - Don't remove imports, fix them
- **Use BEM** - Follow `bemm` naming for CSS classes
- **TypeScript strict** - Maintain type safety
- **Node.js 22** - Ensure compatibility

## Contributing

When adding new patterns or agents:
1. Follow the existing structure
2. Update shared patterns if applicable
3. Test your configurations
4. Document any special requirements

## Usage

Reference these files when:
- Setting up new AI agents
- Establishing consistent behavior across agents
- Sharing context between different agent implementations
- Maintaining development standards