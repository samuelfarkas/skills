# Recording, narration, and delivery

Use current installed tool help for syntax. These recipes were researched on 2026-09-07 with agent-browser 0.36.0 and FFmpeg 8.0; capabilities vary by host. The model directs the work; capture, speech, and encoding require actual executable tools.

## Discover once

Check for `agent-browser`, `ffmpeg`, `ffprobe`, a free OpenAI/Microsoft speech-export tool or `edge-tts`, and the project's normal launch/test commands. Speech must not depend on API keys. For application authentication, discover only credential presence through the authorized integration; never print or search broadly for secret values. Keep work in an explicit output directory and an isolated browser session.

Before agent-browser operations, read the installed workflow:

```sh
agent-browser skills get core
agent-browser record --help
agent-browser set --help
```

Read the installed core's video reference (`skills get core --full` if needed) for conditional recording details. Save a large full bundle to a temporary file and read its video section. Use the available equivalent when an older version lacks `skills get`. Do not upgrade tools mid-task merely to obtain a flag seen in online docs.

## Capture real browser behavior

Use a named session on every call; shell exports do not necessarily survive tool calls. For example, derive a session ID with `agent-browser session id --scope worktree --prefix demo-change` if the installed version supports it, then reuse the returned ID explicitly. Do not attach to the user's default browser session to make a demo.

```sh
agent-browser --session "$demo_session" open "$demo_url"
agent-browser --session "$demo_session" set viewport 1920 1080
agent-browser --session "$demo_session" snapshot -i
agent-browser --session "$demo_session" record start "$demo_out/scene-01.webm"
agent-browser --session "$demo_session" wait --text 'Expected ready state'
agent-browser --session "$demo_session" snapshot -i
# Act on refs from this fresh snapshot; wait for the actual result.
agent-browser --session "$demo_session" record stop
```

Choose a viewport/zoom that makes the product legible in the exported video; preserve its real layout. The wait text above must come from the actual page. Refresh refs after navigation, recording start, or a meaningful render; never reuse pre-recording refs blindly. Wait for an observable result, then add a short editorial pause if it helps viewers. Do not use a fixed sleep as proof of readiness.

