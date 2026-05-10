# Custom Agents Repository

This repository is where I maintain my custom AI agents.

Each agent is stored as its own `.agent.md` file and is designed for a specific workflow, domain, or development task. The goal of this repo is to keep those agents organized, reusable, and easy to expand over time.

## What's Inside

- Custom agent definitions
- Agent-specific instructions and workflows
- A central place to version, refine, and grow my agent collection

## Current Agents

### `performance-optimizer`

A specialized performance optimization agent for web applications.

It focuses on improving Core Web Vitals and guiding a structured optimization workflow around:

- LCP (Largest Contentful Paint)
- CLS (Cumulative Layout Shift)
- INP (Interaction to Next Paint)

The agent is designed to:

- analyze current performance issues
- propose a prioritized optimization plan
- wait for approval before making changes
- implement fixes carefully
- validate results with before/after comparisons

Agent file: [performance-optimizer.agent.md](/c:/Users/abhic/Desktop/performance-analyzer/performance-optimizer.agent.md)

## Repository Structure

```text
.
|-- README.md
`-- performance-optimizer.agent.md
```

As more agents are added, this repository can grow into a library of task-focused assistants for development, debugging, optimization, research, and automation.

## Naming Convention

Each custom agent should ideally follow a simple naming pattern:

```text
<agent-name>.agent.md
```

Examples:

- `performance-optimizer.agent.md`
- `frontend-reviewer.agent.md`
- `api-debugger.agent.md`

## How I Use This Repository

- Store custom agent prompts in one place
- Iterate on agent behavior over time
- Reuse specialized agents across projects
- Track changes with version control

## Adding a New Agent

1. Create a new file named `<agent-name>.agent.md`
2. Add frontmatter such as `name`, `description`, `enabledTools`, and `tags`
3. Write clear instructions, workflow steps, and boundaries
4. Update this README to list the new agent

## Future Expansion

This repository is intended to grow into a curated collection of agents for:

- performance optimization
- code review
- debugging
- frontend improvements
- developer productivity
- workflow automation

## License

Add a license here if you want to make the repository public or reusable by others.
