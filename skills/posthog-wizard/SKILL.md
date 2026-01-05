---
name: posthog-wizard
description: Access patterns from PostHog Wizard - an AI-first CLI tool. Use when building CLI wizards, implementing deterministic LLM prompting, managing MCP servers programmatically, generating .cursor/rules for agent context, or designing AI-first CLI architecture.
---

# PostHog Wizard Patterns

**Repository**: https://github.com/PostHog/wizard  
**Key Innovation**: Deterministic prompting that controls LLM non-determinism

## When to Use

| Trigger | Pattern |
|---------|---------|
| Building CLI wizard/setup tool | Full architecture |
| Deterministic LLM output | Prompting patterns |
| MCP server installation | MCP management |
| Agent context generation | Rules generation |
| CLI analytics | PostHog integration |

## Core Patterns

### 1. Deterministic LLM Prompting

```typescript
const response = await anthropic.messages.create({
  model: 'claude-sonnet-4-20250514',
  temperature: 0,  // Critical for determinism
  messages: [{
    role: 'user',
    content: `CRITICAL: Respond with ONLY valid JSON: {"status": "...", "score": 0-100}`
  }]
});
```

**Key principles**: temperature: 0, exact format specification, validate before parsing.  
**Details**: See [references/prompting.md](references/prompting.md)

### 2. Agent Rules Generation

Generate `.cursor/rules` for ongoing AI context:

```typescript
const rulesDir = path.join(projectPath, '.cursor', 'rules');
await fs.mkdir(rulesDir, { recursive: true });
await fs.writeFile(path.join(rulesDir, 'context.md'), rules);
```

**Details**: See [references/architecture.md](references/architecture.md)

### 3. MCP Server Management

Programmatic installation/removal:

```typescript
const configPath = path.join(os.homedir(), 
  'Library/Application Support/Claude/claude_desktop_config.json');
config.mcpServers[name] = { command, args, env };
await fs.writeFile(configPath, JSON.stringify(config, null, 2));
```

**Details**: See [references/mcp.md](references/mcp.md)

## Quick Start Template

```typescript
#!/usr/bin/env node
import { Command } from 'commander';
import { Anthropic } from '@anthropic-ai/sdk';

const program = new Command();

program
  .name('my-wizard')
  .command('setup')
  .action(async () => {
    // 1. Gather data
    // 2. Analyze with LLM (temperature: 0)
    // 3. Generate output
    // 4. Create .cursor/rules
  });

program.parse();
```

## Best Practices

| Practice | Why |
|----------|-----|
| temperature: 0 | Deterministic output |
| Exact JSON format in prompt | Reliable parsing |
| Validate before parsing | Error resilience |
| Generate .cursor/rules | Persistent context |
| Track usage with analytics | Prompt improvement |

## Common Pitfalls

- ❌ High temperature for structured output
- ❌ Not handling markdown blocks in responses
- ❌ Forgetting Claude restart after MCP changes
- ❌ Skipping rules generation

## Reference Files

| File | Contents |
|------|----------|
| [references/architecture.md](references/architecture.md) | System design, project structure |
| [references/prompting.md](references/prompting.md) | LLM techniques, error handling |
| [references/mcp.md](references/mcp.md) | Server management, config patterns |

## Repository Structure

```
posthog-wizard/
├── src/
│   ├── run.ts           # Entry point
│   ├── lib/prompts.ts   # Deterministic prompts
│   ├── utils/query.ts   # LLM interface
│   └── commands/        # CLI commands
└── bin/
    └── build            # Build script
```

## Resources

- **Repository**: https://github.com/PostHog/wizard
- **NPM**: https://www.npmjs.com/package/@posthog/wizard
- **MCP Spec**: https://modelcontextprotocol.io
