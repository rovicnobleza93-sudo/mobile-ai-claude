---
name: daily-brief
description: Give a short brief of the user's day from the phone calendar. Use for "my day", "daily brief" or "what's on today".
---

# Daily brief

## Instructions

1. Call the `run_intent` tool with `intent` as `get_current_date_and_time` and `parameters` as `{}`.
2. Call the `run_intent` tool with:
   - `intent`: read_calendar_events
   - `parameters`: A JSON string with one field, `date`: today's date in YYYY-MM-DD format. String.
3. Reply in plain, casual words, 5 lines at most:
   - What is next, with its time.
   - The other events left today, in time order.
   - Any two events that overlap.
4. If there are no events, say the calendar is clear. Never make up events.
5. If a tool returns an error, tell the user what the error says.
