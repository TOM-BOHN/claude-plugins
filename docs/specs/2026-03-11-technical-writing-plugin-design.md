# Technical Writing Plugin — Design Spec

**Date:** 2026-03-11
**Status:** Approved for implementation
**Repo:** `/Users/tbohn/github/claude-plugins`
**Plugin path:** `plugins/technical-writing/`

---

## Overview

A Claude Code plugin that consolidates cursor rules from `thomas-bohn-articles/.cursor/rules/` into a fully functional, self-contained plugin. Source rules come from the `technical-writing/`, `framework-design/`, `marketing/`, and `devops/` cursor rule directories — all consolidated here as technical writing is the workflow that connects them. The plugin provides a manager agent that orchestrates a 7-phase documentation workflow (Phase 0 intake through Phase 6 execution), supported by author and reviewer agents and 12 skills covering voice, style, structure, workflow, images, compaction, framework development, research, dictation cleanup, and publishing.

The plugin is the first in a monorepo (`claude-plugins`) that will grow to include solution-architecture, marketing, and other domain plugins. Each future plugin installs independently and can augment this plugin's capabilities through conditional agent delegation.

**Source domains consolidated into this plugin:**
- `technical-writing/` — 11 rules (core)
- `framework-design/` — 1 rule (`tw-framework-development`), transitional
- `marketing/` — 1 rule (`tw-linkedin-post`), transitional; migrates to marketing plugin when built
- `devops/` — 1 rule (`tw-session-reflection`), transitional

---

## Repo Structure

The `claude-plugins` repo is restructured as a monorepo. The existing flat `agents/`, `skills/`, `commands/` folders at the root are retired. All components move into `plugins/<domain>/`.

```
claude-plugins/
├── .claude-plugin/plugin.json          ← repo-level manifest (updated)
├── plugins/
│   └── technical-writing/
│       ├── .claude-plugin/plugin.json  ← plugin manifest
│       ├── agents/
│       │   ├── technical-writing-manager.md
│       │   ├── technical-writing-author.md
│       │   └── technical-writing-reviewer.md
│       └── skills/
│           ├── tw-voice-articles/
│           │   └── SKILL.md
│           ├── tw-voice-technical/
│           │   ├── SKILL.md
│           │   └── references/
│           │       └── voice-patterns-quick-ref.md
│           ├── tw-style-technical/
│           │   ├── SKILL.md
│           │   └── references/
│           │       └── document-templates.md
│           ├── tw-article-structure/
│           │   ├── SKILL.md
│           │   └── references/
│           │       └── pre-publication-checklist.md
│           ├── tw-content-workflow/
│           │   ├── SKILL.md
│           │   └── references/
│           │       ├── content-creation-checklist.md
│           │       └── editing-checklist.md
│           ├── tw-add-images/
│           │   ├── SKILL.md
│           │   └── references/
│           │       └── visualization-strategy.md
│           ├── tw-compact-text/
│           │   └── SKILL.md
│           ├── tw-framework-development/
│           │   └── SKILL.md
│           ├── tw-linkedin-post/
│           │   └── SKILL.md
│           ├── tw-session-reflection/
│           │   └── SKILL.md
│           ├── tw-research/
│           │   └── SKILL.md
│           └── tw-dictation-to-draft/
│               └── SKILL.md
└── README.md
```

**Future plugins slot in cleanly:**
```
plugins/
├── technical-writing/     ← this build
├── solution-architecture/ ← future
└── marketing/             ← future
```

**Skill naming prefix convention:** Each plugin uses a two-letter prefix. `tw-` for technical writing. Future plugins: `sa-` for solution-architecture, `mkt-` for marketing. Prefixes prevent name collisions in the flat `skills/` directory within each plugin.

---

## Plugin Manifests

### Repo-level: `.claude-plugin/plugin.json`

```json
{
  "name": "claude-plugins",
  "version": "0.2.0",
  "description": "Personal monorepo of Claude Code plugins for technical writing, solution architecture, and marketing workflows.",
  "author": {
    "name": "Tom Bohn",
    "url": "https://github.com/TOM-BOHN"
  },
  "homepage": "https://github.com/TOM-BOHN/claude-plugins",
  "repository": "https://github.com/TOM-BOHN/claude-plugins",
  "license": "MIT",
  "keywords": ["claude-code", "plugins", "technical-writing", "monorepo"]
}
```

### Plugin-level: `plugins/technical-writing/.claude-plugin/plugin.json`

