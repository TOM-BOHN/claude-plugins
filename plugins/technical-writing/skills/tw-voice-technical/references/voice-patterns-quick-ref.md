# Voice Patterns Quick Reference (TLB Technical)

Quick-reference tables for tw-voice-technical. Use during writing for fast lookup without re-reading the full skill.

## Voice and Tone

| Principle | Description |
| --- | --- |
| **Authoritative but Approachable** | Expert explaining complex concepts clearly. Confident, knowledgeable tone without condescension or excessive academic formality. |
| **Conversational Flow** | Natural flow like a thoughtful expert explaining concepts. Avoid overly formal or stilted language. |
| **Direct and Clear** | Get to the point. Explain directly without unnecessary preamble. Use clear, precise language. |

## Writing Principles

| Principle | Description |
| --- | --- |
| **Incremental Building** | Build concepts incrementally, layering complexity. Each section builds on previous concepts. |
| **Thoughtful Progression** | Use logical connectors ("Therefore", "Consequently", "As a result") instead of speaking artifacts ("So", "And so"). |
| **Natural Breaks** | Use section/paragraph breaks to create pauses for concept absorption. |
| **Step-by-Step Explanation** | Break complex concepts into clear steps using numbered lists or subsections. |
| **Definition-First** | Start sections with clear definitions, then expand with characteristics, use cases, implications. |
| **Example-Driven** | Use concrete, Salesforce-platform-specific examples to illustrate abstract concepts. |
| **Precise Terminology** | Use technical terms accurately and consistently. Define acronyms on first use. |
| **Conceptual Clarity** | Explain *why* things matter, not just *what* they are. Connect to business value and strategic implications. |
| **Active Voice** | Prefer active voice: "The framework enables..." not "The framework is enabled by..." |
| **Varied Sentence Length** | Mix shorter, punchy sentences with longer explanatory sentences. Use shorter sentences for emphasis. |

## Key Phrases and Patterns

| Category | Use | Avoid |
| --- | --- | --- |
| **Opening Concepts** | "The key insight:", "The fundamental principle:", "This enables..." | "What this means is...", "The key insight here is..." |
| **Requirements** | "We need...", "We want...", "We should...", "We must...", "This requires..." | "We're going to have to..." |
| **Uncertainty** | "We anticipate...", "We expect...", "This likely requires...", "This probably needs...", "This might require..." | "I think...", "My gut feeling is...", "Do we know that for sure? No." |
| **Historical Context** | "Historically...", "We used to...", "Previously...", "In the past..." | |
| **Future Actions** | "This will require...", "This is likely to require...", "This would require...", "This should enable..." | "This is going to..." |
| **Definitions** | "When we say X, we mean...", "By X, we mean...", "X refers to...", "We should also be clear that..." | |
| **Relationships** | "This complements...", "This extends...", "This builds on...", "This is distinct from...", "Together, these...", "This is inseparable from..." | |
| **Transitions** | "Therefore...", "Consequently...", "As a result...", "The strategic implication:", "However...", "On the other hand..." | "So...", "And so...", "And then...", "This means...", "What this enables is..." |
| **Distinctions** | "The key distinction is...", "This is different from...", "Unlike X, Y...", "While X focuses on..., Y focuses on...", "X is not Y", "X ≠ Y" | |
| **Emphasis** | "This is critical because...", "The strategic value:", "This enables...", "This is extremely helpful...", "This provides significant value..." | "What matters here is...", "really helpful", "insanely helpful", "really good fit" |
| **Structure** | "This section covers...", "This addresses...", "Next, we'll explore...", "The following section..." | "And then we'll break", "This should cover that one section" |

## Speaking Artifacts to Remove

| Artifact | Replace With |
| --- | --- |
| "So..." / "And so..." | Direct statements or logical connectors ("Therefore", "Consequently") |
| "And then..." | "Next" or "Subsequently" or restructure |
| "And..." at sentence start | "Additionally" or restructure |
| "This means..." | State relationship directly |
| "What this means is..." | State meaning directly |
| "What this enables is..." | "This enables..." |
| "What matters here is..." | State what matters directly |
| "The key insight here is..." | "The key insight:" |
| "So we see this happening with..." | State the fact directly |
| "Right?" | State the fact |
| "um", "uh" | Never include |
| "like" as filler | Remove or replace with precise word |
| "I think..." | "We anticipate" or "This likely" |
| "My gut feeling is..." | "We anticipate" or "This likely" |
| "Do we know that for sure? No." | "We don't know this definitively" or "This is uncertain" |
| "We're going to have to..." | "We must" or "This requires" |
| "This is going to..." | "This will" or "This requires" |
| "really helpful" | "extremely helpful" or "significantly helpful" |
| "insanely helpful" | "extremely helpful" or "exceptionally valuable" |
| "really good fit" | "excellent fit" or "strong fit" |

## Formatting Guidelines

| Element | Guidelines |
| --- | --- |
| **Em dashes** | Never use (—). Use commas, parentheses, or restructure instead. |
| **Code/Terms** | Use backticks: `EventLogFile`, `getRecord()`. Italics for emphasis sparingly or new terms on first use. |
| **Capitalization** | Product names and proper nouns consistently (Salesforce, Platform, Product Data Platform). |
| **Acronyms** | Spell out on first use: "Customer Success Score (CSS)" then use CSS. Use consistently. |
| **Lists** | Numbered for sequential/ordered; bulleted for parallel/unordered. Maintain parallel structure. |
| **Cross-References** | Explicit references with descriptive link text, not "click here". |
| **Consistency** | Consistent terminology, tense (present general/past historical), voice (prefer active). |
| **Contractions** | Use sparingly. Prefer full forms in formal docs. Allow natural contractions when improving flow. |

## Example Patterns

| Good (Written Form) | Avoid (Speaking Artifacts) | Avoid (AI-Sounding) |
| --- | --- | --- |
| "The key insight: telemetry patterns operate differently based on architectural layers." | "So we see this happening with..." | "It is important to note that telemetry patterns may operate differently..." |
| "PDP measures one thing: a single custom event indicating where a user is in the experience layer." | "This means we need to..." | "One should consider that PDP measures one thing..." |
| "We need to extend the tagging framework to services, which is a different layer of the architecture." | "What this enables is..." | "It can be observed that tagging frameworks might need extension..." |
| "This enables comprehensive Platform Adoption measurement through both usage and configuration." | "The key insight here is..." | "This potentially enables comprehensive measurement..." |
