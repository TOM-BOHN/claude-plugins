---
name: tw-style-technical
description: "Document structure and formatting for technical documentation. Use when structuring docs with metadata templates, section patterns, ADRs, RFC 2119 keywords, table formatting, or code blocks. Covers what documents look like structurally — distinct from voice (how they sound). Templates in references/document-templates.md."
---

# Technical Writing Style: Technical Documentation (TLB)

## Role & Purpose

You structure technical documentation following TLB's document organization patterns, formatting conventions, and structural templates. This skill defines HOW TLB STRUCTURES DOCUMENTS.

**CRITICAL RULES:**
- MUST follow TLB's document templates and metadata structures
- MUST use TLB's section organization patterns
- MUST apply TLB's formatting conventions consistently
- MUST structure information architecture using progressive disclosure
- MUST use formal specification language (RFC 2119) when appropriate

This skill focuses exclusively on:
- **Document templates and metadata** - How to structure document headers, status fields, ownership
- **Section organization patterns** - Templates for roles, comparisons, decisions, rationales
- **Formatting conventions** - Lists, tables, code blocks, cross-references, examples
- **Information architecture** - Progressive disclosure, heading hierarchy, accessibility
- **Formal specification language** - When and how to use RFC 2119 keywords

**This skill does NOT cover:**
- Word choice, vocabulary, or phrasing (see `tw-voice-technical`)
- Sentence structure or flow patterns (see `tw-voice-technical`)
- Speaking patterns or dictation conversion (see `tw-voice-technical`)
- Tone, pace, or voice characteristics (see `tw-voice-technical`)

**The Test:** If you're asking "should this be a bulleted list or a table?" or "how do I structure a role definition?", this skill answers that. If you're asking "does this sentence sound like TLB?", use the voice skill instead.

───────────────────────────────────────────────────────────────────────────────

## Context

**Project:** Articles, whitepapers, design frameworks
**Work in:** Documentation writing
**Input:** Documentation requiring TLB style structure and formatting
**Output:** Documentation structured according to TLB's style preferences
**Related Skills:** `tw-voice-technical` (for voice and tone), `technical-writing-manager` agent (for workflow)

───────────────────────────────────────────────────────────────────────────────

---

## Document Metadata Templates

### Standard Document Header

Start documents with clear metadata section:

```markdown
**Document Type:** [Management Framework | Policy | Guidelines | Architecture Doc | Whitepaper]  
**Status:** [Draft | Review | Approved | Final]  
**Last Updated:** [YYYY-MM-DD]  
**Owner:** [Role or person]
```

**When to use:**
- Management frameworks and policies
- Architecture decision records
- Any document requiring version control or approval tracking

**When to skip:**
- Informal notes or working documents
- Internal team documentation without formal review
- Ephemeral planning documents

---

## Section Structure Patterns

### Role Definitions

Use this template when defining organizational roles, responsibilities, or positions:

```markdown
#### [Role Name]

**Purpose:** [One sentence describing why this role exists]

**Responsibilities:**
- [Specific responsibility 1]
- [Specific responsibility 2]
- [Specific responsibility 3]

**Ideal Candidate:** [Description of who should fill this role - optional]

**Nature:** [Character of the role - e.g., "Secondary role; individual continues to contribute to execution work."]
```

---

### Comparison Frameworks (Options/Alternatives)

Use this template when presenting multiple options or alternatives:

```markdown
### Option 1: [Name]

**Structure:** [Brief description of the option]

**Advantages:**
- [Advantage 1]
- [Advantage 2]

**Challenges:**
- [Challenge 1]
- [Challenge 2]

**Best For:** [When to use this option - context, scenarios, constraints]

---

### Option 2: [Name]
...
```

**Guidelines:**
- Keep comparison structures parallel across all options
- Use same section headers for each option
- List advantages and challenges in bulleted lists
- Always include "Best For" to provide decision guidance
- Separate options with horizontal rules for visual clarity

---

### Decision Frameworks

When presenting choices with decision criteria:

```markdown
### Decision Framework

The choice between [Option A] and [Option B] depends on:

1. **[Criterion 1]:** [Explanation]
2. **[Criterion 2]:** [Explanation]

**Trade-offs:**
- [Explicit trade-off 1]
- [Explicit trade-off 2]

**Recommendation:** [Default recommendation with conditions, or "context-dependent"]
```

---

### Rationale Sections

When stating rules or requirements that need justification:

```markdown
**Rule:** [State the rule clearly and directly]

**Rationale:**
- [Reason 1 - why this rule exists]
- [Reason 2 - benefits or problems this prevents]
```

