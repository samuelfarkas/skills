---
name: engineer-change
description: "Implement authorized, non-trivial production features, fixes, and refactors through focused verification. Skip analysis, design, review, cleanup, docs-only, generated-file, and trivial mechanical work."
---

# Engineer Change

Produce the smallest coherent change that satisfies the repository's real contract. Optimize for correctness, reuse, and reviewability — not generated volume or the fewest typed characters. Global engineering, verification, and testing rules apply throughout; this skill adds the implementation procedure and the rules unique to it.

## 1. Establish the contract

- Read the repository's instruction files before editing. Inspect repository status and preserve unrelated user work.
- Translate the request into the desired behavior, observable acceptance criteria, non-goals, constraints, and material risks. Keep this lightweight for routine work.
- Identify the expected files or symbols and the evidence that can prove the change. Treat the estimate as a drift detector, not a line-count quota.
- Ask one focused question only when an undiscoverable answer could materially change the implementation. Otherwise state a safe assumption and proceed.

## 2. Ground the change

- Read the relevant definitions, callers, interfaces, tests, manifests, and local conventions before designing.
- Verify APIs and dependency capabilities from repository versions, installed types, or authoritative documentation. Do not rely on remembered package names or signatures.
- Distinguish repository evidence from assumptions. Stop when required domain, security, persistence, or concurrency semantics cannot be established safely.

## 3. Shape the smallest solution

- Choose the simplest end-to-end design that meets the current requirements. Compare alternatives only when they have materially different tradeoffs.
- Prefer editing an existing path over creating a parallel implementation.
- Name symbols with domain terms used by the repository. Avoid generic containers such as `data`, `info`, `item`, `manager`, `util`, or `helper` when a specific concept is known.
- Reassess before editing when the solution needs unrelated files, a new dependency, a public contract change, or substantially more scope than expected.

## 4. Implement without destroying evidence

- Make one coherent behavioral change at a time.
- Parse untrusted input once at the boundary into a domain type; do not spread casts or ad-hoc validation through business logic.
- Leave no empty or blanket catches, swallowed rejections, unchecked unwraps, fake implementations, or debug residue.
- Add a dependency only when the repository and user permit it, no current dependency provides the capability, and its existence, compatibility, and provenance are verified.

## 5. Protect the verifiers

Treat tests and verifier configuration as protected evidence.

- Never make a change pass by weakening an assertion, deleting or skipping a test, hard-coding a test value, mocking the unit under test, lowering rule severity, or editing a baseline.
- Never silence a diagnostic with an unjustified suppression, escape-hatch cast, broader boundary type, or error masking. Fix the cause or report the conflict.
- Edit lint, type-checker, test-runner, scanner, or CI configuration when the authorized task requires it, such as registering new tests. Preserve existing coverage and enforcement; never change configuration merely to hide a failure. Explain the configuration change and its effect on verification.
- Never claim that a check passed unless the current change is covered by a successful tool result.

## 6. Verify the changed risk

- Run the narrowest checks that prove the acceptance criteria and the risks introduced by the diff.
- Run the repository's configured formatter on touched files it supports before finishing. Do not introduce a formatter or reformat unrelated files just for this task.
- Add durable tests when they protect changed behavior against a realistic regression; mechanical edits do not need new tests by default.
- Repair from executable evidence such as compiler, linter, scanner, or test output. If the same failure repeats or the diff expands without better evidence, reassess the cause and choose a discriminating next check. Ask only when a missing decision or access blocks progress.
- Once acceptance criteria and required checks pass, finish. Repeat or broaden checks only after relevant edits, new failures, or unresolved risks; report unavailable checks and their confidence impact without claiming success.

## 7. Audit the final diff

Read every changed line with enough surrounding context to answer:

- Does the change satisfy every acceptance criterion without unrelated behavior?
- Did it duplicate an existing implementation or add an unnecessary concept, file, dependency, or public surface?
- Did it weaken types, errors, tests, security boundaries, or repository conventions?
- Is obsolete code removed and are comments and names still accurate?
- Can each completion claim be traced to a tool result or explicit inspection?

Report the changed behavior, files, validation commands and statuses, checks not run, assumptions, and remaining risks. Do not present partial or inconclusive evidence as success.
