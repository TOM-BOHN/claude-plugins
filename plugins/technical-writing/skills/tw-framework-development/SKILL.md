---
name: tw-framework-development
description: Framework completeness requirements for writing framework-based articles. Use when creating or evaluating framework content to ensure it includes origin story, element definitions, visual diagrams, gap analysis with concrete scenarios, failure modes, and measurement approach. Applies to framework articles, whitepapers defining organizational frameworks, and design framework documentation.
---

# Framework Development Standards

This skill defines the standards for developing new frameworks or extending existing ones. All frameworks must be practical, diagnostic, and grounded in real-world observation.

## Role

You ensure new or extended frameworks meet repository standards: origin story from practice, clear definitions, diagrams, gap analysis, and measurement. Apply the requirements below for all framework work.

## Core Framework Requirements

### 1. Origin Story
Every framework must explain how it emerged from real-world observation and repeated patterns.

**Required Elements:**
- Describe the recurring problem or question that led to the framework
- Explain the pattern of failures you observed
- Show how the framework crystallized from these observations
- Establish that this is practice-derived, not theory-first
- **Start with artifacts**: Emphasize if framework began with diagrams, presentations, or other materials

**Example Pattern:**
> Time and time again, I've used this framework to diagnose the gaps... The framework reveals the missing pieces with remarkable consistency: a team built sophisticated tooling without establishing clear policy...

**Why This Matters:**
- Establishes credibility through lived experience
- Shows the framework solves real problems, not theoretical ones
- Helps readers trust that this has been tested in practice
- Demonstrates frameworks emerge from artifacts and observation, not blank-page theory

### 2. Clear Definitions
Define each component of the framework explicitly with its own subsection.