**Recording can reset state.** Version 0.36.0 recording start creates a new context and navigates to the page again. CLI help claims cookies/localStorage preservation, but its source explicitly transfers cookies and a local smoke test lost a localStorage marker. Recheck auth, fixtures, viewport, and hydration after start. Re-establish needed state through ordinary application interactions in that context, then trim setup or use `record restart` only after verifying its behavior locally. Never patch the app DOM or mock its response to manufacture success. See [recording docs](https://agent-browser.dev/recording) and [pinned implementation](https://github.com/vercel-labs/agent-browser/blob/v0.36.0/cli/src/native/actions.rs).

Run one short smoke capture before the full take. Stop recording before probing its output; confirm nonempty decodable frames and inspect the opening/result frames. Capture can fail or produce misleading timing on a static or barely-started page. Keep the original WebM, action receipts, and relevant screenshots; a recording-success message alone is insufficient. See [early-stop failure report](https://github.com/vercel-labs/agent-browser/issues/1780).

Version 0.36.0 records silent video at 10 fps; newer website docs describe a different recorder and `--fps` support. Exporting at 30 fps does not create additional captured motion detail. Narration requires separate audio, and encoded video time must not substitute for wall-clock performance measurements. See the [versioned recorder](https://github.com/vercel-labs/agent-browser/blob/v0.36.0/cli/src/native/recording.rs).

For slides, diagrams, or backend evidence, render one local HTML file and record its presentation with agent-browser, or capture its individual scenes as PNGs. Use semantic headings and readable text, not a new application framework. Labels such as “conceptual diagram,” “captured API output,” and “local fixture” prevent a presentation from masquerading as a live product. Display only redacted output; retain raw receipts in an appropriate private location. Close only the session and local processes created for this task.

## Select and direct the voice

Use **free, keyless OpenAI or Microsoft speech available from the Codex harness**. Do not require API keys, subscriptions, another speech provider, or a paid Azure/OpenAI API. Preserve an accepted voice; exclude voices the user rejected.

Discover an actual harness speech tool that can return an audio file. Prefer that path when its provider, access and voice options meet these constraints. Do not invent a tool name or assume live Codex voice chat exports narration. If OpenAI speech export is exposed, select from its actual voice list; `marin`/`cedar` are candidates only when supported by that tool. The public API's recommendation does not establish free harness access. [OpenAI voice guidance](https://developers.openai.com/api/docs/guides/text-to-speech)

The tested keyless path is **Microsoft Edge online speech through `edge-tts`**. This is a community client connecting directly to Microsoft's speech service, not another speech vendor. It needs network access, but no user API key, Edge installation, Windows, or signup. The service can change; verify a small generation instead of promising permanent unlimited availability. [Client documentation](https://github.com/rany2/edge-tts), [Microsoft destination in source](https://github.com/rany2/edge-tts/blob/master/src/edge_tts/constants.py)

The user listened to the matched samples and selected **`en-US-BrianMultilingualNeural` at `+20%` rate**, with normal pitch (`+0Hz`). Use that preset without another voice comparison. Check pronunciation for new technical terms, but do not substitute Ava, Andrew, Emma or another provider's voice unless the user asks. Confirm the exact voice remains available in the actual Edge catalog; the 322-voice list checked 2026-09-07 included Brian and had no HD/Omni entries.

Treat rate as an adjustable delivery setting. The tested 59-word takes at `+20%` measured about 188 WPM for Ava and 191 for Brian, including pauses; a different script or service revision can differ. A starting range around 175–195 WPM fits this user's brisk preference, not every audience. Lower the rate for dense unfamiliar terminology or if listening becomes effortful. Retain natural pitch and meaningful pauses; do not infer pleasantness from duration or force every sentence into a fixed rhythm.

Reuse installed `edge-tts`. When absent and dependency setup is allowed, an isolated temporary uv environment suffices; do not add it to the application manifest. Tested client version: 7.2.8. Use the same available executable/environment for discovery and generation:

```sh
edge-tts --version
edge-tts --list-voices
edge-tts --voice en-US-BrianMultilingualNeural --rate=+20% \
  --file narration.txt --write-media narration.mp3 \
  --write-subtitles narration.srt
```

For an isolated environment, use `uv run --cache-dir "$demo_out/.uv-cache" --with edge-tts==7.2.8 edge-tts --list-voices`; replace `--list-voices` with the generation arguments for the take. Reuse an installed working version instead of installing merely to match this recipe.

Before a substantial render with an unselected voice, generate a coherent 15–25-second passage with an actual technical term, explanation and result. Compare at most two candidates on identical wording when needed; for a tiny demo, the complete narration can serve as the audition. Reuse an accepted choice without asking again. Judge ease of listening, pronunciation, natural rhythm, consistency and transcript fidelity. If audio inspection is unavailable, present the sample and mark listening QA unverified; a decodable track is not an audition pass.

Write connected sentences and contractions, joining related observations into a flowing thought. Avoid a series of clipped announcements or over-enunciated status codes. Cut repetition first, then adjust the speaking rate to the listener's preference; speed cannot rescue dense copy. Keep ordinary punctuation at real idea boundaries, without ellipses, fake hesitation, or punctuation added only to manufacture pauses. For Edge, rhythm comes from the text and supported rate/pitch controls: arbitrary direction prompts, Azure emotion styles and custom SSML are unsupported and may be spoken or rejected. Put only the spoken transcript in `--file`.

Generate the entire short voiceover in one request when practical; visual scene changes do not require a fresh speech request. For longer material, split at meaningful sections. The client handles transport chunking itself; `SentenceBoundary` selects timing metadata, not narration pauses. Keep voice/settings consistent and obtain captions after synthesis. The CLI's sentence cues may need splitting for legibility. For word boundaries, the tested Python API is:

```python
import asyncio
from pathlib import Path
import edge_tts

speech = edge_tts.Communicate(
    Path("narration.txt").read_text(),
    "en-US-BrianMultilingualNeural",
    rate="+20%",
    boundary="WordBoundary",
)
asyncio.run(speech.save("narration.mp3", "narration.words.jsonl"))
```

Group returned words into readable phrases using their real start/end times; metadata offsets and durations use 100-nanosecond units. Do not synthesize words separately or treat raw word cues as finished captions. Retain the exact script and check token coverage, cue bounds and joins. See the client's [save implementation](https://github.com/rany2/edge-tts/blob/master/src/edge_tts/communicate.py) and [subtitle timing conversion](https://github.com/rany2/edge-tts/blob/master/src/edge_tts/submaker.py).

Validate positive duration and full audio decode before assembly. The Edge output tested here is MP3; use it directly as the audio input in the FFmpeg recipe below, or decode to WAV for editing. Renaming MP3 to WAV does not convert it. Preserve the model/voice label, client version, settings, timing and measured duration in production notes. Label the voice as AI-generated in the video and transcript.

If both allowed routes are unavailable, finish the script, evidence and silent preview and report the exact missing tool/network capability. Do not ask for an API key or substitute another provider. Do not fall back to macOS `say`/Samantha unless the user explicitly requests it: the first preview passed media checks but failed listening acceptance.

## Synchronize and encode

Generate final audio before locking scene timing. Measure its duration with `ffprobe`; coordinate the click, request result, and highlighted diagram edge with the sentence describing them. Let narration continue across cuts. Hold a verified state only when the viewer needs time to inspect it, and do not add the same tail pause after every scene. The earlier four-scene edit left 0.77–0.85 seconds after each final word; such accumulated holds can make a concise script feel deliberate. Preserve essential reading time and do not delete every internal pause.

With continuous narration, assemble the visual timeline against the word boundaries and mux the complete audio once. Do not cut and pad its audio at each slide. Use the per-scene recipe below only when separate takes are needed; set padding from the actual action/readability need, not a blanket minimum. Never loop a successful action or cut off speech with `-shortest`.

For a separately narrated scene, set `demo_duration` to cover its audio and relevant visual action; add a tail hold only when needed. For a PNG, substitute `-loop 1 -framerate 30 -i scene-01.png` for the first input. Use trusted simple temporary filenames for FFmpeg filters and concat lists.

```sh
ffmpeg -n -i scene-01.webm -i scene-01.wav \
  -filter_complex '[0:v]setpts=PTS-STARTPTS,scale=1920:1080:force_original_aspect_ratio=decrease,pad=1920:1080:(ow-iw)/2:(oh-ih)/2,setsar=1,fps=30,tpad=stop_mode=clone:stop=-1[v];[1:a]asetpts=PTS-STARTPTS,apad[a]' \
  -map '[v]' -map '[a]' -t "$demo_duration" \
  -c:v libx264 -crf 20 -pix_fmt yuv420p -c:a aac -ar 48000 -ac 1 \
  -movflags +faststart scene-01.mp4
```

The padding is only a tail hold; it does not align words with actions for you. Trim unwanted setup with explicit reviewed cut points before this step. Keep performance timings in original receipts and visibly label edited playback where speed or elapsed time matters. Do not normalize away meaningful product audio; mix it deliberately when it is part of the demonstrated behavior.

Encode all scenes to the same settings. Create a concat list of the normalized clips in scene order, then:

```sh
ffmpeg -n -f concat -safe 1 -i scenes.txt -c copy -movflags +faststart demo.mp4
ffprobe -v error -show_streams -show_format -of json demo.mp4
ffmpeg -v error -xerror -i demo.mp4 -f null -
```

Measure final chapter offsets from the normalized clips, not estimated reading speed. Verify video and audio stream durations against the complete narration. FFmpeg's [padding filters](https://ffmpeg.org/ffmpeg-filters.html#tpad) and [concat demuxer](https://ffmpeg.org/ffmpeg-formats.html#concat) document the relevant mechanics.

Create phrase-level SRT/VTT cues using provider timing, timestamped transcription, or forced alignment of the finished audio to the transcript. Do not fragment speech generation to simplify subtitle timing. If alignment tools are unavailable, review phrase boundaries in the actual audio and leave unresolved timing explicitly unverified; do not invent precise times from word count. Check cue text against what was actually spoken. A whole scene's paragraph on screen is not useful captioning. Supply captions and a transcript even when the target platform offers automatic captions; update chapter offsets after every edit. Provide a caption-enabled local player or burn captions into a copy when the viewer cannot load sidecars. Keep captions clear of controls and results. See [W3C caption guidance](https://www.w3.org/WAI/WCAG22/Understanding/captions-prerecorded.html).

Use no audio FX or loud music to conceal weak narration. Inspect joins for abrupt changes in volume, clipped syllables, or long silence; apply consistent audio normalization only when needed. If the artifact cannot be heard in this environment, label audio QA as unverified rather than inferring intelligibility from a valid waveform.

For Loom, H.264/AAC MP4 is the practical export target. A local file is the deliverable unless uploading is requested. Check current [Loom upload requirements](https://support.atlassian.com/loom/docs/upload-or-import-videos/) and plan eligibility at that point; format compatibility does not establish account access or successful upload.
