---
name: enrich-hints-context
description: Distill a Gridly help-center article (saved locally as markdown) into NARRATION CONTEXT plus step-mapped NARRATION BEATS in an existing hints/<slug>.txt, so the planner consistently narrates concepts at the right moments.
---

# enrich-hints-context

Hints drive *what the agent does*; narration is *what the voiceover says*.
By default the planner narrates clicks ("I clicked Send"). To get pedagogical
narration ("Admin can manage company settings; User is the default"), the
planner needs the underlying concepts in its prompt — but only as context, not
as steps.

This skill takes a help-center article (saved locally because the local LLM
can't browse) and distills it into:
1) a NARRATION CONTEXT block, and
2) a step-mapped NARRATION BEATS block
appended to the hint file. The numbered click steps stay short and
authoritative; narration context is conceptual source material, while narration
beats force coverage at specific moments in the flow.

## When to invoke

- The user wants the agent to "explain" / "describe" / "teach" something
  visible on screen, not just click through it.
- The user references a help-center URL or article and wants its content
  reflected in the voiceover.
- An existing hint file produces correct clicks but mechanical narration.

## Inputs

Ask the user (in one consolidated message) for whatever is missing:

1. **Hint file** — path to the existing `hints/<slug>.txt`. If no hints
   exist yet, hand off to `/draft-hints` first.
2. **Source article** — either a help-center URL or a path under
   `docs/help-center/`. If it's a URL, fetch it. If the page is gated and
   the fetch returns nothing, ask the user to paste the content.

## Procedure

1. **Save the source.** If the user gave a URL, fetch it and write the full
   article to `docs/help-center/<source-slug>.md` verbatim — preserve
   headings, lists, and tables. Add a header line with the source URL and
   the save date so the file is auditable. This file is the human source of
   truth and is never read by the planner.
2. **Distill** 4–8 short bullets covering: definitions of role / seat /
   permission terms; what each option does; non-obvious tips (e.g.,
   language-pair scoping). One concept per bullet. No marketing prose. No
   click instructions.
3. **Map concepts to steps.** Read the numbered steps in the target hint file
   and create 3-6 narration beats placed at the most relevant step numbers.
   Prefer one concept per beat. Keep each beat concise and educational.
4. **Append or update** clearly-delimited blocks at the end of the hint file:

   ```
   NARRATION CONTEXT (for voiceover only — do not act on these, do not click anything based on them):
   - <concept 1>
   - <concept 2>
   - ...
   - Source: docs/help-center/<source-slug>.md

   NARRATION BEATS (required, one beat at the mapped step):
   - Step <n>: <concept to explain here>
   - Step <n>: <concept to explain here>
   - ...
   ```

   The "do not act on these" warning is load-bearing — without it, the
   planner sometimes treats bullets as additional click steps and starts
   hunting for an "Admin" button that doesn't exist on the current page.
   If either block already exists, replace that block in place instead of
   appending duplicates.
5. **Validate completion logic.** Ensure `DONE WHEN` / `STOP CONDITIONS` are
   not contradictory with the numbered steps. If contradictory, minimally fix
   those lines so the flow can complete after intended actions.
6. **Show the user** the updated blocks and confirm numbered click steps were
   not rewritten (except minimal contradiction fix if needed).

## Why this works

The planner reads the entire hint string into its prompt every turn. A wall
of role descriptions inside the numbered list slows the 14B model and
confuses step-matching. A clearly-marked NARRATION CONTEXT block at the
bottom — with the explicit "do not act" disclaimer — gives the model concept
material without polluting the checklist that drives clicks. The
step-mapped NARRATION BEATS block then acts as a placement plan so concepts are
spoken at predictable moments instead of being omitted.

## Coaching the user

- Don't paste the entire help page into the hint file. Long context bloats
  the planner prompt and slows the small model. The local copy under
  `docs/help-center/` is the full record; the hint file gets the distillation.
- Don't include click instructions in the NARRATION CONTEXT block — they
  belong in the numbered list above.
- Keep NARRATION BEATS short and mapped to existing step numbers. If you can't
  map a concept naturally, omit it rather than forcing unrelated narration.
- Don't add concepts the video isn't going to demonstrate. If the article
  covers ten roles but the demo only sets one, only define the relevant ones.
  Extra concepts dilute the voiceover and tempt the planner to act on them.

## Out of scope

- Rewriting click steps. Use `/draft-hints` for that.
- Large flow redesign. This skill enriches narration and may only make minimal
  consistency fixes (e.g., conflicting DONE WHEN lines).
- Editing the saved help-center markdown. That file is reference material;
  the user updates it manually if Gridly changes the article. The skill can
  re-fetch and overwrite if asked.
- Authenticated pages. If the URL requires login, ask the user to paste the
  content rather than guessing.
