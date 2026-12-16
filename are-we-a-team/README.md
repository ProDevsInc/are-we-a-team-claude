# Are We A Team? for Claude

Your couple's shared board in Claude: the weekly mission, calendar, reminders, goals and journal, across both partners' time zones.

## What it adds

- **Connector:** `https://areweateam.com/mcp`. The first time Claude uses it, you sign in with your Are We A Team? account and choose what Claude may read and add. Claude never sees your chat or photos.
- **Skills** (Claude picks the right one from what you ask, or type `/are-we-a-team:<name>`):
  - `today`: what's on today and tomorrow for each of you, what's overdue, and when you can both talk.
  - `weekly-check-in`: how your week went, what's ahead, and a few questions for the two of you.
  - `this-weeks-mission`: help choosing between the two missions, and ideas and reminders to get yours done.
  - `plan-our-weekend`: free hours for both of you (across time zones too), a few ideas, and the plan as reminders.
  - `plan-our-next-visit`: for couples who live apart: the countdown, what to do before the trip, and what to do together.
  - `goal-coach`: where each goal stands, the pace to its date, logging progress, and the next step.
  - `tidy-our-list`: overdue, duplicate and dateless reminders sorted in one pass.
  - `dates-ahead`: birthdays and anniversaries coming up, with reminders to get ready in time.
  - `look-back`: find a moment in your journal, or turn your moments into a card, a toast or a recap.
  - `assistants`: your writer assistants (poet, oracle, vizier and the rest): hand off to the app with the brief ready, or have a writer make it here for crowns, always at a price you agree to first.

## Try saying

- "What's on today?"
- "Let's do our weekly check-in."
- "Which mission should we pick this week?"
- "Plan our weekend." / "Plan my visit to Lisbon."
- "We put $200 into the trip fund."
- "Our list is a mess, help me tidy it."
- "Help me write an anniversary card from our moments."
- "Ask the Poet for a toast for Saturday."

Claude reads freely. Anything it adds or changes shows on both your boards at once and uses your couple's daily Pip allowance, and it only does so once you say yes. Running a writer costs crowns instead, at a price Claude tells you first; it needs the "Have your assistants write for you" line, which is unticked unless you tick it when connecting.

## Where your words go

This plugin sends nothing anywhere itself: its skills only talk to the Are We A Team? connector. When you have a writer assistant make something, your brief goes from Are We A Team?'s server to **Google's Gemini model (Vertex AI, run by Google)**, which writes the piece. Nothing else the connector does uses another AI model. Privacy: https://areweateam.com/privacy

## Install in Claude Code

```
/plugin marketplace add ProDevsInc/are-we-a-team-claude
/plugin install are-we-a-team@are-we-a-team
```

Then ask, for example: "Let's do our weekly check-in."

More: https://areweateam.com/connect