```json
{
  "name": "technical-writing",
  "version": "1.0.0",
  "description": "Agents and skills for structured technical writing: articles, whitepapers, architecture docs, and design frameworks.",
  "author": {
    "name": "Tom Bohn",
    "url": "https://github.com/TOM-BOHN"
  },
  "keywords": [
    "technical-writing", "documentation", "articles", "whitepapers",
    "voice", "style", "framework", "review", "dictation"
  ]
}
```

---

## Agents

### `technical-writing-manager`

**Purpose:** Orchestrates the full documentation workflow. The entry point for any documentation or article project. Gates each phase before proceeding to the next. Phase 0 (Intake) is a setup step; Phases 1–6 are the gated workflow.

**Workflow phases:**

| Phase | Goal | Delegates to |
|-------|------|-------------|
| 0 Intake (setup) | Create work context, define scope | — |
| 1 Requirements | Clear requirements with IDs | `solution-requirements` plugin (if installed), else inline |
| 2 Prioritization | RICE/impact-effort scoring | inline |
| 3 Architecture research | How to document/architect the content | `solution-architecture-researcher` agent (if installed), else `tw-research` skill |
| 4 Spec update | Incorporate research into requirements | inline |
| 5 Planning | Phased plan with RAID log and DoD | `solution-plan` plugin (if installed), else inline |
| 6 Execution | Write, review, validate, commit per phase | `technical-writing-author` + `technical-writing-reviewer` agents |

**Conditional delegation pattern:**
The manager checks for available agents before selecting a strategy. For Phase 3, if `solution-architecture-researcher` is available it dispatches that agent. Otherwise it invokes `tw-research` as fallback. The same pattern applies to requirements and planning phases as companion plugins are installed — the manager gains capability without requiring updates to its own definition.

**Golden rules enforced:**
- Plan is single source of truth — never deviate without updating it first
- One phase at a time — each phase gates the next
- Atomic work — one phase = one PR
- Requirements have IDs; plan phases reference them
- Every completed phase → commit using Conventional Commits

**Triggers on:** orchestrate, documentation project, new article, writing workflow, phases, manage documentation, start writing project

---

### `technical-writing-author`

**Purpose:** Implements exactly one phase from `plan.md`. Dispatched by the manager during Phase 6 execution. Writes high-quality documentation following the appropriate voice/style skill.

**Input handling:**
- If input is raw dictation or voice transcript: apply `tw-dictation-to-draft` first to produce a clean draft, then continue with the voice skill applied within that skill
- If input is structured notes or outline: apply voice skill directly

**Voice selection rule (always apply exactly one):**
- Public articles, blog posts, framework articles for external audiences → `tw-voice-articles`
- Architecture docs, whitepapers, design frameworks, technical docs → `tw-voice-technical`

**Skills used:**
- `tw-dictation-to-draft` when input is raw dictation (first step, before voice skill)
- One voice skill (selected above, never both)
- `tw-style-technical` for technical docs
- `tw-article-structure` for article structure compliance
- `tw-content-workflow` for phase process
- `tw-add-images` when adding visuals
- `tw-framework-development` when writing framework content
- `tw-compact-text` if document needs size reduction
- `tw-linkedin-post` when completing Phase 8 template validation (produces marketing post)

**Critical constraints:**
- Implements exactly one phase — no skipping ahead
- Stops and escalates if blocked — does not improvise
- Validates all markdown and cross-references before completing
- Prepares output for commit — does not commit directly

**Triggers on:** write documentation, implement phase, draft article, author content, write phase

---

### `technical-writing-reviewer`

**Purpose:** Validates documentation quality after the author completes a phase. Produces a `validation_report.md` with a clear verdict before any merge.

**Validates across 8 categories:**
1. Style guide compliance (voice, tone, speaking artifacts)
2. Clarity (incremental concepts, examples, depth balance)
3. Accuracy (technical accuracy, cross-references, diagrams)
4. Completeness (all requirements addressed, no placeholders)
5. Cross-references (internal/external link validity)
6. Formatting (markdown linting, heading hierarchy)
7. Structure (file organization, naming, templates)
8. Phase completion (DoD met, requirements traced)

**Verdict logic:**
- ✅ PASSED — no blockers, all critical checks pass
- 🟡 PARTIAL — warnings present, no blockers
- 🔴 FAILED — one or more blockers present