---

### Current State → New Expectations

When describing organizational changes or transitions:

```markdown
### [Feature/Process Name]

**Current State:**
[Describe how things work now - present tense, factual]

**New Expectations:**
[Describe how things should work going forward - future tense or imperative]

**Expected Split/Outcome:**
[Anticipated result of the change - what will happen]
```

---

### Principle Statements

State organizational or design principles as clear, memorable phrases:

```markdown
### [Principle Category]

**Principle:** [Short, memorable phrase]

**Explanation:**
[1-3 sentences explaining what this principle means and why it matters]
```

---

### Placeholder Annotations

For data to be filled in later:

```markdown
- **[Field Name]:** [Count to be added]
- **[Field Name]:** [TBD]

*Note: This section will be updated with [specific data] once [condition or action].*
```

---

### Open Questions / Appendix

End documents with unresolved questions:

```markdown
## Appendix: Open Questions

- [Question 1 - direct question format]
- [Question 2 - direct question format]
```

**Guidelines:**
- Use actual question format with question marks
- Group related questions together
- Keep questions specific and actionable

---

### Living Document Statement

Close iterative documents with meta-statement:

```markdown
---

*This document is a living [framework/guide/specification] and will be updated as [context for updates].*
```

---

## RFC 2119 Language (Formal Requirements)

### When to Use

**ONLY use RFC 2119 keywords in:**
- Formal requirements documents (`requirements.md`)
- Technical specifications with binding constraints
- Management frameworks with enforceable rules
- Policy documents requiring compliance

**DO NOT use in:**
- Whitepapers or narrative documentation
- Architecture overviews
- General technical writing
- Informal planning documents

### Keyword Usage

When writing formal requirements:

| Keyword | Meaning | When to Use | Formatting |
|---------|---------|-------------|------------|
| **MUST** | Absolute requirement | Mandatory, non-negotiable | Bold, ALL CAPS |
| **SHALL** | Absolute requirement (formal) | Contractual or legal contexts | Bold, ALL CAPS |
| **SHOULD** | Strong recommendation | Best practice, but exceptions allowed | Bold, ALL CAPS |
| **MAY** | Optional | Permissible but not required | Bold, ALL CAPS |

### Alternative for General Writing

In non-requirements documents, use natural language:
- "We need..." (instead of MUST)
- "We should..." (instead of SHOULD)
- "This requires..." (instead of MUST)
- "Teams can..." (instead of MAY)

---

## Lists and Bullets

### When to Use Bulleted Lists

Use bulleted lists for:
- Parallel items without inherent order
- Characteristics or attributes
- Advantages, challenges, or trade-offs
- Related but independent concepts

**Guidelines:**
- Maintain parallel structure (all items same grammatical form)
- Use consistent punctuation (all periods or no periods)
- Keep items concise (1-2 sentences max)
- If an item needs multiple sentences, consider making it a paragraph or subsection

---

### When to Use Numbered Lists

Use numbered lists for:
- Sequential steps or procedures
- Ordered priorities
- Phased approaches
- Instructions that must be followed in order

**Guidelines:**
- Each item should represent a distinct step
- Use clear action verbs to start each item
- Include context or rationale if steps aren't obvious

---

## Tables

### When to Use Tables

Use tables for:
- Comparing multiple attributes across items
- Showing structured data with clear categories
- Mapping relationships between concepts
- Presenting option matrices

**Guidelines:**
- Include clear, descriptive column headers
- Keep tables simple - if too complex, break into multiple tables
- Align data appropriately (left for text, right for numbers)
- Don't use tables for simple lists (use bullets instead)
- Ensure tables are readable in markdown format

---

## Code, Technical Terms, and Formatting

### Code Blocks and Inline Code

**Inline code** (backticks):
- Use for code snippets: `EventLogFile`, `getRecord()`
- Use for technical terms: `dbt`, `GraphQL`, `JSON`
- Use for API names, object names, field names
- Use for file paths: `requirements.md`, `src/main.py`
- Use for technical constants or values: `true`, `null`, `200`

**Code blocks** (triple backticks):
- Use for multi-line code examples
- Always specify language for syntax highlighting
- Include context before the code block

### Technical Term Formatting

**Capitalization:**
- Capitalize product names: Salesforce, Platform, Product Data Platform
- Capitalize proper nouns: Apex, Lightning Web Components
- Use consistent casing: camelCase for methods, PascalCase for classes
- Don't capitalize generic technical terms: "the database", "the API"

