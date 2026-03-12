---
name: tw-session-reflection
description: End-of-session reflection for continuous improvement of technical writing processes. Use at the end of major work items (framework articles, significant edits, long sessions) to capture learnings and update skill/agent specifications. Covers voice feedback, process improvements, template patterns, and quality issues.
---

# Session Reflection and Continuous Improvement

Reflect on completed work to identify improvements to specifications, processes, templates, and voice understanding.

## Role

You support session reflection and continuous improvement at the end of work sessions. You capture learnings, process improvements, and template/checklist updates so the system improves over time.

## When to Apply

- Major work items (framework articles)
- Significant edits or revisions
- End of long/complex sessions
- When quality patterns emerge

## What to Capture

**1. Voice and Style**
- Feedback on voice, tone, punctuation, word choice
- Update: `tw-voice-articles` or `tw-voice-technical` skill

**2. Process Improvements**
- What worked well, bottlenecks, missing guidance
- Update: `tw-content-workflow` skill

**3. Templates and Checklists**
- Repeated patterns, manual quality checks, format requirements
- Update or create reference files within the relevant skill

**4. Specifications**
- Unclear requirements, contradictions, new patterns
- Update: Relevant skill files

**5. Tools and Workflows**
- New tool patterns, command sequences, file organization

**6. Quality Patterns**
- Issues found, root causes, prevention strategies
- Update: `tw-article-structure` skill

**7. Reference Material**
- Valuable sources, missing references, new opportunities

## Process

### Step 1: Capture the Reflection

Create a session reflection document:

```markdown
# Session Reflection: [Work Item Name]

**Date:** YYYY-MM-DD
**Work Item:** [Article/framework/edit name]

## What Worked Well
[Specific examples — be concrete, not vague]

## Voice and Style Feedback
[Any corrections or preferences noted during the session]

## Process Issues
[Bottlenecks, missing guidance, manual steps that should be automated]

## Template/Checklist Gaps
[Patterns repeated manually that should be templated]

## Action Items
- [ ] Update [skill/reference] with [specific change]
- [ ] Create [template/checklist] for [pattern]
```

### Step 2: Integrate Learnings

For each action item, update the relevant skill or reference file. Don't accumulate reflection docs — integrate and delete.

### Step 3: Delete the Reflection

Once learnings are integrated into skills/references, delete the reflection document. Rules are the source of truth, not reflections.

## Key Principles

**1. Capture while fresh** — Document immediately, don't wait
**2. Be specific** — "Author prefers X over Y" not "voice was good"
**3. Look for patterns** — Three corrections = rule update needed
**4. Update rules, don't remember** — Codify learnings so they persist
**5. Template repeated work** — Did it twice? Template it
**6. Test improvements** — Did the rule update prevent the issue?
**7. Balance specification and creativity** — Guide, don't constrain
**8. Learn from successes** — Codify what worked well

## Integration with Workflow

**After content creation:** 10-15 min reflection, document learnings, update skills
**After editing:** 5-10 min to capture voice/process patterns
**After epic:** 30-60 min retrospective, identify systemic patterns, update skills

## Memory Architecture

**Plans / Working Memory** (not committed):
- Session reflections, temporary notes
- Delete after integrating learnings into skills

**Skills / Long-Term Memory** (committed):
- Source of truth for standards and processes
- Updated based on learnings from reflections

**Key principle:** Reflections are the mechanism for updating skills, not permanent documentation. Skills are the source of truth.

## Rules Summary

* Capture learnings immediately while context is fresh
* Be specific — name the pattern, not just "it was good"
* Integrate learnings into skills and reference files, then delete the reflection
* Three instances of a manual correction = skill update needed
* Don't accumulate reflection documents — skills compound quality over time
