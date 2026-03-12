---
name: tw-research
description: Lightweight content research for technical writing. Use before writing a new article or document when the solution-architecture plugin is not installed. Covers topic analysis, source gathering, article landscape review, and repository pattern identification. Produces a research.md file for Phase 4 spec update handoff. When solution-architecture-researcher agent is available, the technical-writing-manager delegates to it instead of this skill.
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
