---
name: demo-change
description: Create a short narrated video explaining and demonstrating a branch, PR, or working-tree change, with diagrams and traceable verification evidence. Use for requested video demos and recorded reviewer walkthroughs, including backend-only changes.
---

# Demo Change

Produce a digestible implementation walkthrough that helps a programmer or reviewer explain the goal, understand the mechanism, reproduce the outcome, and assess the remaining uncertainty. Deliver a playable video when the environment permits it, together with captions, a transcript, and evidence receipts.

Default to 45–90 seconds; a small fix can take 20–45 seconds. Go beyond two minutes only when the change needs that explanation or the user asks. Duration is an editorial budget, not a reason to omit a material caveat. Follow the user's requested audience, language, scope, format, and duration.

Use the user's selected narration preset: **Microsoft `en-US-BrianMultilingualNeural`, rate `+20%`, normal pitch**. Keep the delivery concise and continuous across visual cuts. Do not reopen voice selection or substitute another voice unless the user asks.

## Establish the story from evidence

Read [evidence.md](references/evidence.md) before making implementation or correctness claims. Identify the actual comparison base, head, and whether local edits belong in scope. Reuse `describe-change` if available for its evidence collector and change reconstruction; this skill also works without it. Reuse relevant existing tests, fixtures, commands, diagrams, and recordings.

Trace the changed behavior through its callers and system boundaries. Recover intent from the request, issue, design notes, and attributed decisions. Explain the engineering rationale—problem, constraints, chosen mechanism, tradeoff—and label reconstructed motivation as inference. Do not present invented thought processes, private reasoning, or a tool-call diary as “how the model thought.”

Write a compact `evidence.md` in the output directory before scripting the narration. Tie each material claim to code or a captured check and distinguish direct observation, reported intent, inference, and unknowns. A successful demonstration establishes that scenario, not that everything works.

## Build a small storyboard

Use one coherent behavior as the narrative spine. Account for other material changes in the companion evidence or a brief additional beat; call out unrelated changes instead of inventing a single purpose. A useful 75-second shape is:

| Beat | Approximate time | Show and explain |
|---|---:|---|
| Goal and previous behavior | 0:00–0:10 | One concrete problem and the resulting improvement. |
| System fit and decision | 0:10–0:25 | A small diagram of the changed path and why the fix belongs there. |
| Demonstration | 0:25–0:55 | A real action or request, its result, and one relevant boundary case. |
| Verification and review focus | 0:55–1:15 | What the checks establish and the most useful reviewer caveat. |

Combine beats when they fit naturally; each does not need its own slide. A refactor may need behavior equivalence; a performance change needs comparable measurements. Do not manufacture a broken “before” for a new feature or an unchanged UI.

Save the storyboard as a small table in `transcript.md`: scene, viewer takeaway, actual visual/action, narration, evidence IDs, and expected duration. Keep production notes out of spoken narration. Start around 100–180 spoken words for a normal walkthrough, fewer for a small fix; measured audio determines timing. Do not pad a complete explanation to meet a word or duration target.

Use one focused HTML presentation for title, diagram, and evidence cards when useful. Native HTML/CSS and inline SVG usually suffice; optionally reuse `show-me` for visual explanation. Label conceptual diagrams and replayed evidence. Keep diagrams to the few components needed to understand the change, emphasize the changed edge, and name the real component or symbol where it helps the reviewer. Use actual browser footage for UI behavior.

Speak like a colleague explaining their work: outcome first, concrete nouns, short connected sentences, contractions where natural. Each sentence should add a useful fact about the problem, mechanism, outcome or review decision. Remove greetings, agenda announcements, repeated summaries, file inventories and narration that reads every code, label or test count onscreen. Say “the request is rejected” when the exact status is already visible and adds nothing to the explanation. Describe essential visual results aloud; retain exact details in readable evidence and receipts. Leave brief pauses for the demonstration rather than filling every second with speech. Use no background music or decorative animation.

## Verify, capture, narrate, assemble

Read [production.md](references/production.md) for current-tool discovery, agent-browser recording, backend evidence presentation, voice selection, timing, and FFmpeg recipes.

1. Resolve the changed behavior and run the narrowest meaningful checks before polishing. A discovered failure changes the story; do not silently repair product code under a demo-only request.
2. Rehearse the scenario using local or authorized test data. Establish the application actually serves the selected source revision. Prepare fixtures and authentication before the final take, then recheck after recording starts.
3. Capture short scenes. Keep raw recordings and receipts. For backend work, execute the real request, command, or test first and present readable excerpts linked to those receipts.
4. Use free, keyless OpenAI/Microsoft speech from the harness or the tested Microsoft Edge path. Audition a short representative passage. For a short walkthrough, generate one continuous voiceover and cut the visuals to its word timings; split narration only when length or a needed retake justifies it. Keep the cadence brisk and conversational, with pauses at meaningful ideas rather than every visual cut.
5. Assemble a local H.264/AAC MP4. Cut setup and unrelated waiting without concealing causal steps or relevant failures. Never speed up a performance demonstration and imply the edited timing is a measurement.

Make routine reversible choices and continue through rendering; a storyboard alone is incomplete when video generation is available. When a required tool, credential, environment, or permission is missing, finish independent evidence and presentation work, state the exact missing capability, and label any silent preview. Do not fall back to macOS `say` or another known rejected voice unless the user explicitly requests that preview. A decodable audio track does not establish acceptable narration.

Creating the local demo does not authorize publishing, messaging reviewers, uploading to Loom, production mutations, or buying/installing a new service. Speech must work without user API keys or another speech provider; prefer exposed harness capabilities and use the documented Microsoft fallback. Ask only for a genuinely missing decision or authorization after preparing the reviewable result. User instructions take precedence over these defaults.

## Inspect the final artifact

Check that the MP4 has decodable video and audio, the full narration is present, and measured duration matches the requested scope. Watch the result at normal speed, listen for pronunciation and clipped joins, and check captions against the actual speech. If the runtime cannot play or hear the artifact, use available frame/stream checks and explicitly leave perceptual QA unverified.

Inspect the first and last frames and each action/result transition for blank capture, stale state, unreadable text, and exposed secrets or personal data. Ensure cuts, replayed output, mocks, test results, and limitations retain their labels. Recheck the source identity; evidence from a different revision is stale until reconciled.

Deliver local links to `demo.mp4`, `captions.srt` (or VTT), `transcript.md` with chapter times, and `evidence.md` with replay commands and raw receipt locations. State verified scenarios and material gaps briefly. Keep media outside the source tree unless repository conventions or the user request otherwise. Upload only when requested; verify the destination's current format and account capability then.
