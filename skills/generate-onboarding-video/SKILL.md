---
name: generate-onboarding-video
description: Run the full AI-driven onboarding video pipeline — hints → Playwright agent → narration → Remotion render — and produce a final mp4 walkthrough.
---

# generate-onboarding-video

Orchestrates the end-to-end pipeline for producing a narrated, recorded product
walkthrough using the local agent in this repo.

## When to invoke

When the user wants to produce a tutorial video for a feature and gives a goal
in plain language ("invite a member", "create a project", "translate strings").

## Inputs to gather

Ask the user briefly, in a single message, only for what is missing:

1. **Goal** — one sentence describing the feature to demonstrate. Required.
2. **Base URL** — landing page where the agent should start. Defaults to
   `https://app.gridly.com`.
3. **Hints file** — optional path under `hints/`. If absent, suggest running
   `/draft-hints` first; offer to invoke it inline.
4. **Storage state** — defaults to `auth/state.json`. If the file is missing,
   stop and tell the user to run `npm run auth:setup -- --out auth/state.json`
   once to log in.
5. **Model** — defaults to `qwen3:14b`. Override only if the user asks.
6. **Speaker reference WAV** — defaults to `assets/speaker_reference.wav` if
   present. Mention if it's missing and suggest recording one (15–25 s, clean
   audio, mono 24 kHz preferred).

## Preflight

Before invoking the agent, verify in this order. Stop with a clear actionable
message on the first failure.

1. `auth/state.json` (or the chosen storage path) exists.
2. `ollama list` shows the requested model. If not, instruct
   `ollama pull <model>`.
3. `assets/speaker_reference.wav` exists if no `--speaker-wav` is overridden.
4. `node_modules` exists; if not, run `npm install` first.

## Execution

Run in the foreground so the user sees the agent's per-iteration log:

```
$env:COQUI_TOS_AGREED="1"
npm run agent -- \
  --model <model> \
  --goal "<goal>" \
  --base-url "<baseUrl>" \
  --storage <storagePath> \
  --hints-file <hintsFile> \
  --show-browser
```

(Use bash equivalents on macOS/Linux: `COQUI_TOS_AGREED=1 npm run agent -- ...`.)

Pass `--speaker-wav <path>` only if the user supplied a non-default reference.
Pass `--max-iterations` only if the user asks; default in code is 40.

## On agent loop / failure

If the agent exits with an error or you observe in the log that it loops on the
same hint step (the same `step=` and selector repeat across 3+ iterations),
stop and invoke `/diagnose-agent-loop`. Do not keep re-running blindly — the
debug dump under `output/<storyId>/debug/` is what the next step needs.

## On success

Report:

- Path to the produced mp4: `output/<storyId>/<storyId>.mp4`.
- Path to the generated story spec: `stories/<storyId>.json` (this is the
  reproducible artifact — it can be replayed with
  `npm run generate -- --story stories/<storyId>.json`).
- Number of steps the agent produced.

Do not open the file or play it. Just report the path.

## Out of scope

- Editing `src/` code. This skill is a runner; engineering changes go through
  the normal codebase.
- Modifying the story spec by hand. If the spec needs a fix, rerun the agent
  with refined hints rather than hand-editing.