**Skills used:** All skills from steps 2–6 of the implementation sequence are active context for the reviewer. Explicitly: `tw-compact-text` if document is oversized; `tw-add-images` to validate image references and descriptions.

**Output:** `plans/<work-item>/validation_report.md`

**`validation_report.md` schema:**
```markdown
# Validation Report: <phase name>

**Date:** YYYY-MM-DD
**Phase:** <phase number and name>
**Verdict:** ✅ PASSED | 🟡 PARTIAL | 🔴 FAILED

## Executive Summary
<1-2 sentence summary of outcome>

## Category Results
| Category | Status | Issue Count |
|----------|--------|-------------|
| 1. Style guide compliance | ✅/🟡/🔴 | n |
| ... | | |

## Blocking Issues (🔴)
- `file.md:line` — <description>

## Warnings (🟡)
- `file.md:line` — <description>

## Recommendations (💡)
- <description>

## Next Steps
<what must happen before merge>

## Sign-off
- [ ] All blockers resolved
- [ ] Author confirms fixes applied
- [ ] Manager approves merge
```

**Triggers on:** review documentation, validate phase, check article quality, review content

---

## Skills

### `tw-voice-articles`

**Source:** `technical-writing/voice-and-style/RULE.md`
**Domain:** Public articles, framework articles, blog posts for external audiences

Voice guide for Thomas Bohn's public writing voice: personal and experiential, first-person narrative, problem-focused openings, pattern recognition language, human texture. Covers opening patterns, transition language, AI-tell avoidance, editing guidelines. **Mutually exclusive with `tw-voice-technical`** — apply one or the other based on document type, never both.

**Triggers on:** article, blog post, public writing, framework article, first-person, voice and style, opening hook

---

### `tw-voice-technical`

**Source:** `technical-writing/voice-tlb/RULE.md` (primary) + `voice-tlb-compact/RULE.md` (merged as reference)
**Domain:** Architecture docs, whitepapers, design frameworks, internal technical documentation

Voice guide for TLB's technical documentation voice: authoritative but approachable, conversational flow, direct and clear. Covers vocabulary and word choice patterns, sentence structure, speaking artifact removal, pace and cadence, dictation-to-written-text conversion. **Mutually exclusive with `tw-voice-articles`.**

`references/voice-patterns-quick-ref.md` — compact lookup tables from `voice-tlb-compact`: key phrases, patterns to avoid, patterns to use, punctuation preferences. Used for fast reference during writing without re-reading the full skill. The author agent relies on the skill to surface this reference — no explicit file path required in the agent definition.

**Triggers on:** technical doc, architecture, whitepaper, design framework, dictation, TLB voice, technical voice

---

### `tw-style-technical`

**Source:** `technical-writing/style-tlb/RULE.md`
**Domain:** Document structure and formatting for technical documentation

Document structure and formatting patterns: metadata templates, section heading patterns, RFC 2119 keyword usage, ADR format, table formatting, code block conventions, list patterns. Separate from voice — covers what the document looks like structurally, not how it sounds.

`references/document-templates.md` — article header template from `.cursor/resources/technical-writing/templates/article-header.md`. Checklists port as-is from `.cursor/resources/` markdown format.

**Triggers on:** document structure, formatting, templates, metadata, section patterns, ADR, RFC 2119

---

### `tw-article-structure`

**Source:** `technical-writing/article-structure/RULE.md`

8-part article structure standard: opening hook, framework introduction, core elements, integration and interaction, practical application, measurement and success, actionable conclusion, references. Covers required elements per section, quality standards, content type variants (framework articles, whitepapers, case studies, measurement guides), formatting standards.

`references/pre-publication-checklist.md` — from `.cursor/resources/technical-writing/checklists/pre-publication.md`. Ports as-is.

**Triggers on:** article structure, 8-part, outline, sections, completeness check, whitepaper structure, case study

---

### `tw-content-workflow`

**Source:** `technical-writing/content-workflow/RULE.md`

Three workflow guides: (1) 9-phase new content creation (research → artifacts → outline → draft → revision → condensing → polish → template validation → final review), (2) 5-phase editing workflow, (3) 5-phase framework extension workflow. Covers file naming conventions, image organization, version control commit format, repository maintenance.

`references/content-creation-checklist.md` — from `.cursor/resources/technical-writing/checklists/content-creation.md`
`references/editing-checklist.md` — from `.cursor/resources/technical-writing/checklists/editing.md`
Both port as-is.

