# claude-plugins

Personal monorepo of Claude Code plugins for technical writing, solution architecture, and marketing workflows.

## Structure

```
claude-plugins/
├── .claude-plugin/
│   └── plugin.json           # Repo-level manifest
├── plugins/
│   ├── technical-writing/    # Technical writing agents and skills
│   │   ├── .claude-plugin/plugin.json
│   │   ├── agents/
│   │   └── skills/
│   └── (future plugins)
└── docs/
    ├── specs/                # Design specs
    └── plans/                # Implementation plans
```

## Plugins

### technical-writing
Agents and skills for structured technical writing: articles, whitepapers, architecture docs, and design frameworks.

**Agents:** technical-writing-manager, technical-writing-author, technical-writing-reviewer

**Skills:** tw-voice-articles, tw-voice-technical, tw-style-technical, tw-article-structure, tw-content-workflow, tw-add-images, tw-compact-text, tw-framework-development, tw-linkedin-post, tw-session-reflection, tw-research, tw-dictation-to-draft

## Installation

```bash
/plugin install https://github.com/TOM-BOHN/claude-plugins
```
