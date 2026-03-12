---
name: tw-add-images
description: Guide for adding images to technical documentation with hidden HTML comment descriptions for NotebookLM infographic generation. Use when adding visuals to articles, whitepapers, or architecture docs. Enforces mutual exclusivity, 5,000-character comment limit, and visualization strategy consistency.
---

# Technical Writing: Adding Images with Hidden Descriptions

## Role & Compliance

This skill guides the process of adding images to technical documentation with hidden HTML comment descriptions used by NotebookLM to generate infographics. Descriptions serve dual purposes: (1) hidden text blocks describing the image for accessibility and documentation maintenance, and (2) prompts for NotebookLM to generate the actual infographic.

**CRITICAL RULES:**
- MUST ensure images are mutually exclusive (no duplicate visualizations)
- MUST include comprehensive HTML comment descriptions for NotebookLM
- MUST place images immediately after contextual introduction text
- MUST follow project naming conventions for image files and paths
- MUST validate that descriptions include all required components (diagram type, layout, elements, visual connections, communication goal)

## Context

**Input:** Documentation content requiring visual representation
**Output:** Markdown image syntax with unified hidden HTML comment block (Image Description + Visual Strategy)
**Tool Integration:** NotebookLM uses descriptions to generate infographics
**Visualization Strategies:** Multiple strategies may exist — see `references/visualization-strategy.md`

## When to Add Images

### Strategic Placement Criteria

Add images when content would benefit from visual representation:

1. **Framework Introductions** — When introducing a new framework, model, or conceptual structure
2. **Complex Relationships** — When explaining relationships between multiple concepts, systems, or components (Venn diagrams, comparison diagrams)
3. **Process Flows** — When describing workflows, timelines, or sequential processes
4. **Architectural Diagrams** — When explaining system architecture, component relationships, or technical structures
5. **Value Propositions** — When demonstrating value to multiple stakeholders or showing benefits
6. **Strategic Choices** — When comparing options or showing decision frameworks

### Mutual Exclusivity Principle

**CRITICAL:** Images must be mutually exclusive — they should not repeat topics already visualized elsewhere in the document.

**Before adding an image:**
- Review existing images in the document to ensure no overlap
- Each image should address a unique aspect or perspective
- If a concept is already visualized, find a different angle or skip visualization
- Consider the document holistically — images should complement each other, not duplicate

## Image Format Structure

### Standard Format

```markdown
![Alt Text](path/to/image.png)

<!-- Image Description: [Detailed description for NotebookLM] Visual Strategy: [Style instructions if visualization strategy is defined] -->
```

### Format Rules

1. **Markdown Image Syntax** — Use standard markdown image syntax: `![Alt Text](path/to/image.png)`
   - Alt text should be descriptive and match the image's purpose
   - Path should follow project conventions: `images/article_name/image_name.png`

2. **Unified HTML Comment Block** — Immediately follow the image with a single unified comment block:
   - **Image Description first** — Describes what to visualize (content, layout, elements, communication goal)
   - **Visual Strategy second** — Describes how to visualize it (style, colors, aesthetic) — only if strategy is defined
   - Format: `<!-- Image Description: [description] Visual Strategy: [strategy instructions] -->`
   - If no visualization strategy: `<!-- Image Description: [description] -->`

3. **Placement** — Place images immediately after the paragraph or section that introduces the concept

### Visualization Strategy Detection

**BEFORE adding images, MUST:**

1. **Check Document Header** — Look for hidden HTML comment blocks in the document header:
   - `<!-- Visualization Strategy: ... -->` — Indicates which strategy the document uses
   - `<!-- Visual Strategy: ... -->` — Contains the style instructions to apply

2. **If Strategy Found:** Extract the Visual Strategy block content and include it in each image's unified comment block (after Image Description)

3. **If Strategy NOT Found:**
   - **ASK THE USER:** "What visualization style should be used for images in this document? (e.g., Simple Whiteboard Style)"
   - **DO NOT proceed** until the user specifies a visualization strategy
   - If user indicates no specific style needed, proceed without Visual Strategy block

4. **Multiple Strategies:** Different documents may use different visualization strategies. Check `references/visualization-strategy.md` for the Simple Whiteboard Style specifications. Always use the strategy specified in the document header.

## Description Structure for NotebookLM

### Character Limit

**CRITICAL:** Image descriptions MUST stay within character limits. **Hard cutoff: 5,000 characters for HTML comment blocks.**

- **Image Description:** Maximum ~3,500 characters (when Visual Strategy is included)
- **Visual Strategy:** Standard block (~1,200 characters)
- **Total Combined:** Maximum 5,000 characters — **HARD LIMIT**

