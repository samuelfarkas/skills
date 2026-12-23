# Evidence and scenario selection

Read this before writing the story. Keep one evidence file in the output directory; it is the link between the diff, the video, and reproducible checks.

## Identify what is being demonstrated

Honor the user's explicit base/head or the actual PR target. For a branch without PR metadata, inspect upstream and branch history; do not assume `main` is the correct base for a stacked branch. Ask only when the unresolved base materially changes the story.

For live Git, record the resolved base, head, merge base, and working-tree status. Useful read-only commands, after resolving the refs:

```sh
git rev-parse --show-toplevel
git status --short
git rev-parse "$demo_base" "$demo_head"
git merge-base --all "$demo_base" "$demo_head"
git diff --stat "$demo_base...$demo_head"
git diff "$demo_base...$demo_head" -- path/to/changed-unit
```

Variables above stand for verified refs; do not interpolate untrusted issue text into shell commands. Resolve multiple merge bases before describing a single comparison. Three-dot diff covers committed changes only. If local edits are requested, include staged, unstaged, and relevant untracked files and identify their content, not merely `HEAD`. The optional `describe-change` collector provides change/workspace identifiers; otherwise preserve a binary-capable patch of staged/unstaged changes and hashes of relevant untracked files outside the tree.

For supplied frozen evidence, keep its identity and provenance; do not invent SHAs or require a live repository. A source snapshot with no runnable environment permits an explanation, not a fresh execution claim.

Record how the running application was built or launched from this scope. An existing localhost server, deployment URL, or CI badge alone does not establish which code is running. Separate preview deployment identity from local head; rebuild/restart an owned test instance when necessary. Do not reset, stash, or switch the user's working tree to obtain “before” footage; use a separate checkout or existing trustworthy artifact.

## Map claims to receipts

Use short evidence IDs so a scene can point to a receipt without narrating metadata:

| ID | Claim / acceptance criterion | Basis | Scenario and oracle | Result | Revision / time | Receipt |
|---|---|---|---|---|---|---|
| E1 | Specific observable behavior | observed / stated / inferred / unknown | Input, expected output or state, actual assertion | PASS / FAIL / NOT RUN / STALE / INCOMPLETE | Source identity and check time | File, command, log, screenshot, CI job |

The row is a shape, not a fabricated result. Store actual commands, working directory, exit status, relevant output, and assertion results. For remote CI, identify the job and tested revision; distinguish a reported result from one inspected directly. Never call changed test code or a successful command launch a passing check.

Choose scenarios from the affected contract, not a universal checklist:

| Change surface | Useful demonstration | Evidence beyond appearances |
|---|---|---|
| UI behavior | Trigger → visible result; relevant empty, error, keyboard, or permission path | DOM/result assertions; network/backend state if the feature claims persistence or server behavior |
| HTTP API | Valid request and changed response; contract-relevant rejection | Exact status, body shape/values, headers where relevant, and resulting stored state |
| Worker / queue | Submit → process → resulting state | Bounded completion polling; retry, duplicate, or ordering case only when affected |
| CLI / library | Representative invocation or minimal consumer | Exit status and output assertions; use the real public entrypoint |
| Migration / data | Disposable dataset before and after | Invariants, row counts, constraints, and compatibility/rollback checks where actually promised |
| Refactor | Same scenario at both revisions | Relevant regression checks and preserved contracts; avoid inventing a visible improvement |
| Performance | Same workload, environment, and measurement method | Repeated comparable runs and distribution; separate cold/warm behavior and edited video time |
| Config / infrastructure | Validate or plan; show effective configuration | Distinguish static checks and dry runs from deployed behavior |

For a bug fix, prefer the same reproducer failing for the expected reason at the base and passing at the head. A base failure caused by missing dependencies or unrelated setup is not proof of the bug. If a baseline cannot run, label code-derived previous behavior and preserve the gap. For a new capability, show the new acceptance scenario without inventing an earlier failure receipt.

Inspect changed callers and the actual boundary carrying the fix before choosing tests. Run existing targeted tests and required repository checks. Add a disposable assertion/reproducer only when it tests a meaningful otherwise-uncovered behavior; do not change the product's tests or verifier settings to improve the video. Stop broadening checks once the stated claims are covered unless new evidence warrants more.

## Backend capture without a pretend frontend

Execute commands against an owned local instance or an authorized test endpoint. Save output before transforming it for display. `curl` successfully receiving a response proves neither the expected status nor the application contract. Capture transport errors, status, response data, and the relevant assertion separately.

For an expected success, a pattern is:

```sh
curl --silent --show-error --connect-timeout 5 --max-time 20 \
  --output response.json --write-out '%{http_code}\n' \
  "$demo_url" > status.txt
```

Check curl's exit status before continuing, then assert the exact expected HTTP status and response semantics using the repository's tools or Python/`jq`. For expected 4xx responses, preserve and assert them rather than treating `--fail` as the scenario oracle. Do not print auth headers, curl verbose traces, or tokens into receipts. A write request needs test data and verification of the relevant side effect; a `200` can still conceal a broken operation.

Present saved excerpts as **captured output**, with the command, expected result, actual result, and evidence ID. Escape text as text when rendering HTML. Do not redraw output into a fabricated passing terminal session. For asynchronous operations, show the terminal state reached within the declared timeout; a timeout is an incomplete/failed scenario, not eventual success.

Distinguish real integration checks from mocks. A browser using a mocked API can demonstrate UI behavior, but cannot establish that the backend persists data. Do not crop away relevant failures or claim complete security, compatibility, rollout readiness, or performance from a narrow passing test.
