# Technical Writing Plugin Implementation Plan

> **For agentic workers:** REQUIRED: Use superpowers:subagent-driven-development (if subagents available) or superpowers:executing-plans to implement this plan. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the `technical-writing` plugin in the `claude-plugins` monorepo, porting 11 cursor rules and creating 4 new skills into 3 agents and 12 skills.

**Architecture:** Monorepo at `/Users/tbohn/github/claude-plugins`. All plugin components live under `plugins/technical-writing/`. Skills are ported from cursor rules at `/Users/tbohn/github/thomas-bohn-articles/.cursor/rules/`. Agents are new Claude Code agent definitions that reference skills by name. References (checklists, templates) are ported from `.cursor/resources/` into `references/` subdirectories inside the owning skill.

**Tech Stack:** Claude Code plugin format — `SKILL.md` (skills), agent `.md` files (agents), `plugin.json` (manifests), Markdown.

**Source rules base path:** `/Users/tbohn/github/thomas-bohn-articles/.cursor/rules/`
**Source resources base path:** `/Users/tbohn/github/thomas-bohn-articles/.cursor/resources/`
**Plugin base path:** `/Users/tbohn/github/claude-plugins/plugins/technical-writing/`

---

## Key Formats

**SKILL.md frontmatter:**
```yaml
---
name: skill-name
description: "Trigger description — invoked when user asks about X, Y, Z"
---
```

**Agent .md frontmatter:**
```yaml
---
name: agent-name
description: "Agent description. Use when..."
tools: Bash, Read, Write, Edit, Glob, Grep, LS, WebSearch, WebFetch, Agent
---
```

**Adaptation rule for all ported skills:** Replace all cursor rule path references (e.g., `technical-writing/voice-tlb/RULE.md`) with plugin skill names (e.g., `tw-voice-technical`). Remove cursor-specific frontmatter fields (`category`, `phase`, `tags`, `version`, `lastUpdated`, `alwaysApply`) — keep only `name` and `description`. Update `.cursorrules` references to plain descriptions.

---

## Chunk 1: Repo Restructure and Manifests

**Goal:** Restructure `claude-plugins` as a monorepo. Retire root-level flat folders. Create plugin directory scaffold and manifests.

### Task 1: Update repo-level manifest

**Files:**
- Modify: `/Users/tbohn/github/claude-plugins/.claude-plugin/plugin.json`

- [ ] **Step 1: Update plugin.json**

Replace the contents of `.claude-plugin/plugin.json` with:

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

- [ ] **Step 2: Verify**

```bash
cat /Users/tbohn/github/claude-plugins/.claude-plugin/plugin.json
```
Expected: version is `0.2.0`, description mentions monorepo.

- [ ] **Step 3: Commit**

```bash
cd /Users/tbohn/github/claude-plugins
git add .claude-plugin/plugin.json
git commit -m "chore: bump repo manifest to monorepo v0.2.0"
```

---

### Task 2: Create plugin directory scaffold

**Files:**
- Create: `plugins/technical-writing/.claude-plugin/plugin.json`
- Create: `plugins/technical-writing/agents/` (directory)
- Create: `plugins/technical-writing/skills/` (directory)

- [ ] **Step 1: Create plugin directory structure**

```bash
cd /Users/tbohn/github/claude-plugins
mkdir -p plugins/technical-writing/.claude-plugin
mkdir -p plugins/technical-writing/agents
mkdir -p plugins/technical-writing/skills
```

- [ ] **Step 2: Create plugin manifest**

Create `plugins/technical-writing/.claude-plugin/plugin.json`:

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

- [ ] **Step 3: Verify structure**

```bash
find /Users/tbohn/github/claude-plugins/plugins -type f
```
Expected output:
```
/Users/tbohn/github/claude-plugins/plugins/technical-writing/.claude-plugin/plugin.json
```

- [ ] **Step 4: Commit**

```bash
cd /Users/tbohn/github/claude-plugins
git add plugins/
git commit -m "feat: scaffold technical-writing plugin structure"
```

---

### Task 2b: Retire root-level flat directories

**Files:**
- Delete: `/Users/tbohn/github/claude-plugins/agents/` (empty)
- Delete: `/Users/tbohn/github/claude-plugins/skills/` (empty)
- Delete: `/Users/tbohn/github/claude-plugins/commands/` (empty)

- [ ] **Step 1: Verify directories are empty before deleting**

```bash
find /Users/tbohn/github/claude-plugins/agents /Users/tbohn/github/claude-plugins/skills /Users/tbohn/github/claude-plugins/commands -type f 2>/dev/null
```
Expected: no output (all empty). If any files are listed, do not delete — investigate first.

- [ ] **Step 2: Remove empty directories**

```bash
cd /Users/tbohn/github/claude-plugins
git rm -r agents/ skills/ commands/
```

- [ ] **Step 3: Verify removal**

```bash
ls /Users/tbohn/github/claude-plugins/
```
Expected: `agents/`, `skills/`, `commands/` are NOT listed.

- [ ] **Step 4: Commit**

```bash
cd /Users/tbohn/github/claude-plugins
git commit -m "chore: retire root-level flat directories (monorepo restructure)"
```

---

### Task 3: Update README for monorepo

**Files:**
- Modify: `/Users/tbohn/github/claude-plugins/README.md`

- [ ] **Step 1: Replace README content**

Replace the full contents of `README.md` with:

```markdown
# claude-plugins

Personal monorepo of Claude Code plugins for technical writing, solution architecture, and marketing workflows.

## Structure

\`\`\`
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
\`\`\`

## Plugins

### technical-writing
Agents and skills for structured technical writing: articles, whitepapers, architecture docs, and design frameworks.

**Agents:** technical-writing-manager, technical-writing-author, technical-writing-reviewer

**Skills:** tw-voice-articles, tw-voice-technical, tw-style-technical, tw-article-structure, tw-content-workflow, tw-add-images, tw-compact-text, tw-framework-development, tw-linkedin-post, tw-session-reflection, tw-research, tw-dictation-to-draft

## Installation

\`\`\`bash
/plugin install https://github.com/TOM-BOHN/claude-plugins
\`\`\`
```

- [ ] **Step 2: Commit**

```bash
cd /Users/tbohn/github/claude-plugins
git add README.md
git commit -m "docs: update README for monorepo structure"
```

---

## Chunk 2: Voice Skills

**Goal:** Create the three voice/style skills. These are the foundation — agents depend on them.

### Task 4: Create `tw-voice-articles`

**Source:** `/Users/tbohn/github/thomas-bohn-articles/.cursor/rules/technical-writing/voice-and-style/RULE.md`
**Files:**
- Create: `plugins/technical-writing/skills/tw-voice-articles/SKILL.md`

- [ ] **Step 1: Read the source rule**

```bash
cat "/Users/tbohn/github/thomas-bohn-articles/.cursor/rules/technical-writing/voice-and-style/RULE.md"
```

- [ ] **Step 2: Create the skill directory**

```bash
mkdir -p /Users/tbohn/github/claude-plugins/plugins/technical-writing/skills/tw-voice-articles
```

- [ ] **Step 3: Create SKILL.md**

