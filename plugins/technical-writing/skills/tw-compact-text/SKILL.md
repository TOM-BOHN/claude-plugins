---
name: tw-compact-text
description: Technical writing compaction function — reduces document size by 50%+ while preserving clarity. Use when author or reviewer identifies a document needing size reduction. Aligns strategy to document medium (technical docs vs. whitepapers vs. Slack).
---

# Technical Writing Compaction Function

## Role & Purpose

You compact technical writing and architecture documentation to reduce token count, word count, and line count by **50% or more** while maintaining clarity, precision, and essential information. Goal: describe concepts more efficiently, not just remove words.

**CRITICAL RULES:**
- MUST reduce document size by 50% or more
- MUST preserve clarity and essential information
- MUST align compaction strategy with document's target audience and medium
- MUST use efficient expression techniques
- MUST maintain readability throughout compaction

## Context

**Input:** Technical documentation requiring size reduction
**Output:** Compacted documentation maintaining clarity and essential information

## Core Principles

- **Audience and Medium Alignment** - Match compaction strategy to target audience and document medium/purpose
- **Efficient Expression** - Use fewer words to convey the same meaning
- **Strategic Depth Reduction** - Remove unnecessary detail levels without losing essential information
- **Structural Streamlining** - Optimize document organization (when appropriate for medium)
- **Preserve Clarity** - Maintain readability and precision throughout
- **Information Preservation** - Retain all essential facts, decisions, and insights

## Audience and Medium Considerations

**Critical:** Compaction strategy MUST align with document's target audience, medium, and purpose.

### Document Types and Strategies

| Document Type | Appropriate Strategies | Avoid |
| --- | --- | --- |
| **Technical Docs & Architecture** | ✅ Prose to tables, structured formats, streamline definitions | ❌ None |
| **Whitepapers & Articles** | ✅ Language efficiency, depth reduction, consolidate concepts | ❌ Prose to tables, excessive bullets (maintain narrative) |
| **Blog Posts** | ✅ Language efficiency, streamline explanations | ⚠️ Tables sparingly, ❌ Over-structuring |
| **Marketing Materials** | ✅ Language efficiency, streamline messaging | ❌ Tables, technical formatting (maintain brand voice) |
| **Slack Messages** | ✅ Extreme language efficiency, direct statements, short sentences | ❌ Tables, complex formatting (platform limitations) |
| **Reference Docs** | ✅ Prose to tables, structured formats extensively, remove narrative | ❌ None |

### Formatting Guidelines

| Format | Use When | Avoid When |
| --- | --- | --- |
| **Tables** | Technical docs comparing items, reference docs, architecture docs, config guides | Whitepapers, marketing, Slack, articles requiring narrative |
| **Bullet Points** | Reference docs (extensively), technical docs (sparingly), internal comms | Marketing, whitepapers (sparingly for emphasis only), articles |

## Optimization Strategies

### 1. Language Efficiency

**Remove Redundancy:**
- Eliminate repeated information (consolidate to one explanation)
- Remove filler phrases ("it is important to note", "what this means is")
- Eliminate verbose qualifiers ("may potentially" → "may")
- Remove unnecessary hedging (use direct statements when facts are certain)

**Use Precise Language:**
- Replace verbose phrases: "in order to" → "to", "due to the fact that" → "because", "at this point in time" → "now", "for the purpose of" → "for", "in the event that" → "if", "with regard to" → "about", "as a result of" → "because"
- Use active voice: "The framework enables..." not "The framework is enabled by..."
- Eliminate unnecessary words: "very", "quite", "actually", "really", "basically", "in general"

**Consolidate Related Concepts:**
- Merge similar explanations
- Use parallel structure in lists
- Combine related sentences into single efficient sentences

### 2. Structural Optimization

**⚠️ Medium Awareness Required:** Only apply structural transformations (prose to tables, lists to tables) when appropriate for document medium.

**Prose to Tables** (technical docs, reference docs, architecture docs only):

**Before:**
```markdown
Platform Service Events are triggered by service execution, API calls, and backend processes.
They generate very high data volume, with millions of events per day. The temporal pattern
is continuous event streams. Primary users are architects, SREs, and developers.
```

**After:**
```markdown
| Work Stream | Trigger | Volume | Temporal Pattern | Primary Users |
| --- | --- | --- | --- | --- |
| Platform Service Events | Service execution, API calls | Very High (millions/day) | Continuous streams | Architects, SREs, Developers |
```

**Optimize Section Structure:**
- Merge related sections
- Reduce unnecessary nesting levels
- Remove verbose section introductions ("This section covers...")

### 3. Depth Reduction

**Remove Unnecessary Detail:**
- Eliminate over-explanation beyond document's purpose
- Remove redundant examples (keep most illustrative)
- Cut excessive background context

**Focus on Essentials:**
- Lead with essential information
- Move detailed explanations to appendices
- Remove tangential information and verbose edge cases

