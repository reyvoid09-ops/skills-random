---
name: architecture-planning
description: Use this skill before adding a new feature, refactoring existing systems, changing architecture, or editing more than 2 files.
---

# Architecture & Planning (Plan Before Edit)

Do NOT start editing code immediately for non-trivial changes. Write a clear, concise plan first.

1. **Understand the Goal & Scope**
   - Restate the exact requirement and what is explicitly out of scope.
   - Identify constraints (performance, compatibility, memory/resource limits, or existing conventions).

2. **Map Impacted Files & Dependencies**
   - List every file, module, config, or database schema that will be created or modified.
   - Trace callers, imports, and shared utilities that depend on the code being changed.

3. **Design the Approach**
   - Outline the data flow, interfaces, or API contract changes.
   - Briefly note key trade-offs if there is more than one viable approach.

4. **Identify Risks & Rollback**
   - Call out potential breaking changes, edge cases, race conditions, or migration steps.
   - Plan verification steps (build, tests, or manual checks) to confirm the change works.

5. **Execute Incrementally**
   - Present the plan briefly and confirm before making high-risk or breaking changes.
   - Implement step by step, keeping each change small and focused.
   