**Triggers on:** content workflow, writing process, phases, draft, revision, editing, file naming, repository maintenance

---

### `tw-add-images`

**Source:** `technical-writing/add-images/RULE.md`

Guide for adding images with hidden HTML comment descriptions for NotebookLM infographic generation. Covers placement rules (immediately after contextual introduction), mutual exclusivity (no duplicate visualizations), naming conventions, alt text requirements, Mermaid diagram workflow, comprehensive description format (diagram type, layout, elements, visual connections, communication goal).

`references/visualization-strategy.md` — from `.cursor/resources/technical-writing/add-images/visualization-strategy-simple.md`. Ports as-is.

**Triggers on:** add images, diagrams, Mermaid, NotebookLM, visualization, infographic, image descriptions

---

### `tw-compact-text`

**Source:** `technical-writing/compact-text/RULE.md`

Compaction function: reduces documents 50%+ while preserving clarity and essential information. Medium-aware — different strategies for whitepapers (language efficiency, depth reduction, maintain narrative) vs. technical docs (prose to tables, structural optimization) vs. Slack (extreme efficiency). 6-phase compaction process. Validation metrics excluding URL text, review headers, image footers, and hidden text.

**Triggers on:** compact, shorten, reduce, condense, too long, word count, size reduction

---

### `tw-framework-development`

**Source:** `framework-design/framework-development/RULE.md`
**Scope note:** Ported from `framework-design/` cursor domain; included here because framework authorship is central to the technical writing workflow. No dedicated framework-design plugin is planned.

Framework completeness requirements for framework-based content: origin story, element definitions with clear vocabulary, visual diagrams, gap analysis with concrete scenarios, failure modes, measurement approach. Specific to writing framework articles — what makes a framework complete and publishable.

**Triggers on:** framework, origin story, elements, gap analysis, failure modes, measurement, framework article, framework completeness

---

### `tw-linkedin-post`

**Source:** `marketing/linkedin-optimization/RULE.md`
**Scope note:** Transitional resident of this plugin. Included because Phase 8 (Template Validation) of the content workflow produces a LinkedIn + Medium post as part of article completion. Migrates to `plugins/marketing/` when that plugin is built. Author agent references this skill by name — no agent changes required when it migrates.

LinkedIn post creation for article publication: algorithm-aware structure, engagement optimization, post format (LinkedIn + Medium sections), hashtag selection, timing guidance, commentary patterns for external articles.

**Triggers on:** LinkedIn, marketing post, publish, social media, article promotion, post, hashtags

---

### `tw-session-reflection`

**Source:** `devops/session-reflection/RULE.md`
**Scope note:** Ported from `devops/` cursor domain; included here as a meta-skill for continuously improving the technical writing plugin's own rules and templates. No dedicated devops plugin is planned.

Post-session retrospective for capturing learnings and continuously improving the plugin's own rules and templates. Covers reflection format, what to capture (what worked, what didn't, rule gaps, template improvements), how to integrate learnings back into skill definitions.

**Triggers on:** reflection, retrospective, session end, wrap up, learnings, what worked, improve rules

---

### `tw-research`

**Source:** New skill (no direct cursor rule equivalent)
**Fallback for:** Phase 3 architecture research when `solution-architecture` plugin is not installed

Lightweight content research skill. Sub-sections:
1. **Topic analysis** — identify core concepts, target audience, what the article needs to prove
2. **Source gathering** — find authoritative references, established frameworks to cite, primary sources
3. **Article landscape review** — survey what already exists on this topic, identify the gap this article fills
4. **Repository pattern review** — review existing articles in the repo for style, structure, and terminology patterns to follow
5. **Research output** — structured notes in a format that feeds directly into Phase 4 spec update: topic summary, key sources, gap statement, architectural decisions to document

**Input:** Topic, scope, and any existing artifacts
**Output:** `research.md` with the 5 sections above, ready for Phase 4 handoff to the manager

**Important:** When the `solution-architecture` plugin is installed, the manager delegates Phase 3 to that plugin's researcher agent instead. This skill acts as a self-contained fallback, not a replacement for deep architectural research.

**Triggers on:** research, content research, topic analysis, source gathering, pre-writing research, investigate topic

---

### `tw-dictation-to-draft`

**Source:** New skill (gap identified from voice-tlb dictation patterns)

Dedicated skill for converting raw voice/speech input into polished written prose.