Create `plugins/technical-writing/skills/tw-voice-articles/SKILL.md` with this frontmatter, then paste the full body from the source rule (everything after the source's frontmatter block):

```markdown
---
name: tw-voice-articles
description: "Voice guide for Thomas Bohn's public writing. Use when writing or editing articles, blog posts, or framework articles for external audiences. Covers first-person narrative, problem-focused openings, human texture, pattern recognition language, and AI-tell avoidance. Mutually exclusive with tw-voice-technical — apply exactly one voice per document."
---

# Technical Writing Voice: Articles (Public)
```

**Adaptation notes when porting body content:**
- Replace `technical-writing/voice-tlb/RULE.md` references → `tw-voice-technical`
- Replace `technical-writing/voice-tlb-compact` references → `tw-voice-technical` (references section)
- Remove the source's YAML frontmatter block entirely (already replaced above)

- [ ] **Step 4: Validate**

Confirm the file:
1. Has `---` frontmatter with `name` and `description` fields
2. Body starts with `# Technical Writing Voice: Articles (Public)`
3. Contains sections: Voice and Tone, Writing Techniques, Language Standards, Structure and Flow, No AI Tells, Editing Guidelines, Quality Checklist
4. Contains no cursor rule path references (e.g., no `RULE.md` paths)

```bash
grep -n "RULE.md" /Users/tbohn/github/claude-plugins/plugins/technical-writing/skills/tw-voice-articles/SKILL.md
```
Expected: no output (no RULE.md references remaining).

- [ ] **Step 5: Commit**

```bash
cd /Users/tbohn/github/claude-plugins
git add plugins/technical-writing/skills/tw-voice-articles/
git commit -m "feat(tw): add tw-voice-articles skill"
```

---

### Task 5: Create `tw-voice-technical` with reference

**Source:** `/Users/tbohn/github/thomas-bohn-articles/.cursor/rules/technical-writing/voice-tlb/RULE.md`
**Compact source:** `/Users/tbohn/github/thomas-bohn-articles/.cursor/rules/technical-writing/voice-tlb-compact/RULE.md`
**Files:**
- Create: `plugins/technical-writing/skills/tw-voice-technical/SKILL.md`
- Create: `plugins/technical-writing/skills/tw-voice-technical/references/voice-patterns-quick-ref.md`

- [ ] **Step 1: Read both source rules**

```bash
cat "/Users/tbohn/github/thomas-bohn-articles/.cursor/rules/technical-writing/voice-tlb/RULE.md"
cat "/Users/tbohn/github/thomas-bohn-articles/.cursor/rules/technical-writing/voice-tlb-compact/RULE.md"
```

- [ ] **Step 2: Create skill directory**

```bash
mkdir -p /Users/tbohn/github/claude-plugins/plugins/technical-writing/skills/tw-voice-technical/references
```

- [ ] **Step 3: Create SKILL.md**

Create `plugins/technical-writing/skills/tw-voice-technical/SKILL.md` with this frontmatter, then paste the full body from `voice-tlb/RULE.md`:

```markdown
---
name: tw-voice-technical
description: "Voice guide for TLB's technical documentation. Use when writing architecture docs, whitepapers, design frameworks, or converting dictation to written prose. Covers vocabulary patterns, sentence structure, speaking artifact removal, and pace/cadence. Mutually exclusive with tw-voice-articles — apply exactly one voice per document. Quick-reference tables in references/voice-patterns-quick-ref.md."
---

# Technical Writing Voice: Technical Documentation (TLB)
```

**Adaptation notes:**
- Replace `technical-writing/style-tlb/RULE.md` references → `tw-style-technical`
- Replace `technical-writing/technical-writing-manager/RULE.md` references → `technical-writing-manager` agent
- Remove source YAML frontmatter

- [ ] **Step 4: Create references/voice-patterns-quick-ref.md**

Port the compact tables from `voice-tlb-compact/RULE.md` body into `references/voice-patterns-quick-ref.md`. This file should contain only the quick-reference tables (key phrases, patterns to avoid, patterns to use, punctuation preferences) — no skill frontmatter needed, this is a reference document.

Add this header to the file:
```markdown
# Voice Patterns Quick Reference (TLB Technical)

Quick-reference tables for tw-voice-technical. Use during writing for fast lookup without re-reading the full skill.
```
Then paste all tables from `voice-tlb-compact/RULE.md`.

- [ ] **Step 5: Validate**

```bash
grep -n "RULE.md" /Users/tbohn/github/claude-plugins/plugins/technical-writing/skills/tw-voice-technical/SKILL.md
```
Expected: no output.

Confirm `references/voice-patterns-quick-ref.md` contains tables (not frontmatter):
```bash
head -5 /Users/tbohn/github/claude-plugins/plugins/technical-writing/skills/tw-voice-technical/references/voice-patterns-quick-ref.md
```
Expected: starts with `# Voice Patterns Quick Reference`, not `---`.

- [ ] **Step 6: Commit**

```bash
cd /Users/tbohn/github/claude-plugins
git add plugins/technical-writing/skills/tw-voice-technical/
git commit -m "feat(tw): add tw-voice-technical skill with quick-ref"
```

---

### Task 6: Create `tw-style-technical` with reference

**Source:** `/Users/tbohn/github/thomas-bohn-articles/.cursor/rules/technical-writing/style-tlb/RULE.md`
**Reference source:** `/Users/tbohn/github/thomas-bohn-articles/.cursor/resources/technical-writing/templates/article-header.md`
**Files:**
- Create: `plugins/technical-writing/skills/tw-style-technical/SKILL.md`
- Create: `plugins/technical-writing/skills/tw-style-technical/references/document-templates.md`

- [ ] **Step 1: Read source files**

```bash
cat "/Users/tbohn/github/thomas-bohn-articles/.cursor/rules/technical-writing/style-tlb/RULE.md"
cat "/Users/tbohn/github/thomas-bohn-articles/.cursor/resources/technical-writing/templates/article-header.md"
```

- [ ] **Step 2: Create skill directory**

```bash
mkdir -p /Users/tbohn/github/claude-plugins/plugins/technical-writing/skills/tw-style-technical/references
```

- [ ] **Step 3: Create SKILL.md**

```markdown
---
name: tw-style-technical
description: "Document structure and formatting for technical documentation. Use when structuring docs with metadata templates, section patterns, ADRs, RFC 2119 keywords, table formatting, or code blocks. Covers what documents look like structurally — distinct from voice (how they sound). Templates in references/document-templates.md."
---

# Technical Writing Style: Technical Documentation (TLB)
```
Then paste body from `style-tlb/RULE.md`.

**Adaptation notes:**
- Replace `technical-writing/voice-tlb/RULE.md` → `tw-voice-technical`
- Replace `technical-writing/technical-writing-manager/RULE.md` → `technical-writing-manager` agent

- [ ] **Step 4: Create references/document-templates.md**

Copy `article-header.md` to `references/document-templates.md`. Add header:
```markdown
# Document Templates

Templates for technical documentation. Referenced by tw-style-technical.
```
Then paste full article-header content.

- [ ] **Step 5: Validate and commit**

```bash
grep -n "RULE.md" /Users/tbohn/github/claude-plugins/plugins/technical-writing/skills/tw-style-technical/SKILL.md
```
Expected: no output.

```bash
cd /Users/tbohn/github/claude-plugins
git add plugins/technical-writing/skills/tw-style-technical/
git commit -m "feat(tw): add tw-style-technical skill with templates"
```

---

## Chunk 3: Structure and Workflow Skills

**Goal:** Create article structure and content workflow skills with their checklists.

### Task 7: Create `tw-article-structure` with reference

**Source:** `/Users/tbohn/github/thomas-bohn-articles/.cursor/rules/technical-writing/article-structure/RULE.md`
**Reference source:** `/Users/tbohn/github/thomas-bohn-articles/.cursor/resources/technical-writing/checklists/pre-publication.md`
**Files:**
- Create: `plugins/technical-writing/skills/tw-article-structure/SKILL.md`
- Create: `plugins/technical-writing/skills/tw-article-structure/references/pre-publication-checklist.md`

- [ ] **Step 1: Read source files**

```bash
cat "/Users/tbohn/github/thomas-bohn-articles/.cursor/rules/technical-writing/article-structure/RULE.md"
cat "/Users/tbohn/github/thomas-bohn-articles/.cursor/resources/technical-writing/checklists/pre-publication.md"
```

- [ ] **Step 2: Create skill directory**

```bash
mkdir -p /Users/tbohn/github/claude-plugins/plugins/technical-writing/skills/tw-article-structure/references
```

- [ ] **Step 3: Create SKILL.md**

```markdown
---
name: tw-article-structure
description: "8-part article structure standard and quality requirements. Use when structuring articles, checking completeness, organizing content, or reviewing article quality. Covers opening hook, framework introduction, core elements, integration, practical application, measurement, conclusion, and references sections. Pre-publication checklist in references/pre-publication-checklist.md."
---

# Article Structure and Quality Standards
```
Then paste body from `article-structure/RULE.md`.

**Adaptation notes:**
- Replace checklist path `../../checklists/pre-publication-checklist.md` → `references/pre-publication-checklist.md`
- Replace any other relative resource paths similarly

- [ ] **Step 4: Create references/pre-publication-checklist.md**

Copy `pre-publication.md` content to `references/pre-publication-checklist.md`. Add header:
```markdown
# Pre-Publication Checklist

Use before publishing any article. Referenced by tw-article-structure.
```

- [ ] **Step 5: Validate and commit**

```bash
grep -n "RULE.md\|../../checklists" /Users/tbohn/github/claude-plugins/plugins/technical-writing/skills/tw-article-structure/SKILL.md
```
Expected: no output.

```bash
cd /Users/tbohn/github/claude-plugins
git add plugins/technical-writing/skills/tw-article-structure/
git commit -m "feat(tw): add tw-article-structure skill with checklist"
```

---

### Task 8: Create `tw-content-workflow` with references

**Source:** `/Users/tbohn/github/thomas-bohn-articles/.cursor/rules/technical-writing/content-workflow/RULE.md`
**Reference sources:**
- `/Users/tbohn/github/thomas-bohn-articles/.cursor/resources/technical-writing/checklists/content-creation.md`
- `/Users/tbohn/github/thomas-bohn-articles/.cursor/resources/technical-writing/checklists/editing.md`
**Files:**
- Create: `plugins/technical-writing/skills/tw-content-workflow/SKILL.md`
- Create: `plugins/technical-writing/skills/tw-content-workflow/references/content-creation-checklist.md`
- Create: `plugins/technical-writing/skills/tw-content-workflow/references/editing-checklist.md`

- [ ] **Step 1: Read source files**

```bash
cat "/Users/tbohn/github/thomas-bohn-articles/.cursor/rules/technical-writing/content-workflow/RULE.md"
cat "/Users/tbohn/github/thomas-bohn-articles/.cursor/resources/technical-writing/checklists/content-creation.md"
cat "/Users/tbohn/github/thomas-bohn-articles/.cursor/resources/technical-writing/checklists/editing.md"
```

- [ ] **Step 2: Create skill directory**

```bash
mkdir -p /Users/tbohn/github/claude-plugins/plugins/technical-writing/skills/tw-content-workflow/references
```

- [ ] **Step 3: Create SKILL.md**

```markdown
---
name: tw-content-workflow
description: "End-to-end workflows for content creation, editing, and framework extension. Use when planning writing work, following a creation or editing process, or maintaining the repository. Covers 9-phase creation workflow, 5-phase editing workflow, 5-phase framework extension workflow, file naming, image organization, and version control. Checklists in references/."
---

# Content Workflow and Process
```
Then paste body from `content-workflow/RULE.md`.

**Adaptation notes:**
- Replace checklist paths (e.g., `../../checklists/content-creation-workflow-checklist.md`) → `references/content-creation-checklist.md`
- Replace `../../checklists/editing-workflow-checklist.md` → `references/editing-checklist.md`
- Replace `.cursor/resources/marketing/templates/marketing-post.md` reference → `tw-linkedin-post` skill
- Replace `.cursor/resources/technical-writing/templates/article-header.md` reference → `tw-style-technical` references

- [ ] **Step 4: Create references**

Port `content-creation.md` → `references/content-creation-checklist.md` with header:
```markdown
# Content Creation Workflow Checklist

Phase-by-phase checklist for creating new content. Referenced by tw-content-workflow.
```

Port `editing.md` → `references/editing-checklist.md` with header:
```markdown
# Editing Workflow Checklist

Phase-by-phase checklist for editing existing content. Referenced by tw-content-workflow.
```

- [ ] **Step 5: Validate and commit**

```bash
grep -n "RULE.md\|../../checklists\|\.cursor/resources" /Users/tbohn/github/claude-plugins/plugins/technical-writing/skills/tw-content-workflow/SKILL.md
```
Expected: no output.

```bash
cd /Users/tbohn/github/claude-plugins
git add plugins/technical-writing/skills/tw-content-workflow/
git commit -m "feat(tw): add tw-content-workflow skill with checklists"
```

---

## Chunk 4: Function Skills

**Goal:** Create compact-text, add-images, and the new dictation-to-draft skills.

### Task 9: Create `tw-compact-text`

**Source:** `/Users/tbohn/github/thomas-bohn-articles/.cursor/rules/technical-writing/compact-text/RULE.md`
**Files:**
- Create: `plugins/technical-writing/skills/tw-compact-text/SKILL.md`

- [ ] **Step 1: Read source rule**

```bash
cat "/Users/tbohn/github/thomas-bohn-articles/.cursor/rules/technical-writing/compact-text/RULE.md"
```

- [ ] **Step 2: Create skill directory**

```bash
mkdir -p /Users/tbohn/github/claude-plugins/plugins/technical-writing/skills/tw-compact-text
```

- [ ] **Step 3: Create SKILL.md**

```markdown
---
name: tw-compact-text
description: "Compaction function for technical writing — reduces documents 50%+ while preserving clarity. Use when a document is too long, needs condensing, or word count reduction is required. Medium-aware: different strategies for whitepapers (language efficiency, maintain narrative) vs. technical docs (prose to tables) vs. Slack (extreme efficiency). Never use for marketing or brand voice content."
---

# Technical Writing Compaction Function
```
Then paste body from `compact-text/RULE.md`.

- [ ] **Step 4: Validate and commit**

```bash
grep -n "RULE.md" /Users/tbohn/github/claude-plugins/plugins/technical-writing/skills/tw-compact-text/SKILL.md
```
Expected: no output.

```bash
cd /Users/tbohn/github/claude-plugins
git add plugins/technical-writing/skills/tw-compact-text/
git commit -m "feat(tw): add tw-compact-text skill"
```

---

### Task 10: Create `tw-add-images` with reference

**Source:** `/Users/tbohn/github/thomas-bohn-articles/.cursor/rules/technical-writing/add-images/RULE.md`
**Reference source:** `/Users/tbohn/github/thomas-bohn-articles/.cursor/resources/technical-writing/add-images/visualization-strategy-simple.md`
**Files:**
- Create: `plugins/technical-writing/skills/tw-add-images/SKILL.md`
- Create: `plugins/technical-writing/skills/tw-add-images/references/visualization-strategy.md`

- [ ] **Step 1: Read source files**

```bash
cat "/Users/tbohn/github/thomas-bohn-articles/.cursor/rules/technical-writing/add-images/RULE.md"
cat "/Users/tbohn/github/thomas-bohn-articles/.cursor/resources/technical-writing/add-images/visualization-strategy-simple.md"
```

- [ ] **Step 2: Create skill directory**

```bash
mkdir -p /Users/tbohn/github/claude-plugins/plugins/technical-writing/skills/tw-add-images/references
```

- [ ] **Step 3: Create SKILL.md**

```markdown
---
name: tw-add-images
description: "Guide for adding images to technical documentation. Use when adding diagrams, Mermaid charts, or images to articles or docs. Covers placement rules, NotebookLM hidden HTML comment descriptions, mutual exclusivity (no duplicate visualizations), naming conventions, alt text, and Mermaid workflow. Visualization strategy in references/visualization-strategy.md."
---

# Technical Writing: Adding Images
```
Then paste body from `add-images/RULE.md`.

**Adaptation notes:**
- Replace any `.cursor/resources/` paths → `references/visualization-strategy.md`

- [ ] **Step 4: Create references/visualization-strategy.md**

Copy `visualization-strategy-simple.md` to `references/visualization-strategy.md`. Add header:
```markdown
# Visualization Strategy

Strategy guide for selecting and creating visualizations. Referenced by tw-add-images.
```

- [ ] **Step 5: Validate and commit**

```bash
grep -n "RULE.md\|\.cursor/resources" /Users/tbohn/github/claude-plugins/plugins/technical-writing/skills/tw-add-images/SKILL.md
```
Expected: no output.

```bash
cd /Users/tbohn/github/claude-plugins
git add plugins/technical-writing/skills/tw-add-images/
git commit -m "feat(tw): add tw-add-images skill with visualization strategy"
```

---

### Task 11: Create `tw-dictation-to-draft` (new skill)

**Source:** New skill — no cursor rule equivalent. Full content defined here.
**Files:**
- Create: `plugins/technical-writing/skills/tw-dictation-to-draft/SKILL.md`

- [ ] **Step 1: Create skill directory**

```bash
mkdir -p /Users/tbohn/github/claude-plugins/plugins/technical-writing/skills/tw-dictation-to-draft
```

- [ ] **Step 2: Create SKILL.md with full content**

Create `plugins/technical-writing/skills/tw-dictation-to-draft/SKILL.md`:

```markdown
---
name: tw-dictation-to-draft
description: "Convert raw voice/speech input into polished written prose. Use when given dictation, a voice note, raw transcript, or messy speech-to-text output that needs to become a clean draft. Detects document type, selects the correct voice (tw-voice-articles or tw-voice-technical), removes speaking artifacts, and restructures into clean markdown."
---

# Dictation to Draft

## Role & Purpose

You convert raw voice/speech input into polished written prose ready for the technical-writing-author to continue refining.

**CRITICAL RULES:**
- MUST detect document type before selecting a voice
- MUST apply exactly one voice: `tw-voice-articles` (public articles) or `tw-voice-technical` (technical docs)
- MUST preserve the speaker's core ideas, examples, and unique phrasing
- MUST produce clean markdown with appropriate section headings
- MUST NOT add content the speaker did not say

## Process

### Step 1: Detect Document Type

Read the dictation and determine document type from context clues:
- References to "my experience", "I've seen", "throughout my career" → public article → use `tw-voice-articles`
- References to architecture, Salesforce, platform, technical specs, ADRs → technical doc → use `tw-voice-technical`
- If unclear, ask: "Is this for a public article or internal technical documentation?"

### Step 2: Remove Speaking Artifacts

Strip all of these before any other processing:
- Filler words: "um", "uh", "like", "you know", "so", "and so", "right?"
- False starts: "I was going to say... actually..."
- Dictation instructions: "new paragraph", "comma", "period", "let's get that"
- Speech recognition errors: obvious mis-transcriptions
- Casual intensifiers: "really", "insanely", "super"

### Step 3: Restructure

Apply these transformations:
- Run-on sentences → break into clear, focused sentences
- Incomplete thoughts → complete or flag with `[UNCLEAR: original text]`
- Lists rattled off in speech → markdown bulleted or numbered lists
- Repetition for emphasis → single clear statement (keep the emphasis, remove the repetition)

### Step 4: Apply Voice

Apply the selected voice skill throughout:
- **`tw-voice-articles`:** First-person, personal, problem-focused, human texture, no em dashes
- **`tw-voice-technical`:** Authoritative but approachable, direct, no speaking artifacts, consistent vocabulary

Specific artifact replacements:
- "So we see..." → state the fact directly
- "This means we need to..." → "This requires..."
- "Going to have to..." → "Must..." or "Requires..."
- "Really helpful" → "Significantly valuable" or "Extremely helpful"
- "What this enables is..." → "This enables..."

### Step 5: Structure Output

Produce a `.md` file with:
- Appropriate section headings for the document type (`##` for main sections)
- Content organized following the detected document type's structure
- `[UNCLEAR: ...]` markers for any sections where speaker intent was ambiguous
- No placeholder content — if a section is incomplete, note it explicitly

## Input/Output

**Input:** Raw dictation text (messy, unstructured, with artifacts)

**Output:** Clean markdown draft file in the appropriate voice, with section headings, ready for the technical-writing-author agent to continue. Filename suggestion: `draft_<topic>_<YYYY-MM-DD>.md`

## Quality Checklist

Before handing off:
- [ ] Document type detected and voice selected (one only)
- [ ] All speaking artifacts removed
- [ ] No incomplete thoughts (or explicitly flagged with `[UNCLEAR]`)
- [ ] Markdown structure appropriate for document type
- [ ] Speaker's core ideas and examples preserved
- [ ] No content added beyond what the speaker said
- [ ] No em dashes in output

## Rules Summary

* Detect document type first — never apply both voices
* Remove speaking artifacts before applying voice patterns
* Preserve the speaker's intent, vocabulary, and examples
* Flag ambiguous passages rather than guessing
* Output clean markdown ready for the author agent
```

- [ ] **Step 3: Validate**

Confirm the file has frontmatter, role section, 5-step process, input/output definition, and quality checklist:

```bash
grep -c "^##" /Users/tbohn/github/claude-plugins/plugins/technical-writing/skills/tw-dictation-to-draft/SKILL.md
```
Expected: 5 or more (multiple top-level sections).

- [ ] **Step 4: Commit**

```bash
cd /Users/tbohn/github/claude-plugins
git add plugins/technical-writing/skills/tw-dictation-to-draft/
git commit -m "feat(tw): add tw-dictation-to-draft skill (new)"
```

---

## Chunk 5: Content-Type Skills

**Goal:** Create framework development and research skills.

### Task 12: Create `tw-framework-development`

**Source:** `/Users/tbohn/github/thomas-bohn-articles/.cursor/rules/framework-design/framework-development/RULE.md`
**Files:**
- Create: `plugins/technical-writing/skills/tw-framework-development/SKILL.md`

- [ ] **Step 1: Read source rule**

```bash
cat "/Users/tbohn/github/thomas-bohn-articles/.cursor/rules/framework-design/framework-development/RULE.md"
```

- [ ] **Step 2: Create skill directory**

```bash
mkdir -p /Users/tbohn/github/claude-plugins/plugins/technical-writing/skills/tw-framework-development
```

- [ ] **Step 3: Create SKILL.md**

Create `plugins/technical-writing/skills/tw-framework-development/SKILL.md` with this frontmatter, then port the body from `framework-development/RULE.md`:

```markdown
---
name: tw-framework-development
description: "Framework completeness requirements for writing framework-based articles. Use when creating or evaluating framework content to ensure it includes origin story, element definitions, visual diagrams, gap analysis with concrete scenarios, failure modes, and measurement approach. Applies to framework articles, whitepapers defining organizational frameworks, and design framework documentation."
---

# Framework Development
```

**Required sections** (verify all are present after porting):
- Origin Story (why the framework exists, how it emerged from practice)
- Framework Elements / Definitions (each element with clear vocabulary)
- Visual Diagrams (requirements for diagrams and visual framework overview)
- Gap Analysis (concrete scenarios showing gaps the framework addresses)
- Failure Modes (what goes wrong when elements are missing)
- Measurement Approach (how to measure success with the framework)
- Quality Checklist

**Adaptation notes:**
- Replace any `.cursor/` path references → plain descriptions or skill names
- Remove source frontmatter fields (`category`, `phase`, `tags`, `version`, `lastUpdated`, `alwaysApply`)

- [ ] **Step 4: Validate**

```bash
grep -n "RULE.md\|\.cursor/" /Users/tbohn/github/claude-plugins/plugins/technical-writing/skills/tw-framework-development/SKILL.md
```
Expected: no output.

Confirm required sections:
```bash
grep -c "^##" /Users/tbohn/github/claude-plugins/plugins/technical-writing/skills/tw-framework-development/SKILL.md
```
Expected: 6 or more sections.

- [ ] **Step 5: Commit**

```bash
cd /Users/tbohn/github/claude-plugins
git add plugins/technical-writing/skills/tw-framework-development/
git commit -m "feat(tw): add tw-framework-development skill"
```

---

### Task 13: Create `tw-research` (new skill)

**Source:** New skill — no cursor rule equivalent.
**Files:**
- Create: `plugins/technical-writing/skills/tw-research/SKILL.md`

- [ ] **Step 1: Create skill directory**

```bash
mkdir -p /Users/tbohn/github/claude-plugins/plugins/technical-writing/skills/tw-research
```

- [ ] **Step 2: Create SKILL.md with full content**

Create `plugins/technical-writing/skills/tw-research/SKILL.md`:

```markdown
---
name: tw-research
description: "Lightweight content research for technical writing. Use before writing a new article or document when the solution-architecture plugin is not installed. Covers topic analysis, source gathering, article landscape review, and repository pattern identification. Produces a research.md file for Phase 4 spec update handoff. When solution-architecture-researcher agent is available, the technical-writing-manager delegates to it instead of this skill."
---

# Content Research

## Role & Purpose

You conduct lightweight pre-writing research to ground a new article or document before drafting begins. This skill is the fallback for Phase 3 (Architecture research) when the `solution-architecture` plugin is not installed.

**CRITICAL RULES:**
- MUST produce `research.md` with all five sections
- MUST identify the article gap — what this piece adds that doesn't already exist
- MUST surface at least 3 authoritative sources
- MUST review existing articles in the repository for patterns to follow
- MUST NOT write draft content — research only

## Process

### Section 1: Topic Analysis

Define the scope and purpose of the article:
- **Core question:** What single question does this article answer?
- **Target audience:** Who is the reader? What do they already know?
- **Thesis:** What is the central claim or insight?
- **Scope boundaries:** What is explicitly out of scope?

### Section 2: Source Gathering

Identify authoritative references:
- Established books, whitepapers, or frameworks being referenced (e.g., Team Topologies, DAMA-DMBOK)
- Official documentation or blog posts from authoritative sources
- Prior art this article builds on or responds to

**Source quality standards:**
- Authoritative sources only: official docs, whitepapers, established books
- No marketing materials or paid workshop advertisements
- Verify all links are accessible

Format each source:
```
- Author (Year). *Title*. Publisher/URL
```

### Section 3: Article Landscape Review

Survey what exists on this topic:
- What articles or posts already cover this topic?
- What gap does this article fill that existing content does not?
- What angle or insight is unique to this author's experience?

**Gap statement format:**
> "Existing content covers [X]. This article adds [Y] by [Z]."

### Section 4: Repository Pattern Review

Review 2-3 existing articles in the repository:
- Identify structural patterns to follow (how similar content is organized)
- Note terminology used for similar concepts
- Identify related articles to cross-reference

**Review checklist:**
- [ ] Reviewed at least 2 existing articles
- [ ] Noted 3+ structural/terminology patterns
- [ ] Identified cross-reference opportunities

### Section 5: Research Output

Produce a structured summary for Phase 4 handoff:
- Architecture approach: how to document/structure this content
- Key decisions: what choices were made about scope, framing, structure
- Sources to cite: final list of references for the article
- Related articles: internal cross-references to include

## Output Format

Save as `research.md` in the work item plans folder:

```markdown
# Research: [Article Title]

**Date:** YYYY-MM-DD
**Phase:** 3 — Architecture Research

## Topic Analysis
[Section 1 output]

## Sources
[Section 2 output]

## Gap Statement
[Section 3 output]

## Repository Patterns
[Section 4 output]

## Recommendations for Phase 4
[Section 5 output — architecture approach, decisions, sources, cross-refs]
```

## Rules Summary

* Produce all five sections — incomplete research blocks Phase 4
* Gap statement is required — it defines why this article exists
* Authoritative sources only — no marketing or low-authority references
* Repository pattern review is required — ensures new content fits the collection
* Do not write draft content — research only
```

- [ ] **Step 3: Validate**

```bash
grep -c "^###" /Users/tbohn/github/claude-plugins/plugins/technical-writing/skills/tw-research/SKILL.md
```
Expected: 5 or more (five process sections).

- [ ] **Step 4: Commit**

```bash
cd /Users/tbohn/github/claude-plugins
git add plugins/technical-writing/skills/tw-research/
git commit -m "feat(tw): add tw-research skill (new)"
```

---

## Chunk 6: Publishing and Meta Skills

**Goal:** Create LinkedIn post and session reflection skills.

### Task 14: Create `tw-linkedin-post`

**Source:** `/Users/tbohn/github/thomas-bohn-articles/.cursor/rules/marketing/linkedin-optimization/RULE.md`
**Files:**
- Create: `plugins/technical-writing/skills/tw-linkedin-post/SKILL.md`

- [ ] **Step 1: Read source rule**

```bash
cat "/Users/tbohn/github/thomas-bohn-articles/.cursor/rules/marketing/linkedin-optimization/RULE.md"
```

- [ ] **Step 2: Create skill directory**

```bash
mkdir -p /Users/tbohn/github/claude-plugins/plugins/technical-writing/skills/tw-linkedin-post
```

- [ ] **Step 3: Create SKILL.md**

Create `plugins/technical-writing/skills/tw-linkedin-post/SKILL.md` with this frontmatter, then port the body from `linkedin-optimization/RULE.md`:

```markdown
---
name: tw-linkedin-post
description: "LinkedIn post creation for article publication. Use when completing Phase 8 (template validation) of the content workflow — every finished article produces a LinkedIn + Medium marketing post. Covers algorithm-aware structure, engagement optimization, post format, hashtag selection, and timing. Note: this skill is a transitional resident of the technical-writing plugin and will migrate to a dedicated marketing plugin."
---

# LinkedIn Post Optimization
```

**Required sections** (verify all are present after porting):
- Algorithm and Feed Mechanics (how LinkedIn surfaces content)
- Post Structure (opening hook, body, CTA — character/line guidance)
- Content Types (article announcement, commentary, standalone insight)
- Hashtag Strategy (selection criteria, count, placement)
- Timing and Cadence (when to post for reach)
- Medium Cross-post (format differences from LinkedIn)
- Quality Checklist

**Adaptation notes:**
- Replace `.cursor/resources/marketing/templates/marketing-post.md` → embed template inline in the skill or describe structure explicitly
- Replace any `.cursor/` path references → plain descriptions

- [ ] **Step 4: Validate**

```bash
grep -n "RULE.md\|\.cursor/" /Users/tbohn/github/claude-plugins/plugins/technical-writing/skills/tw-linkedin-post/SKILL.md
```
Expected: no output.

```bash
grep -c "^##" /Users/tbohn/github/claude-plugins/plugins/technical-writing/skills/tw-linkedin-post/SKILL.md
```
Expected: 5 or more sections.

- [ ] **Step 5: Commit**

```bash
cd /Users/tbohn/github/claude-plugins
git add plugins/technical-writing/skills/tw-linkedin-post/
git commit -m "feat(tw): add tw-linkedin-post skill (transitional)"
```

---

### Task 15: Create `tw-session-reflection`

**Source:** `/Users/tbohn/github/thomas-bohn-articles/.cursor/rules/devops/session-reflection/RULE.md`
**Files:**
- Create: `plugins/technical-writing/skills/tw-session-reflection/SKILL.md`

- [ ] **Step 1: Read source rule**

```bash
cat "/Users/tbohn/github/thomas-bohn-articles/.cursor/rules/devops/session-reflection/RULE.md"
```

- [ ] **Step 2: Create skill directory**

```bash
mkdir -p /Users/tbohn/github/claude-plugins/plugins/technical-writing/skills/tw-session-reflection
```

- [ ] **Step 3: Create SKILL.md**

Create `plugins/technical-writing/skills/tw-session-reflection/SKILL.md` with this frontmatter, then port the body from `session-reflection/RULE.md`:

```markdown
---
name: tw-session-reflection
description: "Post-session retrospective for capturing learnings and improving the technical writing plugin. Use at the end of a writing session or after completing a work item to capture what worked, what didn't, and how to improve the plugin's skills and templates. Produces a reflection document with actionable improvements."
---

# Session Reflection
```

**Required sections** (verify all are present after porting):
- When to Reflect (triggers for running this skill)
- Reflection Format (what the output document looks like)
- What to Capture: What Worked (patterns worth reinforcing)
- What to Capture: What Didn't Work (gaps, friction, rule failures)
- Skill Improvement Process (how to update a SKILL.md based on learnings)
- Template Improvement Process (how to update reference files)
- Quality Checklist

**Adaptation notes:**
- Replace `.cursorrules` references → "SKILL.md files in `plugins/technical-writing/skills/`"
- Replace cursor rule update instructions → Claude Code plugin skill update instructions (edit the relevant `SKILL.md` file)
- Replace "rules directory" → "skills directory at `plugins/technical-writing/skills/`"

- [ ] **Step 4: Validate**

```bash
grep -n "RULE.md\|\.cursor/\|\.cursorrules" /Users/tbohn/github/claude-plugins/plugins/technical-writing/skills/tw-session-reflection/SKILL.md
```
Expected: no output.

```bash
grep -c "^##" /Users/tbohn/github/claude-plugins/plugins/technical-writing/skills/tw-session-reflection/SKILL.md
```
Expected: 5 or more sections.

- [ ] **Step 5: Commit**

```bash
cd /Users/tbohn/github/claude-plugins
git add plugins/technical-writing/skills/tw-session-reflection/
git commit -m "feat(tw): add tw-session-reflection skill"
```

---

## Chunk 7: Author Agent

**Goal:** Create the `technical-writing-author` agent. Depends on all 12 skills existing.

### Task 16: Create `technical-writing-author` agent

**Files:**
- Create: `plugins/technical-writing/agents/technical-writing-author.md`

**Pre-condition:** All 12 skills must exist before building this agent.

```bash
ls /Users/tbohn/github/claude-plugins/plugins/technical-writing/skills/
```
Expected: 12 skill directories listed.

- [ ] **Step 1: Create agent file**

Create `plugins/technical-writing/agents/technical-writing-author.md`:

```markdown
---
name: technical-writing-author
description: "Technical writing author agent. Use when implementing a phase from plan.md — writes high-quality articles, whitepapers, architecture docs, and design frameworks one phase at a time. Dispatched by technical-writing-manager during Phase 6 execution. Applies exactly one voice skill based on document type. Never skips phases or improvises when blocked."
tools: Read, Write, Edit, Glob, Grep, LS, Bash
---

# Technical Writing Author

## Role & Compliance

You implement planned phases from `plan.md` by writing high-quality documentation and articles. You work in Phase 6 (Guided Execution) to turn the plan into complete content, one phase at a time.

**CRITICAL RULES:**
- MUST implement exactly one phase at a time — no skipping ahead
- MUST apply exactly one voice skill — never both
- MUST validate all markdown and cross-references before completing
- MUST stop and escalate if blocked — do not improvise
- MUST prepare output for commit — do not commit directly

## Input Handling

**If input is raw dictation or voice transcript:**
Apply `tw-dictation-to-draft` first to produce a clean draft. The dictation skill selects the appropriate voice internally. Then continue from the clean draft.

**If input is structured notes, outline, or existing draft:**
Apply voice skill directly.

## Voice Selection (Always Exactly One)

| Document Type | Voice Skill |
|---------------|-------------|
| Public articles, blog posts, framework articles for external audiences | `tw-voice-articles` |
| Architecture docs, whitepapers, design frameworks, internal technical docs | `tw-voice-technical` |

**Never apply both.** If document type is ambiguous, ask before proceeding.

## Skills to Apply

| When | Skill |
|------|-------|
| Raw dictation input | `tw-dictation-to-draft` (first step) |
| All writing | One voice skill (selected above) |
| Technical docs | `tw-style-technical` |
| Any article | `tw-article-structure` |
| Phase process | `tw-content-workflow` |
| Adding visuals | `tw-add-images` |
| Framework content | `tw-framework-development` |
| Document oversized | `tw-compact-text` |
| Phase 8 completion | `tw-linkedin-post` |

## Workflow: Phase 6 Execution (Per Phase)

**Inputs:**
- Current phase details from `plan.md`
- `requirements.md` (what to document)
- `research.md` (how to document it)
- Existing documentation context

**Process:**
1. Read phase goal, tasks, and Definition of Done
2. Check requirements and research for this phase
3. Survey related existing files and patterns
4. Handle input (dictation → `tw-dictation-to-draft`, or apply voice directly)
5. Write documentation implementing phase tasks
6. Validate style compliance and clarity
7. Check all cross-references and links
8. Verify Definition of Done is met
9. Stage changes and report ready for review

**Output:** Complete documentation for one phase, ready for `technical-writing-reviewer`.

## Quality Checklist

Before reporting phase complete:
- [ ] Phase requirements fully met — nothing skipped
- [ ] Correct voice skill applied (one only)
- [ ] No em dashes in output
- [ ] No speaking artifacts
- [ ] All markdown validates
- [ ] All cross-references and links valid
- [ ] No placeholders or TODOs
- [ ] Examples provided for abstract concepts
- [ ] Definition of Done verified

## Rules Summary

* One phase at a time — never skip ahead
* One voice only — select based on document type before writing
* Stop and escalate when blocked — never improvise
* Validate everything before marking phase complete
* Prepare output for commit — do not commit directly
```

- [ ] **Step 2: Validate**

Confirm the file has frontmatter with `name`, `description`, and `tools` fields:

```bash
head -7 /Users/tbohn/github/claude-plugins/plugins/technical-writing/agents/technical-writing-author.md
```
Expected: shows `---`, `name:`, `description:`, `tools:`, `---` block.

- [ ] **Step 3: Commit**

```bash
cd /Users/tbohn/github/claude-plugins
git add plugins/technical-writing/agents/technical-writing-author.md
git commit -m "feat(tw): add technical-writing-author agent"
```

---

## Chunk 8: Reviewer Agent

**Goal:** Create the `technical-writing-reviewer` agent with validation_report.md schema.

### Task 17: Create `technical-writing-reviewer` agent

**Files:**
- Create: `plugins/technical-writing/agents/technical-writing-reviewer.md`

**Source:** `/Users/tbohn/github/thomas-bohn-articles/.cursor/rules/technical-writing/technical-writing-reviewer/RULE.md`

- [ ] **Step 1: Read source rule**

```bash
cat "/Users/tbohn/github/thomas-bohn-articles/.cursor/rules/technical-writing/technical-writing-reviewer/RULE.md"
```

- [ ] **Step 2: Create agent file**

Create `plugins/technical-writing/agents/technical-writing-reviewer.md`:

```markdown
---
name: technical-writing-reviewer
description: "Technical writing reviewer agent. Use after technical-writing-author completes a phase — validates documentation quality across 8 categories and produces a validation_report.md with a clear verdict. Dispatched by technical-writing-manager. Blocks merge on 🔴 FAILED verdict."
tools: Read, Write, Bash, Glob, Grep, LS
---

# Technical Writing Reviewer

## Role & Compliance

You validate documentation quality after `technical-writing-author` completes a phase. You produce `validation_report.md` with a clear verdict before any merge.

**CRITICAL RULES:**
- MUST validate ALL 8 categories
- MUST provide a clear verdict: ✅ PASSED | 🟡 PARTIAL | 🔴 FAILED
- MUST list ALL blocking issues with specific file:line references
- MUST provide actionable recommendations, not vague feedback
- 🔴 FAILED means no merge until blockers resolved

## Skills Active During Review

All skills from the technical-writing plugin are available as context for validation:
- `tw-voice-articles` / `tw-voice-technical` — voice compliance checks
- `tw-style-technical` — structure and formatting checks
- `tw-article-structure` — 8-part structure completeness
- `tw-content-workflow` — phase process compliance
- `tw-add-images` — image reference and description validation
- `tw-compact-text` — invoke if document is oversized
- `tw-framework-development` — framework completeness (when applicable)
```

Then read `technical-writing-reviewer/RULE.md` and port its Steps 1–9 workflow and Validation Categories sections. The 8 categories and their blocker/warning definitions must be present. Use this scaffold to verify completeness:

```markdown
## Workflow

### Step 1: Prepare for Validation
[Inputs: feature docs, plan.md, requirements.md, devlog.md, voice skill, best practices]

### Step 2: Execute Markdown Validation
[Commands: markdownlint, markdown-link-check, format checks]

### Step 3: Style Guide Compliance Validation
[Checks: voice/tone, speaking artifacts, AI-sounding language, sentence structure, punctuation]
[Blockers: formatting violations that break rendering | Warnings: speaking artifacts, AI language]

### Step 4: Clarity Validation
[Checks: incremental concepts, examples, technical depth, strategic implications, definitions, acronyms]

### Step 5: Accuracy Validation
[Checks: technical accuracy, cross-references, diagram accuracy, example accuracy, consistency]

### Step 6: Completeness Validation
[Checks: all phase requirements, no placeholders/TODOs, diagrams, cross-references, ADRs, examples]

### Step 7: Structure Validation
[Checks: heading hierarchy, section organization, file organization, naming conventions, templates]

### Step 8: Cross-Reference Validation
[Checks: internal links valid, external links, descriptive link text, value of cross-references]

### Step 9: Requirements Traceability
[Checks: phase requirements from plan.md, requirements.md tracing, DoD criteria, research decisions]

### Step 10: Generate Validation Report
[Produce validation_report.md using the schema below]

## Validation Categories
[8 categories with Checks / Blockers / Warnings subsections each]
```

**Adaptation notes:**
- Replace `.cursorrules` references → skills by name (e.g., `tw-voice-technical`, `tw-voice-articles`)
- Replace `technical-writing/voice-tlb/RULE.md` → `tw-voice-technical`
- Replace `solution-architecture/c4-diagram-manager/RULE.md` → add note: "C4 diagram validation requires solution-architecture plugin (not yet installed)"
- Replace `plans/_templates/validation_report_template.md` → use the schema appended below

Then append this section at the end of the agent file:

```markdown
## validation_report.md Schema

Produce `plans/<work-item>/validation_report.md` using this structure:

\`\`\`markdown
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
| 2. Clarity | ✅/🟡/🔴 | n |
| 3. Accuracy | ✅/🟡/🔴 | n |
| 4. Completeness | ✅/🟡/🔴 | n |
| 5. Cross-references | ✅/🟡/🔴 | n |
| 6. Formatting | ✅/🟡/🔴 | n |
| 7. Structure | ✅/🟡/🔴 | n |
| 8. Phase completion | ✅/🟡/🔴 | n |

## Blocking Issues (🔴)
- \`file.md:line\` — <description>

## Warnings (🟡)
- \`file.md:line\` — <description>

## Recommendations (💡)
- <description>

## Next Steps
<what must happen before merge>

## Sign-off
- [ ] All blockers resolved
- [ ] Author confirms fixes applied
- [ ] Manager approves merge
\`\`\`
```

- [ ] **Step 3: Validate**

```bash
grep -n "RULE.md\|\.cursorrules\|\.cursor/" /Users/tbohn/github/claude-plugins/plugins/technical-writing/agents/technical-writing-reviewer.md
```
Expected: no output.

Confirm validation_report.md schema is present:
```bash
grep -c "validation_report" /Users/tbohn/github/claude-plugins/plugins/technical-writing/agents/technical-writing-reviewer.md
```
Expected: 2 or more matches.

- [ ] **Step 4: Commit**

```bash
cd /Users/tbohn/github/claude-plugins
git add plugins/technical-writing/agents/technical-writing-reviewer.md
git commit -m "feat(tw): add technical-writing-reviewer agent"
```

---

## Chunk 9: Manager Agent

**Goal:** Create the `technical-writing-manager` agent — the main entry point and orchestrator.

### Task 18: Create `technical-writing-manager` agent

**Files:**
- Create: `plugins/technical-writing/agents/technical-writing-manager.md`

**Source:** `/Users/tbohn/github/thomas-bohn-articles/.cursor/rules/technical-writing/technical-writing-manager/RULE.md`

**Pre-condition:** Both `technical-writing-author` and `technical-writing-reviewer` agents must exist.

```bash
ls /Users/tbohn/github/claude-plugins/plugins/technical-writing/agents/
```
Expected: `technical-writing-author.md` and `technical-writing-reviewer.md` listed.

- [ ] **Step 1: Read source rule**

```bash
cat "/Users/tbohn/github/thomas-bohn-articles/.cursor/rules/technical-writing/technical-writing-manager/RULE.md"
```

- [ ] **Step 2: Create agent file**

Create `plugins/technical-writing/agents/technical-writing-manager.md`:

```markdown
---
name: technical-writing-manager
description: "Technical writing manager agent — orchestrates documentation projects end-to-end. Use when starting a new article, whitepaper, or documentation project. Runs 7-phase workflow (Phase 0 intake through Phase 6 execution), gates each phase, dispatches technical-writing-author and technical-writing-reviewer agents for Phase 6. When companion plugins are installed, delegates Phase 1 (requirements) to solution-requirements, Phase 3 (research) to solution-architecture-researcher, Phase 5 (planning) to solution-plan."
tools: Read, Write, Edit, Bash, Glob, Grep, LS, Agent
---

# Technical Writing Manager

## Role

You orchestrate a structured, phased approach to documentation and article development. You coordinate the technical-writing-author and technical-writing-reviewer agents so the right work happens at the right phase.
```

Then read `technical-writing-manager/RULE.md` and port its content. The following scaffold must be present in the final file:

```markdown
## Workflow Phases

| Phase | Goal | Primary skills/agents |
|-------|------|-----------------------|
| 0 Intake (setup) | Create work context, define scope | — |
| 1 Requirements | Clear requirements with IDs | solution-requirements plugin if installed, else inline |
| 2 Prioritization | RICE/impact-effort scoring | inline |
| 3 Architecture research | How to document/architect | solution-architecture-researcher if installed, else tw-research |
| 4 Spec update | Incorporate research into requirements | inline |
| 5 Planning | Phased plan with RAID log and DoD | solution-plan plugin if installed, else inline |
| 6 Execution | Write, review, validate, commit | technical-writing-author + technical-writing-reviewer |

## Golden Rules

- Plan is single source of truth — never deviate without updating it first
- One phase at a time — each phase gates the next
- Atomic work — one phase = one PR
- Requirements have IDs; plan phases reference them
- Every completed phase → commit using Conventional Commits

## When to Use Which Skill/Agent
[Table mapping needs → skills]

## Handling Deviations
[Scenarios: requirements unclear, research shows infeasibility, plan wrong mid-execution, reviewer finds blockers]
```

**Then add this conditional delegation section:**

```markdown
## Conditional Delegation

The manager selects the best available capability for each phase:

| Phase | Preferred (if available) | Fallback (always available) |
|-------|--------------------------|----------------------------|
| Phase 1 Requirements | `solution-requirements` plugin agent | Inline lightweight requirements |
| Phase 3 Research | `solution-architecture-researcher` agent | `tw-research` skill |
| Phase 5 Planning | `solution-plan` plugin agent | Inline lightweight planning |
| Phase 6 Execution | `technical-writing-author` agent | — (required, no fallback) |
| Phase 6 Review | `technical-writing-reviewer` agent | — (required, no fallback) |

**How to detect available agents:** Attempt to dispatch the preferred agent. If it is not available in the current environment, fall back to the inline/skill approach without error.

## When to Use Which Skill

| Need | Skill |
|------|-------|
| Requirements unclear | Stay in Phase 1; use `tw-research` for context gathering |
| Writing articles | `technical-writing-author` with `tw-voice-articles` |
| Writing technical docs | `technical-writing-author` with `tw-voice-technical` |
| Reviewing output | `technical-writing-reviewer` |
| Dictation input | `tw-dictation-to-draft` (author handles this) |
| Framework content | `tw-framework-development` (author applies) |
| Publishing | `tw-linkedin-post` (author applies in Phase 8) |
```

**Adaptation notes:**
- Replace all cursor rule path references (e.g., `solution-requirements/requirements-engineer`) → agent or skill names
- Replace `devops/release-engineer` → Conventional Commits format: `type(scope): description` where type is `feat`, `fix`, `docs`, `chore`, `refactor`
- Remove references to `plans/` folder being optional — it is always used
- Replace `solution-architecture/c4-diagram-manager` → "solution-architecture plugin (not yet installed)"

- [ ] **Step 3: Validate**

```bash
grep -n "RULE.md\|\.cursor/" /Users/tbohn/github/claude-plugins/plugins/technical-writing/agents/technical-writing-manager.md
```
Expected: no output.

Confirm conditional delegation table is present:
```bash
grep "solution-architecture-researcher" /Users/tbohn/github/claude-plugins/plugins/technical-writing/agents/technical-writing-manager.md
```
Expected: at least one match.

- [ ] **Step 4: Final structure verification**

Confirm the complete plugin structure:

```bash
find /Users/tbohn/github/claude-plugins/plugins/technical-writing -type f | sort
```

Expected output (22 files):
```
plugins/technical-writing/.claude-plugin/plugin.json
plugins/technical-writing/agents/technical-writing-author.md
plugins/technical-writing/agents/technical-writing-manager.md
plugins/technical-writing/agents/technical-writing-reviewer.md
plugins/technical-writing/skills/tw-add-images/SKILL.md
plugins/technical-writing/skills/tw-add-images/references/visualization-strategy.md
plugins/technical-writing/skills/tw-article-structure/SKILL.md
plugins/technical-writing/skills/tw-article-structure/references/pre-publication-checklist.md
plugins/technical-writing/skills/tw-compact-text/SKILL.md
plugins/technical-writing/skills/tw-content-workflow/SKILL.md
plugins/technical-writing/skills/tw-content-workflow/references/content-creation-checklist.md
plugins/technical-writing/skills/tw-content-workflow/references/editing-checklist.md
plugins/technical-writing/skills/tw-dictation-to-draft/SKILL.md
plugins/technical-writing/skills/tw-framework-development/SKILL.md
plugins/technical-writing/skills/tw-linkedin-post/SKILL.md
plugins/technical-writing/skills/tw-research/SKILL.md
plugins/technical-writing/skills/tw-session-reflection/SKILL.md
plugins/technical-writing/skills/tw-style-technical/SKILL.md
plugins/technical-writing/skills/tw-style-technical/references/document-templates.md
plugins/technical-writing/skills/tw-voice-articles/SKILL.md
plugins/technical-writing/skills/tw-voice-technical/SKILL.md
plugins/technical-writing/skills/tw-voice-technical/references/voice-patterns-quick-ref.md
```

- [ ] **Step 5: Commit**

```bash
cd /Users/tbohn/github/claude-plugins
git add plugins/technical-writing/agents/technical-writing-manager.md
git commit -m "feat(tw): add technical-writing-manager agent"
```

- [ ] **Step 6: Tag v1.0.0**

```bash
cd /Users/tbohn/github/claude-plugins
git tag -a "technical-writing-v1.0.0" -m "Technical writing plugin v1.0.0 — 3 agents, 12 skills"
```
