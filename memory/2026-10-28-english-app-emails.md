# The English app sends no email; LeoHR does

2026-10-28 · decided in IPR-4091 · LeoHR side verified 2026-12-10 · English app side **not verified**

The English app (`leo-english-blazor`, a separate repo) has no email code. It reports events to LeoHR
(`POST api/integrations/events`), and LeoHR sends every English email from a template HR can edit:

- level changed → `EnglishLevelChanged` → template `english_level_changed`;
- student added to a group → `EnglishGroupAssigned` → template `english_group_assigned`.

The LeoHR side of this (event types, templates, parameters, recipients) is documented in
`LeoHR.Server/README.md`, "Employee events from other apps". That README wins over this note.

What only this note says, about the English app itself. Check that repo before relying on it:

- It calls LeoHR once after its own save, with no retry. If LeoHR is down, that email is lost.
- It sends plain text; LeoHR builds all the HTML. Lists are joined with `\n`, empty optional values are left out.
- A new English email means a new LeoHR event type and template, not code in the English app.
- Release order: LeoHR first, then the English app, or its new events fail with `400`.

If a student says an email never came, search the LeoHR log for the failed send
(`Failed to send email to ... with subject ...`).
