---
description: Manajio work briefing - tasks due, latest meetings and decisions, goal progress
argument-hint: "[number of days, default 7]"
---

Give me a Manajio work briefing for the last $ARGUMENTS days (if empty: 7 days):

1. `my_activity` for that range.
2. My tasks that are due or overdue (`list_workspaces`, then `get_workspace_tasks`).
3. Decisions and action items from my latest meetings (`ask_meetings`).
4. Goals/KPIs visible to me (`list_goals`).

Format: at most 4 short sections with bullets. End with the 3 things I most need to do next. If one module cannot be read, say so briefly and carry on. Answer in my language.
