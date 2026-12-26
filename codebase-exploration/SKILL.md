---
name: codebase-exploration
description: Use this skill before writing new functions, creating new files, importing modules, or modifying existing workflows in a codebase.
---

# Codebase Exploration / Research-First

Ground every change in the actual repository before writing code. Never assume a file, function, or pattern exists.

1. **Map Relevant Structure**
   - Inspect the directory layout and identify where similar features, modules, or configs live.
   - Read entry points, manifest/config files, and package dependencies if relevant.

2. **Search Before Creating**
   - Search for existing functions, helpers, constants, types, or utilities that already solve part or all of the task.
   - Reuse existing code instead of writing duplicates.

3. **Match Local Conventions**
   - Follow the repository's naming conventions, folder structure, formatting, error-handling style, and logging patterns.
   - Check how environment variables, secrets, and configuration values are loaded.

4. **Trace Callers & Contracts**
   - Before modifying an existing function, interface, or schema, check where it is called or referenced across the project.
   - Verify parameter types, return values, and side effects.

5. **Proceed Only With Verified Context**
   - Summarize the relevant files and conventions briefly if the task is non-trivial, then write code that fits seamlessly into the existing codebase.
   
