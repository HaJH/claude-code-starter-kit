---
name: refactor-review
description: >
  Use when code changes are complete and need structural quality review before
  committing - checks for duplication, complexity, tight coupling, responsibility
  violations, and design improvement opportunities. Complements review-code
  (coding conventions) with design-level analysis. Invoke with /refactor-review.
---

# Refactor Review

Analyze code for structural improvement opportunities.

**Arguments**: `$ARGUMENTS` (optional)
- File path: review that file
- Directory path: review all source files in that directory
- Empty: review files changed in `git diff` + untracked files

## Execution

### 1. Determine Target Files

**If `$ARGUMENTS` is provided:**
- File -> read that file
- Directory -> Glob for source files (adjust extensions to your language)

**If empty (parallel):**
- `git diff --name-only HEAD` + `git diff --name-only --cached`
- `git ls-files --others --exclude-standard`
- Filter to source files only
- If no files found, inform user and stop

### 2. Read and Analyze

Read each target file. Check against the 5 categories below.

**Focus priority**: Prioritize issues in or near changed/new lines. Pre-existing issues in unchanged code: lower severity.

For each issue, record:
- **File path and line number(s)**
- **Category** (DUP / CX / SRP / DEP / EXT)
- **Severity** (Refactor / Consider / Note)
- **Issue description + concrete suggestion**

**Output limit**: Up to 10 issues. Prioritize Refactor > Consider > Note.

### 3. Review Categories

#### DUP: Code Duplication
- Identical or near-identical code blocks (3+ lines)
- Same pattern with only data/names varying -> data-driven approach
- Repeated condition checks -> consolidate

#### CX: Complexity
- Functions exceeding ~40 lines -> split by responsibility
- Nesting depth > 3 levels -> early return, extract helper
- Complex boolean expressions -> named predicates
- Long parameter lists (5+) -> parameter object

#### SRP: Single Responsibility
- Class handling multiple unrelated concerns -> split
- Function doing more than one logical operation -> extract
- Mixed abstraction levels in one function

#### DEP: Dependencies & Coupling
- Direct references to concrete classes where interface exists
- Tight coupling between classes -> use events/callbacks
- Hidden dependencies (globals, singletons accessed deep in call chain)

#### EXT: Extensibility
- Hardcoded values that should be configurable
- Type-specific branches that should be polymorphic
- Rigid sequences that could benefit from event/hook patterns

### 4. Severity

| Severity | Criteria |
|----------|----------|
| **Refactor** | Clear structural problem. Fix improves maintainability significantly. |
| **Consider** | Potential improvement. Worth discussing, depends on scope. |
| **Note** | Minor observation. Low priority. |

### 5. Output Report

```markdown
## Refactor Review Results

**Target**: [file list or git diff summary]
**Issues**: Refactor N / Consider N / Note N

---

### [filepath]

#### Refactor
- **L42-58** [DUP]: Description -> Suggestion

#### Consider
- **L120** [CX]: Description -> Suggestion

---

### Summary

| Category        | Refactor | Consider | Note |
|-----------------|----------|----------|------|
| Duplication     | ...      | ...      | ...  |
| Complexity      | ...      | ...      | ...  |
| Responsibility  | ...      | ...      | ...  |
| Coupling        | ...      | ...      | ...  |
| Extensibility   | ...      | ...      | ...  |
```

### 6. Scope Boundary

This skill does NOT check (handled by `/review-code`):
- Naming, formatting, code style
- Error handling, resource management
- Language/framework-specific conventions
