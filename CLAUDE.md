# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# Project Guide for Claude Code

## Project Overview
- Tech: Node.js (CommonJS)
- Entry Point: index.js
- Package Manager: npm

## Commands
- `npm start` - Run the application (executes `node index.js`)
- `npm test` - Run tests (currently returns error - no tests configured)

## Architecture and Structure
This is a minimal Node.js project scaffold with the following key components:

### Core Files
- `index.js` - Main application entry point (currently outputs "Hello from Claude Code project")
- `package.json` - Standard Node.js package configuration

### Specialized Agent Context Structure
The project includes a comprehensive context system organized by specialized development roles:

```
/context/
├── shared/                    # Cross-team standards and protocols
│   ├── project-standards/     # Coding standards and conventions
│   ├── team-protocols/        # Communication and collaboration protocols
│   └── quality-gates/         # Quality standards and acceptance criteria
├── pm/                       # Project Management context
├── ba/                       # Business Analysis context
├── architect/                # Architecture and system design context
├── design/                   # UI/UX design system and patterns
├── developer/                # Development guides and standards
└── tester/                   # Testing strategies and frameworks
```

### Agent System Integration
The project is configured for a 6-agent SDLC team system with specialized roles:
1. **PM Agent** - Project coordination and resource management
2. **BA Agent** - Business analysis and requirements gathering
3. **Architect Agent** - Technical architecture and system design
4. **UI/UX Agent** - User experience and interface design
5. **Developer Agent** - Code implementation and technical development
6. **Tester Agent** - Quality assurance and testing strategies

### MCP (Model Context Protocol) Integration
Configured MCP servers in `.mcp.json`:
- **Jira** - Project tracking and issue management
- **GitHub** - Source code management and collaboration
- **Figma** - Design collaboration and asset management
- **Slack** - Team communication and notifications

## Development Workflow
The project follows a structured SDLC approach with defined phases:
1. Requirements Analysis (BA-led)
2. System Design (Architect-led)
3. Implementation (Developer-led)
4. System Testing (Tester-led)
5. Deployment (PM-coordinated)
6. Maintenance (Continuous collaboration)

## Important Instructions
Do what has been asked; nothing more, nothing less.
NEVER create files unless they're absolutely necessary for achieving your goal.
ALWAYS prefer editing an existing file to creating a new one.
NEVER proactively create documentation files (*.md) or README files. Only create documentation files if explicitly requested by the User.