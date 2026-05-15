# Deliverable: AI-supported onboarding video generation

This folder contains the skill files for the course deliverable, plus an outline
for the accompanying professional document.

## Context

Producing walkthrough videos for new product features is a recurring task that has
historically required: a screen recorder, manual narration, manual editing, and
a re-record every time the UI shifts. The system this skill set wraps replaces
that with a Playwright agent driven by a local LLM (Ollama, Qwen3 30B), Coqui
XTTS v2 for narration with a cloned voice reference, and Remotion for final
composition.

The four skills below show how that workflow is structured and operationalized
for an AI-supported pipeline, with the human kept in the loop where judgment
matters most: writing the hint script, sourcing pedagogical context, and
diagnosing the agent when it gets stuck.

## Skills

| Skill                       | Purpose                                                                                          |
| --------------------------- | ------------------------------------------------------------------------------------------------ |
| `/generate-onboarding-video`| Orchestrates the full pipeline: hints → agent run → narration → render → final mp4.              |
| `/draft-hints`              | Helps the human author a hint script by asking targeted questions, saves to `hints/<slug>.txt`.  |
| `/enrich-hints-context`     | Distills a help-center article into NARRATION CONTEXT plus step-mapped NARRATION BEATS in an existing hint file. |
| `/diagnose-agent-loop`      | When the agent loops, reads the latest debug dump and proposes a hint refinement.                |

## Installation

To use these skills locally, copy each skill folder into `.claude/skills/`
inside this repo (or to `~/.claude/skills/` for user-wide installation):

```
cp -r deliverable/skills/* .claude/skills/
```

Then invoke them by name in Claude Code: `/generate-onboarding-video`,
`/draft-hints`, `/enrich-hints-context`, `/diagnose-agent-loop`.

## Document outline (for your own writing)

A suggested structure for the professional document — fill in with your own
context, examples, and reflections:

1. **The problem in my domain** — what onboarding video production looks like
   today, where the time goes, what fails.
2. **Where AI fits, and where it doesn't** — which sub-tasks are bounded and
   automatable (browser driving, TTS, video composition) vs. which require
   judgment (deciding what to demonstrate, validating the result).
3. **The pipeline** — short walk-through of the architecture: local LLM
   plans actions, Playwright executes, Coqui narrates, Remotion composes.
4. **Human-in-the-loop touchpoints** — hint scripts, diagnosis when stuck,
   replay of the produced story.json for stable reproduction.
5. **Trade-offs** — running locally (privacy, cost, latency) vs. hosted, and
   the limits of small models for selector reasoning.
6. **What I learned** — what genuinely worked, what I'd avoid next time, what
   I'd build with vision-enabled models when bandwidth allows.