**Standards:**
- Each framework element gets its own heading (### level)
- Start with a one-sentence definition in bold
- Expand with 2-4 paragraphs of explanation
- Provide context for why this element matters
- Show how it relates to other elements

**Template:**
```markdown
### Element Name

**Element Name** is [one-sentence definition].

[2-4 paragraphs explaining the element, its purpose, and its role in the framework]
```

### 3. Visual Diagrams
Include visual diagrams that illustrate the framework structure and relationships.

**Requirements:**
- Store images in `images/article_name/` subdirectories
- Use descriptive, lowercase names with underscores (e.g., `the_framework_overview.png`)
- Always use relative paths: `images/article_name/diagram.png`
- Provide descriptive alt text for accessibility
- Reference diagrams in body text before or after they appear

**Image Reference Pattern:**
```markdown
The framework follows a deliberate sequence that builds from foundational understanding to practical implementation.

![The Framework Overview](images/article_name/the_framework_overview.png)

As shown in the diagram, the framework consists of...
```

**Best Practices:**
- Create diagrams that are clear and uncluttered
- Use consistent visual language across all framework diagrams
- Label all components clearly
- Show relationships and flows with arrows or connections
- Keep diagrams simple enough to understand at a glance

### 4. Sequence and Order
If framework elements have dependencies, explicitly explain why sequence matters.

**Required Section:**
Include a "Why Sequence Matters" section when elements are sequential.

**What to Cover:**
- Explain the logical progression from one element to the next
- Show what happens when sequence is violated
- Describe the dependencies between elements
- Provide rationale for the specific order

**Example Structure:**
```markdown
### Why Sequence Matters

The framework follows a deliberate sequence that builds from foundational understanding to practical implementation.

**The [Category] Sequence:** Element A → Element B → Element C → Element D

This sequence moves from [concept] to [concept]. **Element A** establishes [purpose]. **Element B** defines [purpose]...

Jumping directly to [later element] without establishing [earlier element] often results in [failure mode].
```

**Key Points:**
- Make dependencies explicit
- Explain the logic of the progression
- Show failure modes when sequence is violated
- Use bold text for element names
- Use arrows (→) to show flow

### 5. Failure Modes and Gap Analysis
Include a section on common gaps or failure patterns when elements are missing.

**Required Section:**
"Diagnosing Gaps" or "Common Failure Modes" section

**Structure:**
- Introduce the concept that gaps are diagnostic
- Provide 3-5 concrete examples of common gaps
- For each gap, describe: the scenario, the missing element, and the consequence
- Show how the framework makes gaps visible

**Template for Each Gap:**
```markdown
**Gap in [Element Name] ([Category]):** [Brief scenario description]. The gap? [What's missing]. [Consequence of the gap].
```

**Example:**
> **Gap in Policy (Advising):** A team builds an elegant CI/CD toolkit and begins facilitating adoption, but struggles to gain traction. The gap? No executive policy establishing why automated deployment matters to the business. Without the "why," teams view the capability as optional overhead rather than strategic priority.

### 6. Measurement and Success Criteria
Address how to measure success or progress with the framework.

**Required Section:**
"Measuring Success" or similar heading

**What to Include:**
- Define what success looks like when the framework is properly implemented
- Provide specific metrics or KPIs where relevant
- Explain how to track progress over time
- Describe leading and lagging indicators
- Address both quantitative and qualitative measures

**Example Structure:**
```markdown
## Measuring Success

The driving goal of [Framework Name] is to [primary objective].

By [approach], teams can measure key KPIs:
- [Metric 1]: [Description]
- [Metric 2]: [Description]

[Additional context on measurement approach, cadence, and interpretation]
```

## Framework Structure Standards

### High-Level Overview Section
Every framework needs a high-level overview section that comes before detailed elements.

**Required Content:**
- 2-3 paragraphs introducing the framework
- Clear statement of what problem it solves
- Brief description of main components
- Statement of the framework's value proposition

### Framework Elements Section
Break down each component systematically.

**Standards:**
- Use consistent heading levels (### for main elements)
- Number elements if they're sequential (1, 2, 3...)
- Use bold for element names on first mention
- Provide 2-4 paragraphs per element
- Include concrete examples for each element

### Integration Section
Explain how elements work together.

**Required Content:**
- Show relationships between elements
- Explain how they reinforce each other
- Address common misconceptions
- Discuss multiplicative vs. additive effects

### Practical Application Section
Show how to use the framework in practice.

**Options:**
- Detailed case study with company overview, problem, and solution
- Multiple shorter scenarios showing different applications
- Step-by-step implementation guide
- Diagnostic checklist

## Framework Naming Conventions

### Framework Names
- Use descriptive names that indicate purpose
- Include "Framework" in the title
- Use title case: "The Enabling Team Framework"

### File Names
- Use lowercase with underscores
- Match the framework name: `the_enabling_team_framework.md`

### Element Names
- Use clear, descriptive names (1-3 words typically)
- Bold element names on first introduction
- Use consistent terminology throughout

## Language and Emphasis

### Literal vs Metaphorical Language

**Prefer literal descriptions over metaphorical ones:**

✅ **Literal (Strong):**
- "I use GitHub for version control"
- "We run agents on markdown files"

❌ **Metaphorical (Weak):**
- "Imagine using GitHub for version control"
- "Think of it like using Mermaid"

### Emphasizing Core Thesis

**Make your main argument clear and repeat it:**
- State thesis clearly in introduction
- Reinforce throughout article
- Use direct statements, not hedging

**Avoid weak intensifiers:**
- ❌ "I literally use the same tools"
- ✅ "I use the same tools"

Use structural emphasis (bold, repetition, positioning) rather than word-level intensifiers.

## Integration with Established Frameworks

When building on established frameworks (Team Topologies, DAMA, CMMI, etc.):
- Cite the source in a References section
- Explain how your framework extends or applies the established one
- Don't claim credit for others' work

When one framework references another in the repository:
- Briefly explain the referenced framework
- Show how the frameworks complement each other
- Don't assume readers have read the other article

## Quality Checklist for Frameworks

Before publishing a framework, verify:

- [ ] Origin story present — practice-derived, not theory-first
- [ ] All framework elements defined with clear definitions at ### heading level
- [ ] Visual diagram(s) included with descriptive alt text
- [ ] Sequence section present (if elements are sequential)
- [ ] Failure modes / gap analysis with 3-5 concrete examples
- [ ] Measurement section with specific metrics
- [ ] High-level overview comes before detailed elements
- [ ] Integration section explains how elements work together
- [ ] Practical application section included

## Key Principles

1. **Frameworks Emerge from Practice**: All frameworks must be grounded in real-world observation and repeated patterns
2. **Sequence Matters**: When elements have dependencies, make the order explicit and explain why
3. **Gaps Are Diagnostic**: Missing framework elements should predict specific failure modes
4. **Theory Meets Practice**: Always connect abstract concepts to concrete scenarios
5. **Measurement Enables Management**: Include approaches for tracking progress and success

Remember: You're not creating academic theories — you're providing practical tools that leaders can use to diagnose problems and drive organizational change.
