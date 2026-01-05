# Prompt Repository

A curated collection of AI agent prompts designed for drag-and-drop integration into any project.

## Quick Start

1. Copy a prompt file (e.g., `actions/create-pr.md`) into your project or conversation
2. The agent will follow the prompt's instructions

## Structure

```
prompts/
├── PROMPT_GUIDE.md     # Guide for creating new prompts
├── actions/            # Prompts that perform actions
└── templates/          # Base templates for new prompts
```

## Available Prompts

### Actions

| Prompt                               | Description                                                                |
|--------------------------------------|----------------------------------------------------------------------------|
| [create-pr.md](actions/create-pr.md) | Create GitHub PR with smart title/description from commits + chat context  |
| [clean-up.md](actions/clean-up.md)   | Organize and clean codebase for maximum human + AI editability             |

## Creating New Prompts

See [PROMPT_GUIDE.md](PROMPT_GUIDE.md) for instructions on creating new prompts that meet quality standards.

### Quick Steps

1. Copy `templates/action-template.md`
2. Fill in all sections (purpose, context, instructions, output, examples, safety)
3. Name it `[verb]-[noun].md`
4. Place in `actions/`
