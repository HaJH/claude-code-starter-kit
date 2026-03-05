---
name: marp-presentation
description: >
  Use when creating slide presentations, pitch decks, or talk materials.
  Guides the full process from audience analysis through content structuring,
  visual enhancement, theming, and iterative polish.
  Use /marp-presentation to start or continue a presentation.
---

# Presentation Methodology

Structured process for creating professional presentations with Marp.

## Phase Overview

```
1. Audience & Intent   — WHO is this for? WHAT do they care about?
2. Structure           — Narrative arc, section flow, table of contents
3. Content Draft       — All slides written, substance first, no styling
4. Visual Enhancement  — Diagrams, data, screenshots
5. Theme & Polish      — Color palette, fonts, CSS
6. Layout Iteration    — Fix overflow, sizing, readability (with user)
7. Critical Review     — Missing perspectives, tone, structural coherence
```

## Phase 1: Audience & Intent

Before writing anything, establish:

- **Who**: Peers sharing tips? Stakeholder pitch? Conference talk?
- **What they care about**: Practical workflow? Business value? Technical depth?
- **Tone**: Casual peer sharing vs formal presentation changes everything

This determines content selection, depth, and what to skip.

## Phase 2: Structure

1. List all topics that COULD go in
2. Group into 4-8 sections (more = audience loses thread)
3. Order by narrative arc — problem → solution → evidence → takeaway
4. Create table of contents slide
5. Add section divider slides (`<!-- _class: lead -->`)

**Section navigation**: Use `<!-- header: "Section" -->` so audience always knows where they are. See `references/marp-syntax.md`.

## Phase 3: Content Draft

Write ALL slides focusing on substance. Don't touch CSS yet.

**Per-slide discipline:**
- One idea per slide
- Title should be a statement, not a label ("AI doesn't guarantee quality" > "Code Quality")
- Code examples: real ones from the project, not toy examples
- End dense sections with a `>` blockquote takeaway

**Content traps to avoid:**
- Don't over-explain what the audience already knows
- Don't include something just because you did it — include it because the AUDIENCE benefits
- Favor "here's what I actually do" over "here's what's possible"

## Phase 4: Visual Enhancement

After content is solid, add visual elements:

- **Mermaid diagrams** → render to SVG, embed as images (see `references/marp-syntax.md`)
- **Real data** — git stats, MR counts, commit history (collect via CLI)
- **Code blocks** — use `text` language hint, never `markdown` (renders as black text)
- **Multi-column** — `<div class="cols">` for side-by-side comparisons

## Phase 5: Theme & Polish

Apply a professional theme. See `references/jetbrains-theme.md` for a ready-to-use dark theme.

**Theme checklist:**
- [ ] Font pairing chosen (body + code)
- [ ] Color palette with clear roles (bg, text, heading, accent, surface)
- [ ] `strong`/bold has a distinct accent color
- [ ] Code blocks have explicit `font-family` (won't inherit from `section *`)
- [ ] Tables have alternating row colors
- [ ] `.small` class defined for dense slides
- [ ] Section headers styled and hidden on lead slides

## Phase 6: Layout Iteration

This is where most time goes. User builds, checks, reports issues.

**Common fixes** (see `references/marp-syntax.md` for details):
- Content cut off → reduce font-size, split slide, reduce line-height
- Text invisible → wrong language hint or color contrast
- Font wrong on code → explicit font-family on `code`/`pre code`
- Table too large → `.small` class with `font-size: 0.6em`
- CJK monospace broken → use tables instead of code blocks

## Phase 7: Critical Review

After content and style are "done", review from the AUDIENCE's perspective:

- **Missing perspectives**: What would they ask? What's obvious to you but not to them?
- **Credibility**: All success, no limitations? Add honest assessment.
- **Structural coherence**: Does the narrative flow? Any section feel misplaced?
- **Slide count vs time**: ~1-2 min per slide. 45 slides = 45-90 min.
- **Actionable ending**: Can the audience DO something after this talk?

## Build

```bash
marp presentation.md --allow-local-files --html
```

Create a `build.bat`/`build.sh` alongside the .md file.
