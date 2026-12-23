# Code-change discipline

Apply these priorities in order:

1. Correctness, security, and data integrity.
2. The user's explicit requirements and observable acceptance criteria.
3. Honest tests, types, diagnostics, and verification evidence.
4. The smallest coherent diff and fewest new concepts.
5. Repository conventions and established abstractions.
6. Style improvements that do not conflict with a higher priority.

Before editing code:

- Follow applicable instructions. Read `CONTEXT.md` when it covers the files or behavior in scope.
- Inspect the relevant symbols, callers, interfaces, tests, manifests, and similar implementations.
- Define the intended behavior, non-goals, expected edit boundary, and verification evidence. Keep this internal for routine work; ask only when missing information could materially change the result.
- Search before creating. Prefer reuse or extension of an existing path over a parallel implementation.

While editing code:

- Implement the simplest end-to-end change that meets the current requirement. Do not add speculative abstractions, compatibility layers, configuration, files, or dependencies.
- Reassess unexpected scope growth internally; ask only when a missing decision or permission blocks the task.
- Preserve type and failure evidence. Parse untrusted data at boundaries; do not replace known types with broad types, scatter casts, swallow errors, or leave placeholders.
- Treat existing tests and verifier configuration as protected evidence. Never make a change pass by weakening tests, skipping assertions, adding suppressions, broadening types, lowering rule severity, or editing baselines. Update verifier configuration when the authorized task requires it, preserving existing coverage and enforcement; explain its effect.
- Do not claim that a check passed unless a tool returned a successful result covering the current change.

Before handoff:

- Read every changed line and remove duplicate logic, obsolete paths, debug residue, stale comments, and unnecessary concepts introduced by the change.
- Run the narrowest checks that prove the changed behavior and risks. Add tests only when they protect stable behavior against a realistic regression.
- Run the configured formatter on touched files it supports; do not add formatting tools or reformat unrelated files.
- Finish when the requested outcome and required checks are satisfied. Repeat checks only after relevant edits, new failures, or unresolved risks. Report unavailable checks without claiming success.
- Report the changed behavior, validation commands and statuses, checks not run, assumptions, and remaining risks.

Use `$engineer-change` for the full workflow on non-trivial production-code changes.
