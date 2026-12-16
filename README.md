# Are We A Team? for Claude

The Claude plugin for [Are We A Team?](https://areweateam.com), the all-in-one app for couples. It brings your shared board into Claude: today at a glance, a weekly check-in, this week's mission, plans for the weekend and your next visit, goals, a tidy to-do list, the dates ahead, a look back at your moments, and your writer assistants, across both your time zones.

The plugin is in [`are-we-a-team/`](are-we-a-team/): ten skills and the Are We A Team? connector (`https://areweateam.com/mcp`). It runs no code of its own and sends nothing anywhere except to that connector, which you sign in to with your Are We A Team? account and choose what Claude may see and do. When you have a writer assistant make something, Are We A Team?'s server has Google's Gemini model (Vertex AI, run by Google) write it.

## Install in Claude Code

```
/plugin marketplace add ProDevsInc/are-we-a-team-claude
/plugin install are-we-a-team@are-we-a-team
```

Then run `/mcp` and sign in to Are We A Team?.

- Privacy: https://areweateam.com/privacy
- Support: https://areweateam.com/contact

MIT licensed. The Are We A Team? service itself is covered by its own [Terms](https://areweateam.com/terms).