**MANDATORY VALIDATION PROCESS:**
1. Count characters in the complete unified HTML comment block (including `<!--` and `-->` markers)
2. If count exceeds 5,000: Redraft Image Description to be more concise
3. Continue redrafting until total count falls below 5,000
4. Verify final count before finalizing the image addition

**Guidelines for staying within limits:**
- Focus on essential elements and relationships
- Use concise language; avoid redundant descriptions
- Prioritize layout, key elements, and communication goal over exhaustive detail
- Remove redundant details already covered in the Visual Strategy block

### Description Components

Include:

1. **Diagram Type** — Start with the type: "A 2×2 matrix diagram...", "A timeline diagram...", "A comparison diagram..."
2. **Layout and Organization** — How elements are arranged: "organized as three connected boxes", "flowing from left to right"
3. **Specific Elements** — All key elements, labels, and text; exact positioning (left, right, top, bottom, center)
4. **Visual Elements** — Arrows, connections, flow directions, grouping relationships, icons
5. **Communication Goal** — The key message or insight the diagram communicates

### Description Template

**Without Visualization Strategy:**
```
<!-- Image Description: A [diagram type] showing [main concept]. The diagram is organized as [layout description]. [Element 1] positioned [location] showing [content] with [visual details]. [Connections/relationships] show [what they communicate]. The overall visual communicates [communication goal]. -->
```

**With Visualization Strategy:**
```
<!-- Image Description: A [diagram type] showing [main concept]. The diagram is organized as [layout description]. [Element 1] positioned [location] showing [content] with [visual details]. [Connections/relationships] show [what they communicate]. The overall visual communicates [communication goal]. Visual Strategy: [Insert Visual Strategy block content from document header here] -->
```

**Note:** Image Description comes FIRST, Visual Strategy comes SECOND.

## Best Practices

### Description Quality
1. **Be Specific** — Include exact labels, text, and positioning information
2. **Be Complete** — Describe all major elements, not just highlights
3. **Be Clear** — Use precise language about layout, relationships, and visual elements
4. **Be Purposeful** — Explain what the diagram communicates and why it matters

### Image Naming Conventions
- Format: `[article_number]_[section_number]_[descriptor].png`
- Directory: `images/[article_name]/[image_name].png`

### Integration with Content
1. **Contextual Introduction** — Always introduce the concept in text before the image
2. **Referential Text** — After the image, continue with text that references or builds on the visual
3. **No Orphaned Images** — Every image must have clear textual context before and after

### Visual Consistency
When a visualization strategy is specified, **MUST** ensure Image Descriptions comply with that strategy's consistency standards.

**For Simple Whiteboard Visual Style:**
- Reference `references/visualization-strategy.md` for complete consistency standards
- Key areas: layout patterns, container types, arrow styles, color compliance, typography hierarchy, icon usage, spacing, element count limits

## Checklist

Before finalizing an image addition:

- [ ] **Visualization Strategy Check:** Checked document header for visualization strategy blocks
- [ ] **Strategy Confirmation:** If no strategy found, asked user what visualization style to use (or confirmed none needed)
- [ ] Image placement follows strategic placement criteria
- [ ] Image is mutually exclusive (doesn't duplicate existing visualizations)
- [ ] Markdown image syntax is correct with descriptive alt text
- [ ] Unified HTML comment block immediately follows the image
- [ ] **Block Structure:** Image Description FIRST, Visual Strategy SECOND (if strategy is defined)
- [ ] **Character Limit:** Total combined (Image Description + Visual Strategy) stays within 5,000 characters — **HARD LIMIT**
- [ ] **Character Count Validation:** Counted characters in complete unified HTML comment block
- [ ] **Redrafting if Over Limit:** If initial draft exceeded 5,000 characters, redrafted to be more concise
- [ ] Image Description includes diagram type, layout, elements, visual connections, and communication goal
- [ ] Unified block is comprehensive enough for NotebookLM to generate the infographic
- [ ] Image path follows naming conventions and directory structure
- [ ] Image has contextual introduction in the text before it
- [ ] Text continues after the image to build on the visual concept
- [ ] **Visual Consistency:** If strategy specified, verified compliance with `references/visualization-strategy.md`

## Rules Summary

* Always check document header for visualization strategy before adding images
* If no strategy found, ASK USER what style to use before proceeding
* MANDATORY: Count characters in unified HTML comment block; redraft if over 5,000 (HARD LIMIT)
* Ensure images are mutually exclusive (no duplicate visualizations)
* Create unified HTML comment blocks: Image Description FIRST, Visual Strategy SECOND (if strategy defined)
* Place images immediately after contextual introduction text
* Follow project naming conventions for image files and paths
* Validate Image Description includes all required components
* Apply Visual Strategy consistently across all images in a document when strategy is defined
* Reference `references/visualization-strategy.md` for complete consistency standards
