---
name: diagnose-agent-loop
description: When the onboarding video agent gets stuck looping on the same step, read the latest debug dump and propose a refined hint that breaks the loop.
---

# diagnose-agent-loop

The local 14B model often loops because it picks the wrong selector for an
ambiguous element (e.g. an unlabelled dropdown trigger), or because it can't
distinguish between two similar buttons. This skill turns the debug artifacts
the runner already produces into an actionable hint refinement.

## When to invoke

- The user says the agent is "stuck", "looping", "doing the same thing", or
  "not finding X".
- `/generate-onboarding-video` reported a failure or hit `max-iterations`.

## Procedure

1. **Find the latest run.** Look under `output/`. Pick the directory with the
   most recent timestamp (folder pattern `agent-YYYYMMDD-HHMMSS`).
2. **Read the debug folder.** Inside `<run>/debug/`:
   - `iter*-obs.json` — observation passed to the LLM at each iteration
     (only present if the user re-ran with `AGENT_DUMP_EACH=1`).
   - `iter*-action-fail.png` / `.json` — screenshot + observation at the
     moment of failure.
3. **Identify the stuck step.** From the run's stdout (if the user pasted it)
   or from `iter*-action-fail.json`, find the `stepName` that repeats. Map it
   back to a line number in the user's hints file.
4. **Find candidate elements.** In the JSON observation, search the `elements`
   array for entries whose `text`, `dataSlot`, `name`, `role`, or `ariaLabel`
   plausibly match what the hint asks for. Prefer entries with stable
   attributes (`data-slot`, `name`, `role`+`text`) over auto-generated `id`s
   like `#base-ui-_r_5_`.
5. **Propose a refined hint.** Rewrite the stuck hint line(s) with the
   concrete label or attribute the model should target. Examples:
   - Vague: `5. Set User groups to Translators.`
   - Refined: `5. Click the cell with data-slot="popover-trigger" inside the
     "User groups" column. A popover opens. Inside the popover, click the
     option with text "Translators". Do not click the User groups cell again.`
6. **Show a diff.** Print the original hint file with the changed lines marked
   `-` / `+`. Do not write the file yet.
7. **Confirm with the user**, then write the updated hints file and suggest
   re-running.

## What to look for in the observation

Common pathologies and their fixes:

- **Auto-generated id picked** (`#base-ui-_r_3o_`, `#radix-:r5:`): the model
  grabbed an unstable id and clicked something unintended (often closing a
  parent dialog). Refine the hint to point at a stable attribute on the
  intended element.
- **Popover opened then closed**: the model re-clicked the trigger after
  opening it. Add an explicit "do not click the trigger again" line.
- **Wrong text match**: the hint said "Member" but the actual options are
  "User", "Admin", "TMS Manager". Update the hint to use the real label
  (suggest the user run with `--show-browser` once and read the popover).
- **Dialog dismissed mid-flow**: the model pressed Escape outside a popover,
  closing the dialog. Replace Escape with an explicit click on the option to
  keep, or remove the dismiss step entirely.

## Tip for the user

If `AGENT_DUMP_EACH=1` was not set, point this out — running once with that
env var produces a per-iteration screenshot and observation, which makes
diagnosis much faster:

```
$env:AGENT_DUMP_EACH="1"; npm run agent -- ...
```

## Out of scope

- Editing `src/` code. Diagnosis works at the hint level. If the underlying
  observer or planner needs changes, that's an engineering task, not this
  skill's job.
- Speculation. If the debug folder is empty or not present, say so plainly
  and ask the user to re-run with `AGENT_DUMP_EACH=1`.
