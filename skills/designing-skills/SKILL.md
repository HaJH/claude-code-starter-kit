---
name: designing-skills
description: >
  Use when creating a new skill or redesigning an existing one.
  Guides intent discovery, skill type selection, reference sourcing,
  and structure design through conversation before any writing begins.
  Invoke with /designing-skills.
---

# Designing Skills

Conversational process for designing skills that match the user's actual intent.

**Core principle:** Never start writing a skill until you understand WHO it's for, WHAT it should do, and HOW it should guide behavior. Ask first, write later.

## Phase 1: Intent Discovery

Ask these before writing anything:

1. **What problem does this skill solve?**
   - "What situation triggers the need for this skill?"
   - "What goes wrong without it?"

2. **Who is the audience?**
   - Yourself only? Your team? Public sharing?
   - What's their skill level with the topic?

3. **What does success look like?**
   - "After using this skill, what should be different?"
   - A specific output? A process followed? A decision made?

## Phase 2: Skill Type

Based on Phase 1 answers, propose the appropriate type:

| Type | When | Example |
|------|------|---------|
| **Methodology** | "I want a repeatable process" | brainstorming, marp-presentation |
| **Technique** | "I want to apply a specific method" | condition-based-waiting, TDD |
| **Reference** | "I want quick lookup of rules/patterns" | ue-guide, API docs |
| **Advisor** | "I want expert judgment on decisions" | vfx-material-advisor |
| **Automation** | "I want a task done in a specific way" | commit-yt, review-code |

Confirm with user before proceeding. Multiple types can be combined.

## Phase 3: Reference Sourcing

Ask about the knowledge base:

- **Authoritative sources**: Official docs, standards, guidelines?
  - e.g., CoreGuidelines, language specs, framework docs
- **Project-specific**: Codebase patterns, team conventions?
- **Personal experience**: Learned patterns, pitfalls to avoid?

Distinguish clearly:
- What goes IN the skill (distilled rules, process)
- What goes in `references/` (heavy lookup material)
- What the skill should READ on demand (project files, external docs)

## Phase 4: Structure Design

Propose a skeleton based on the type:

**Methodology** — phased process with checkpoints:
```
Phase 1: Understand → Phase 2: Design → Phase 3: Execute → Phase 4: Review
```

**Reference** — topic-based lookup:
```
/skill-name <topic> → load relevant reference section
```

**Advisor** — question-driven guidance:
```
Analyze input → apply domain expertise → recommend with rationale
```

**Automation** — deterministic steps:
```
Detect target → execute steps → output formatted result
```

Present the skeleton to the user. Iterate until structure is agreed upon.

## Phase 5: Scope Boundary

Before writing, explicitly confirm:

- What this skill DOES
- What this skill does NOT do (and what handles those instead)
- How it relates to existing skills (complements? overlaps?)

## Phase 6: Write

Only now write the skill. Follow `writing-skills` for format/structure rules.

After writing, ask: "Does this match what you had in mind, or should we adjust the approach?"

## Anti-Patterns

| Trap | Fix |
|------|-----|
| Start writing immediately based on topic | Always run Phase 1-5 first |
| Assume type from topic alone | "Code review" could be methodology, automation, or reference |
| Dump all knowledge into the skill | Separate core process from reference material |
| Skip scope boundary | Leads to bloated skills that try to do everything |
