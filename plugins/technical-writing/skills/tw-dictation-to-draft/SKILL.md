---
name: tw-dictation-to-draft
description: Convert raw voice/speech input into polished written prose. Use when given dictation, a voice note, raw transcript, or messy speech-to-text output that needs to become a clean draft. Detects document type, selects the correct voice (tw-voice-articles or tw-voice-technical), removes speaking artifacts, and restructures into clean markdown.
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
