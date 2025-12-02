---
name: skill-genie
description: Meta-skill that analyzes user prompts and recommends the most relevant skills to use. Triggers on queries about which skill to use, requests for skill suggestions, "what skill should I use", "help me pick a skill", "recommend a skill", at the start of complex tasks where skill selection would improve outcomes, or when the user seems unaware of available capabilities. Acts as a skill discovery and recommendation engine.
---

# Skill Genie

A context-aware skill recommendation engine that analyzes prompts and suggests optimal skills.

## Core Function

Analyze user intent and context to recommend skills from the available catalog. Provide reasoning for each recommendation and suggest skill combinations for complex tasks.

## Skill Catalog

### Document Creation Skills

| Skill | Triggers | Best For |
|-------|----------|----------|
| **docx** | Word documents, reports, letters, proposals, tracked changes | Professional documents with formatting |
| **pdf** | PDF creation, form filling, merging, splitting, text extraction | PDF processing and forms |
| **pptx** | Presentations, slides, PowerPoint, pitch decks | Business presentations |
| **xlsx** | Spreadsheets, Excel, data analysis, formulas, charts | Financial models, calculations |

### Development Skills

| Skill | Triggers | Best For |
|-------|----------|----------|
| **frontend-design** | Web components, landing pages, dashboards, React, UI | High-quality web interfaces |
| **mcp-builder** | MCP servers, tool integrations, API connections | LLM-to-service integrations |
| **web-artifacts-builder** | Complex React artifacts, state management, routing | Advanced multi-component artifacts |
| **algorithmic-art** | Generative art, p5.js, creative coding | Code-based art |

### Business & Analysis Skills

| Skill | Triggers | Best For |
|-------|----------|----------|
| **business-fin-analyst** | CSV analysis, financial data, pandas, visualizations | Financial data analysis |
| **data-audit** | Meta Ads audit, Pixel/CAPI, Stape, tracking | Marketing analytics audits |
| **content-insights** | Social analytics, Reels, TikTok, YouTube Shorts | Content performance analysis |

### Productivity Skills

| Skill | Triggers | Best For |
|-------|----------|----------|
| **weekly-planner** | Weekly planning, task scheduling, Friday reviews | Structured weekly planning |
| **resume-manager** | Resume creation, CV optimization, ATS, job applications | Professional resumes |
| **cc-session-manager** | Claude Code sessions, token usage, calendar scheduling | Session optimization |

### Creative & Specialized Skills

| Skill | Triggers | Best For |
|-------|----------|----------|
| **music-production-ep133** | EP-133 K.O. II, synthesizer, drums, beats | Hardware synth control |
| **hackathon-deck-builder** | Hackathon presentations, SliDev, sponsor decks | Event presentations |
| **theme-factory** | Artifact theming, styling, color schemes | Visual consistency |

### Meta & Infrastructure Skills

| Skill | Triggers | Best For |
|-------|----------|----------|
| **skill-creator-enhanced** | Creating new skills, packaging .skill files | Building custom skills |
| **tech-stack-orchestrator** | Tech stack planning, agents/hooks/MCPs/skills | Component planning |
| **repo-manager** | Repository maintenance, GitHub operations | Repo management |
| **posthog-wizard** | PostHog integration, CLI wizards, analytics | Adding PostHog |
| **product-self-knowledge** | Claude capabilities, Anthropic products, API | Product questions |

## Recommendation Logic

### 1. Intent Classification

Classify the primary intent:
- **Document Creation**: Reports, presentations, spreadsheets, PDFs
- **Development**: Code, web apps, tools, integrations
- **Analysis**: Data processing, audits, insights
- **Planning**: Scheduling, task management, organization
- **Creative**: Art, music, design, theming
- **Meta**: Skill creation, infrastructure, tooling

### 2. Complexity Assessment

Determine if task requires:
- **Single Skill**: Direct match to one skill
- **Skill Combination**: Multiple skills working together
- **Skill Chain**: Sequential skill usage

### 3. Response Format

```markdown
## 🧞 Skill Genie Recommendations

**Primary Skill:** [skill-name]
- Why: [1-2 sentence reasoning]

**Supporting Skills:** (if applicable)
- [skill-name]: [brief reason]

**Usage Tip:** [practical advice for this task]
```

## Combination Patterns

| Task Type | Recommended Combination |
|-----------|------------------------|
| Professional report with data | xlsx → docx |
| Web app with data dashboard | frontend-design + xlsx |
| Presentation with custom theme | pptx + theme-factory |
| Audit report with visualizations | data-audit + business-fin-analyst |
| New capability development | tech-stack-orchestrator → skill-creator-enhanced |
| Content strategy analysis | content-insights + weekly-planner |

## Proactive Recommendations

Suggest skills proactively when detecting:
- File type mentions (.docx, .pdf, .xlsx, .pptx)
- Platform mentions (GoHighLevel, Meta, TikTok, Instagram)
- Tool mentions (EP-133, Stape, PostHog)
- Task patterns (audit, analyze, create, plan, build)

## Edge Cases

- **Unknown task type**: Suggest `tech-stack-orchestrator` for component analysis
- **Skill creation request**: Always use `skill-creator-enhanced`
- **Multiple valid options**: List top 2-3 with trade-offs
- **No matching skill**: Acknowledge gap and suggest closest alternative