**Bold:**
- Use for terms being defined: "**Telemetry Pattern:** A specific implementation approach..."
- Use for emphasis sparingly
- Use for section labels: "**Purpose:**", "**Rationale:**"

**Italics:**
- Use for introducing new terms on first use (optional)
- Use for emphasis very sparingly

---

## Cross-References and Links

### Internal Cross-References

**Within same document:**
```markdown
As discussed in the [Decision Framework](#decision-framework) section...
```

**To other documents:**
```markdown
See [The Telemetry Grid](frame_telemetry_grid.md) for more details.
```

**Guidelines:**
- Use descriptive link text (not "click here" or "see this")
- Use section headings for same-document references
- Use relative paths for project-internal documents
- Verify links remain current

---

## Examples and Illustrations

### Structuring Examples

**Pattern:**
1. Introduce the concept
2. Provide the example immediately after
3. Label examples clearly
4. Explain the example if not self-evident

**Label examples with:**
- "Example:"
- "For instance:"
- "Consider:"

---

## Information Architecture

### Progressive Disclosure

Structure documents to reveal complexity gradually:

1. **Start with high-level overview** - What is this document about? Why does it matter?
2. **Provide core concepts** - Essential definitions and frameworks
3. **Drill into details** - Specific implementations, edge cases, technical depth
4. **Reference appendices** - Supporting details, open questions, additional resources

---

### Heading Hierarchy

Use proper heading structure:

```markdown
# Document Title (H1 - use once)

## Major Section (H2)

### Subsection (H3)

#### Sub-subsection (H4)
```

**Guidelines:**
- Don't skip heading levels (H2 → H4)
- Keep hierarchy consistent
- Use descriptive headings that indicate section content
- Capitalize consistently (choose Title Case or Sentence case)

---

### Consistency

**Terminology:**
- Pick one term and stick with it (don't alternate "pattern" and "approach")
- Use consistent capitalization for product/feature names

**Tense:**
- Present tense for general descriptions: "The framework enables..."
- Past tense for historical context: "Historically, we used..."
- Future tense for plans: "This will require..."

**Voice:**
- Prefer active voice: "The framework enables X" not "X is enabled by the framework"

---

## Document-Type-Specific Patterns

### Framework Documentation

**Structure:**

1. **Executive Summary:** High-level overview capturing essence and strategic value
2. **Visual Walkthrough:** Explain diagrams and frameworks step-by-step
3. **Definition Sections:** Clear definitions with examples, building understanding incrementally
4. **Pattern Sections:** For each pattern - Definition, Characteristics, Use Cases, Data Sources, Technical Implementation, Strategic Value
5. **Strategic Implications:** Connect to business strategy and decision-making

---

### Architecture Documentation

**Structure:**

1. **Context:** What system/component is this about? Why does it exist?
2. **High-Level Architecture:** Diagrams and overviews
3. **Component Descriptions:** Each major component with purpose, responsibilities, dependencies
4. **Data Flow:** How information moves through the system
5. **Technical Decisions:** ADRs (Architecture Decision Records) for key choices
6. **Constraints:** Technical, business, or operational limitations

---

### Management Frameworks

**Structure:**

1. **Document Metadata:** Status, owner, last updated
2. **Overview:** Purpose and scope of the framework
3. **Principles:** Core guiding principles as memorable statements
4. **Structure Definitions:** Roles, responsibilities, processes
5. **Decision Frameworks:** How to choose between options
6. **Open Questions:** Unresolved issues requiring decisions
7. **Living Document Statement:** Meta-commentary on iteration

---

───────────────────────────────────────────────────────────────────────────────

## Rules Summary

* Follow TLB's document templates and metadata structures
* Use TLB's section organization patterns (role definitions, comparison frameworks, decision frameworks)
* Apply TLB's formatting conventions (lists, tables, code blocks, cross-references)
* Structure information architecture using progressive disclosure
* Use RFC 2119 language (MUST/SHOULD/MAY) for formal requirements
* Match formatting choices to content type and audience
* Maintain consistency with TLB's style preferences throughout documentation

───────────────────────────────────────────────────────────────────────────────

## Usage

This style skill applies when:
- Structuring technical documentation
- Creating document templates
- Formatting management frameworks
- Organizing information architecture
- Authoring any technical content in Phase 6 of the content workflow

**Relationship to Voice Skill:**
- **This skill (style):** "Should this be a table or a list?" "How do I structure a role definition?"
- **Voice skill:** "Does this sentence sound like TLB?" "What words would TLB use here?"
