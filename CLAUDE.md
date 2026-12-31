# Mobile AI: working instructions

Goal: automate Rovic's Android phone with Gemma 4 in Google AI Edge Gallery, and keep it working offline.

Checked against Gallery source 1.0.25 (17 Dec 2026). Recheck after app updates.

## Rules for every skill
1. Offline first. If a skill needs internet, say so in its description.
2. One folder per skill in `skills/`, kebab-case, with a `SKILL.md`. The folder name matches `name`.
3. Keep instructions short, with numbered steps and exact tool parameters. Gemma runs with a small context.
4. Never put three hyphens in a row in the body of a SKILL.md. The app splits the file on them.
5. No personal data, phone numbers, keys or tokens in this repo. The repo is public.
6. A skill is "working" only after it passes on the phone in airplane mode. Record that in README.md.

## What Gemma can do in the stock app
`run_intent` supports only these useful actions:

| Intent | Built-in skill that must be ON |
|---|---|
| get_current_date_and_time | any calendar or notification skill below |
| read_calendar_events | read-calendar-events |
| create_calendar_event | create-calendar-event |
| schedule_notification | schedule-notification |
| send_email | send-email |

- Email and calendar creation open a filled-in screen; the user finishes it.
- Actions ask for the user's approval, so nothing runs fully unattended.
- `send_sms` exists in the code but needs a built-in `send-sms` skill that the app does not ship. Treat it as unavailable.
- Opening apps, changing settings and tapping the screen are not available to skills. They need a modified app or a separate automation app.

## Our own app
- `app/` holds our build of Edge Gallery. Read `app/README.md` before changing it.
- Follow `DESIGN.md` for every screen. Check `RESOURCES.md` for repos and licenses before borrowing code.
- Keep `versionName` the same as the official app. It is used to find the model list, so a changed name means no models.
- `.claude/skills/` holds Google's own Android guides. Use them when you change the app.
- It adds `set_alarm` and `cancel_alarm`, used by its built-in `set-alarm` skill.
- The absolute rule for the alarm: never leave the user in silence with nothing pending unless they answered. Check every change against the what-if table in `app/README.md`.
- `ACCESS.md` lists the ways to give Gemma more access to the phone, and their risks.

## Offline loading
- Text-only skills: load once from the raw.githubusercontent.com folder URL (no GitHub Pages needed). The instructions are saved on the phone.
- JavaScript skills: use "Import local skill". Loaded by URL, their scripts are fetched from the web and fail offline.
- MCP servers need a network connection. Do not rely on them here.
