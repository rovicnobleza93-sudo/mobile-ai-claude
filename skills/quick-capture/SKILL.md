---
name: quick-capture
description: Turn a quick note into a phone reminder. Use for "remind me", "don't let me forget" or "ping me".
---

# Quick capture

## Instructions

1. Take the task and the time from the user's message. If there is no time, ask for one and stop.
2. Call the `run_intent` tool with `intent` as `schedule_notification` and `parameters` as a JSON string with:
   - `title`: the task in 5 words or fewer. String.
   - `message`: the full task. String.
   - The time, using only ONE of these forms:
     - In some minutes or hours: `offset_minutes`. Integer. Do not send `hour` or `minute`.
     - Every day: `hour` (0-23), `minute` (0-59) and `repeat_daily`: true.
     - Today or a number of days ahead: `hour`, `minute` and `offset_days` (0 is today, 1 is tomorrow).
     - A named weekday: `hour`, `minute` and `weekday` in lowercase, such as "friday".
3. If the tool returns an error, fix the parameters and try once more.
4. Confirm in one line: the task and when it will fire. Say it is set only if the tool succeeded.