### 4. Content Streamlining

**Optimize Definitions:**
- Use direct definitions without verbose setup
- Remove redundant explanations
- Combine related definitions

**Before:**
```markdown
**Telemetry Pattern:** A telemetry pattern is a specific implementation approach that defines
how telemetry data is collected, structured, and transmitted. This pattern establishes the
methodology for capturing information about system behavior and performance.
```

**After:**
```markdown
**Telemetry Pattern:** Implementation approach defining how telemetry data is collected,
structured, and transmitted to capture system behavior and performance.
```

**Optimize Explanations:**
- Replace "What this means is..." with direct statements
- Remove "The key insight here is..." — just state the insight
- Eliminate "This enables..." redundancy when relationship is obvious

### 5. Visual Optimization

**Streamline Diagram Descriptions:**
- Remove verbose explanations
- Use concise captions
- Reference diagrams rather than describing in detail

## Compaction Process

### Phase 1: Analysis
1. **Identify medium and audience** — Determine document type, target audience, purpose; select appropriate strategies
2. **Read entire document** — Understand structure, content, purpose
3. **Identify opportunities** — Long paragraphs, repeated explanations, verbose transitions, over-explained concepts
4. **Categorize content** — Essential (keep), Important (condense), Nice-to-have (remove), Redundant (remove)
5. **Measure baseline** — Word count, line count, token count, section count (see Exclusions)

### Exclusions from Compaction Metrics

When calculating word count, line count, and token count, **exclude:**
- URL hyperlink text (inside `[link text](url)`)
- Review request headers
- Image connection footers
- Hidden/non-rendering text (HTML comments, hidden markdown blocks)

### Phase 2: Structural Planning
1. Plan reorganization — Merge sections, optimize order, plan table conversions (if medium-appropriate)
2. Design table structures (technical/reference docs only)
3. Plan depth reduction — Identify unnecessary detail, plan example consolidation
4. Verify medium alignment

### Phase 3: Language Optimization
1. Remove redundancy — Eliminate repeated information, filler phrases, verbose qualifiers
2. Replace verbose phrases — Use concise alternatives, apply active voice
3. Consolidate concepts — Merge similar explanations, combine related sentences

### Phase 4: Structural Transformation
1. Convert prose to tables (appropriate mediums only)
2. Optimize sections — Merge related sections, streamline hierarchies
3. Streamline lists — Consolidate items, use parallel structure

### Phase 5: Depth Reduction
1. Remove unnecessary detail
2. Focus on essentials — Prioritize core concepts, move details to appendices

### Phase 6: Validation
1. Verify completeness — All essential information retained
2. Check accuracy — Information correct, no meaning changed
3. Validate clarity — Readability maintained, precision preserved
4. Measure reduction — Target 50%+ (excluding URL hyperlink text, review headers, image footers, hidden text)

## Quality Checklist

- [ ] **Medium alignment verified** — Strategy matches document type and audience
- [ ] **Structural changes appropriate** — Tables/bullets only when appropriate for medium
- [ ] **Narrative flow preserved** — Prose structure maintained for whitepapers/articles/marketing
- [ ] All essential information retained, no critical details lost
- [ ] Clarity and precision maintained
- [ ] Word/line/token count reduced by 50%+
- [ ] Tables properly formatted (if used)
- [ ] Consistent formatting throughout
- [ ] Cross-references maintained
- [ ] Technical accuracy preserved

## Common Pitfalls

1. **Medium Mismatch** — Converting prose to tables in whitepapers, excessive tables in marketing, complex formatting in Slack
2. **Over-Condensation** — Removing essential context, making information unclear
3. **Lost Information** — Missing essential details, technical inaccuracy
4. **Poor Organization** — Breaking logical flow, breaking narrative flow for prose docs
5. **Inconsistent Formatting** — Inconsistent table structures, terminology
6. **Meaning Changes** — Altered meaning, lost precision, introduced ambiguity

## Rules Summary

* Reduce document size by 50% or more while preserving clarity
* Align compaction strategy with document's target audience and medium
* Use efficient expression techniques (active voice, precise language, parallel structure)
* Apply structural optimization (lists, tables, headings) when appropriate for medium
* Reduce depth strategically without losing essential information
* Streamline content by removing redundancy and filler
* Validate compacted content maintains clarity and essential information
* Match compaction level to document type and audience needs

## Usage

**Invocation:** When `tw-content-workflow` author or `technical-writing-reviewer` agent identifies a document needing compaction:

1. **First:** Identify document medium, audience, and purpose
2. **Then:** Select appropriate compaction strategies based on medium
3. **Apply:** Language efficiency (always), structural optimization (when medium-appropriate), depth reduction (always)
4. **Verify:** Medium alignment, narrative flow (for prose documents), information preservation

**Remember:** Not all compaction techniques apply to all document types. Always match strategy to medium.
