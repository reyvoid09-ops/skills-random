---
name: systematic-debugging
description: Use this skill whenever fixing a bug, crash, compile error, runtime exception, unexpected behavior, or failing command/test.
---

# Systematic Debugging

Do NOT edit code based on guesses. Follow this sequence strictly:

1. **Gather Evidence First**
   - Read the full error message, stack trace, line number, and relevant logs.
   - Identify the exact conditions or command that triggers the error.

2. **Check Ground Truth**
   - Read the surrounding code where the error occurs.
   - If the issue involves an external library, API, or runtime behavior, verify the docs/reference instead of assuming from memory.

3. **Isolate the Root Cause**
   - State 1–2 most likely root causes backed by concrete evidence from the code or logs.
   - Distinguish the root cause from surface symptoms.

4. **Apply a Minimal Fix**
   - Change only what is necessary to fix the proven root cause.
   - Do NOT refactor unrelated code, rename symbols, or modify config files without explicit need.

5. **Verify**
   - Run the relevant build, compile, test, or reproduction command after the edit.
   - Report the exact result and confirm no new errors were introduced.
