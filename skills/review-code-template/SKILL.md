---
name: review-code
description: >
  Use when code changes are complete and need quality review before committing.
  Analyzes changed code against project coding guidelines to detect naming,
  formatting, code quality, and dependency violations.
  Invoke with /review-code.
---

# Code Review

Review changed files against project coding guidelines.

## Process

1. Get changed files: `git diff --name-only HEAD` (or staged: `--cached`)
2. Read each changed file
3. Check against rules below
4. Report findings by severity: Critical / Warning / Note

## Rules

Customize these to your project:

### Naming
- [ ] Variables, functions follow project naming convention
- [ ] Constants use UPPER_SNAKE_CASE (or project convention)

### Code Quality
- [ ] No magic numbers (use named constants)
- [ ] No duplicated logic (extract helpers if 3+ occurrences)
- [ ] Functions under ~60 lines
- [ ] Nesting depth under 4 levels

### Dependencies
- [ ] No circular module dependencies
- [ ] Imports are explicit (no wildcard imports)

### Error Handling
- [ ] External inputs are validated
- [ ] Error cases are handled, not silently ignored

## Output Format

```
[review-code]
  Critical  L42  file.cpp : Description of critical issue
  Warning   L15  file.cpp : Description of warning
  Note      L88  file.cpp : Suggestion for improvement

Summary: X critical, Y warnings, Z notes
```
