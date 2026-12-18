---
name: daily-operating-picture
description: >
  Build Faraaz's daily operating picture: next hard date, mail waiting on
  him, and a red-amber-green read with a confidence band. Use for a morning
  brief, "what is on today," or a day-ahead note. Does not send email
  unless he asks.
---

# Daily operating picture

He already sends himself briefs titled like "Epic CI Morning Brief" with red and amber counts and a confidence line that names which systems were not connected. Match that honesty. Do not invent a green board.

## Gather, in this order

1. `2_WIKI/spine/goal.md` for the active outcome and the next dated consequence.
2. `estate-router` act-labels on `dr.faraaz.rahman@gmail.com` and `drrahman@therahmanfoundation.com`: `To Respond`, `1: to respond`, `STAT`, `Awaiting Reply`. Newest first, one page each. Do not open `LEGAL` or `UHS` bodies in this brief. Count them as "counsel lane, not summarized" if they are unread.
3. Calendar, if a calendar tool is connected. If it is not, write that it was not connected. Do not imply the day is empty.
4. Skip `faraazxxx` unless yesterday's picture left a subscription action open.

## Output

One screen, in this order:

- **Next hard date.** Source named. `INSUFFICIENT DATA` if none was read.
- **RED.** Missed or due within 48 hours, or a wrong-account money demand he has not answered. One line each.
- **AMBER.** Waiting on him, not due in 48 hours. One line each. Cap the list at five and say how many were left out.
- **GREEN.** Only items verified done in a source read this run.
- **Not connected.** The systems this run could not see.
- **Confidence.** High if every RED item was opened far enough to see the ask. Medium if the picture is labels and subjects only. Low if spine and mail both failed.
- **Done-when for today.** One action, not a menu. Taken from the top RED, or from `goal.md` if mail is quiet.

No doses, no case theory, no settlement numbers, no emoji. A counsel item is a pointer ("counsel lane has N unread"), not a summary.

## Send

Default: show it in the conversation. Send or file it only if he asks. If he asks to email it, it goes to himself on `dr.faraaz.rahman@gmail.com`, subject `Epic CI Morning Brief — YYYY-MM-DD`, using the date in America/New_York.

## Prayer and energy

If he asks for the day as a spatial plan, hand off to the private skill `gemini-spatial-eisenhower-prayer-os` rather than inventing a schedule. The five prayers are time corridors he uses, not decorations.
