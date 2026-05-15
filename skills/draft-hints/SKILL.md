---
name: draft-hints
description: Help the user author a hint script for the onboarding video agent through a short structured interview, then save it to hints/<slug>.txt.
---

# draft-hints

Interactively builds a hint file the agent can follow. Hints are the
single biggest lever for keeping the local LLM on track — they cut iterations,
prevent invented selectors, and define a clear stopping condition.

## When to invoke

- The user says they want to "create / write / draft hints" for a feature.
- The user invokes `/generate-onboarding-video` without a hints file and
  hasn't decided what the steps should be.

## Interview

Ask these questions in **one consolidated message** (not one at a time). If the
user has already answered any of them in the conversation, do not ask again.

1. **Feature name** — short slug for the file (e.g. `invite-member`,
   `create-project`). Used as `hints/<slug>.txt`.
2. **Entry point** — what the user clicks first after landing on the base URL.
   "Click X in the sidebar", "Open the project named Y", etc.
3. **Inputs** — every field the agent should fill, with the exact text. Be
   specific: "Type onboard-series@onboardingseries.com into the email input."
4. **Dropdowns / pickers** — for each: what to open, what to select. Important:
   the agent must NOT re-click the trigger after the popover opens.
5. **Confirm action** — the button that commits the change.
6. **Final state** — what the page looks like once the task is done. The agent
   uses this to know when to stop. Concrete and observable: a dialog closed,
   a row visible, a toast shown.

## Output format

Render the answers as a numbered list, one action per line, with a `DONE WHEN`
clause at the end. Example template:

```
1. Click <element> in <location>.
2. Click "<button label>".
3. Type "<value>" into <field description>.
4. Press Enter.
5. Open the <dropdown name> dropdown. Inside the popover, click "<option>".
6. Click "<commit button>".
7. <follow-up dialog handling, if any>.
DONE WHEN: <observable end-state>. Stop here.
```

Use real labels and values from the user's answers. Do not invent steps.

## Save

Write the rendered hints to `hints/<slug>.txt` (create the `hints/` folder if
it doesn't exist). After saving, show the user:

- The full file contents.
- The exact command to run the agent with this file:

```
npm run agent -- --goal "<one-line goal>" --base-url "<baseUrl>" \
  --storage auth/state.json --hints-file hints/<slug>.txt --show-browser
```

## Coaching the user

If the user's answers are vague ("set the role"), push back briefly. The local
14B model needs concrete labels to match against the DOM observation. Two
phrases that are worth flagging:

- "Set the role" → ask: "Which exact label, e.g. Admin, User, TMS Manager?"
- "Click submit" → ask: "What's the button text — 'Send', 'Save', 'Send invites'?"

## Out of scope

- Running the agent. After saving the file, hand off to
  `/generate-onboarding-video` if the user wants to run immediately.
- Choosing selectors or DOM attributes. Hints are user-facing labels and
  intent, not CSS.
