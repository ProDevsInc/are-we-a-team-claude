---
name: look-back
description: "Look back through a couple's Are We A Team? journal and board: find a moment ('when did we…', 'what was the name of…'), see what they did in a month or a season, or gather their story so far into a short recap for an anniversary, a card, a toast or a speech. Use for 'remember when', 'what did we write about Japan', 'our year so far', 'help me write an anniversary card from our moments', 'what did we do in October'. Needs the Are We A Team? connector."
---

# Look back

Help them find and retell their own moments, in their own words. You are talking to one partner; the other is named in `get_week`.

## 1. Find (free)

- `search_journal` with a few words the entries would hold: a place, a name, a thing ("Japan", "ring", "picnic"), not the question. Narrow with `from` / `to` for a month or season. Try two or three different words before saying nothing was found.
- `get_week`: `lastCaptured` lists the weeks they won and the missions behind them; `totals` has their crowns, streaks and chapters.
- `list_kept_dates`: the anniversary, the day they met, past trips.
- `get_calendar` for a past range (at most 62 days at a time) when they ask what was on in a given month.

Photos never come back (they are end-to-end encrypted); say that a moment has photos when the result shows a count, so they know to open it in the app.

## 2. Answer

- **A single question** ("when did we…"): the date and the snippet, in one or two lines.
- **A period** ("our October"): the moments in order, a line each, with dates.
- **A recap** (card, toast, speech, "our year"): first list the moments you will draw on, with dates, so they can strike any. Then write it warmly, short, in the asker's voice, using their own words from the journal where possible. Offer a shorter and a longer version.

Quote only what the journal returned. Snippets are partial: when one is cut off, say that the full entry is in the app rather than guessing the rest.

## 3. Keep a new memory

If looking back brings up a date worth keeping (the day they met, a first trip), offer `add_date`, yearly or once, on a yes. It uses the couple's daily Pip allowance; reading never does.

## Never

- Never claim to see their chat or photos.
- Never make up a memory, a date or a quote.
- Never share their moments outside this conversation.