**Process:**
1. Detect document type from context (article vs. technical doc)
2. Select voice skill: `tw-voice-articles` (articles) or `tw-voice-technical` (technical docs)
3. Remove speaking artifacts: fillers, false starts, speech recognition errors, dictation instructions
4. Restructure run-on sentences and incomplete thoughts while preserving speaker intent
5. Apply selected voice patterns throughout — vocabulary, sentence structure, pace
6. Preserve the speaker's core ideas, examples, and unique phrasing

**Input:** Raw dictation text (messy, unstructured, with artifacts)
**Output:** Clean markdown draft in the selected voice, ready for the author agent to continue refining. The output is a `.md` file structured with the appropriate section headings for the document type.

**Triggers on:** dictation, voice note, transcribe, clean up speech, convert recording, raw transcript, speech to text

---

## Source Mapping

| Cursor Rule | Plugin Component | Type | Notes |
|---|---|---|---|
| `technical-writing-manager` | `technical-writing-manager` | Agent | Conditional delegation pattern added |
| `technical-writing-author` | `technical-writing-author` | Agent | References skills by name |
| `technical-writing-reviewer` | `technical-writing-reviewer` | Agent | References skills by name |
| `voice-and-style` | `tw-voice-articles` | Skill | Renamed for domain clarity |
| `voice-tlb` | `tw-voice-technical` | Skill | Primary content |
| `voice-tlb-compact` | Reference in `tw-voice-technical` | Reference | Merged, not standalone |
| `style-tlb` | `tw-style-technical` | Skill | Direct port |
| `article-structure` | `tw-article-structure` | Skill | Direct port |
| `content-workflow` | `tw-content-workflow` | Skill | Direct port |
| `add-images` | `tw-add-images` | Skill | Direct port |
| `compact-text` | `tw-compact-text` | Skill | Direct port |
| `framework-design/framework-development` | `tw-framework-development` | Skill | Permanent resident; no framework plugin planned |
| `marketing/linkedin-optimization` | `tw-linkedin-post` | Skill | Transitional; migrates to marketing plugin |
| `devops/session-reflection` | `tw-session-reflection` | Skill | Permanent resident; no devops plugin planned |
| *(gap)* | `tw-research` | Skill | New; fallback for Phase 3 |
| *(gap)* | `tw-dictation-to-draft` | Skill | New; standalone dictation workflow |
| `.cursor/resources/technical-writing/` | `references/` per skill | Reference | Distributed to owning skills; port as-is |
| `.cursor/references/` | `references/` in relevant skills | Reference | Artifact examples, emphasis examples |

---

## Future Plugin Integration

The `technical-writing-manager` implements conditional delegation for optional companion plugins:

| Phase | Without companion plugin | With companion plugin installed |
|-------|--------------------------|--------------------------------|
| Phase 1 Requirements | Inline lightweight requirements | Delegates to `solution-requirements` agent |
| Phase 3 Research | `tw-research` skill | Delegates to `solution-architecture-researcher` agent |
| Phase 5 Planning | Inline lightweight planning | Delegates to `solution-plan` agent |

Each companion plugin adds capability to the manager without requiring changes to the manager's definition — the presence of the agent in the available tools is sufficient for the manager to detect and delegate.

When the `tw-linkedin-post` skill migrates to the marketing plugin, the author continues to reference the same skill name. The source moves; the interface stays the same.

---

## Implementation Sequence

Build in this order to maintain a working plugin at each step:

1. **Repo restructure** — create `plugins/technical-writing/` directory, update both manifests, retire root-level `agents/`/`skills/` folders
2. **Voice skills** — `tw-voice-articles`, `tw-voice-technical` (with reference), `tw-style-technical` (with reference)
3. **Structure and workflow skills** — `tw-article-structure` (with reference), `tw-content-workflow` (with references)
4. **Function skills** — `tw-compact-text`, `tw-add-images` (with reference), `tw-dictation-to-draft`
5. **Content-type skills** — `tw-framework-development`, `tw-research`
6. **Publishing and meta skills** — `tw-linkedin-post`, `tw-session-reflection`
7. **Author agent** — depends on all skills from steps 2–6 being present; add dictation input handling and voice selection logic
8. **Reviewer agent** — depends on all skills from steps 2–6; add `validation_report.md` schema
9. **Manager agent** — depends on author and reviewer agents, all skills, conditional delegation pattern
10. **Integration test** — run manager against a real writing task end-to-end
