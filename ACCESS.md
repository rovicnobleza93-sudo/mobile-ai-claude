# Giving Gemma access to the phone

Checked 31 December 2026. Gemma never controls the phone directly. It asks for an action by name, and our app does it if we built that action and Android allows it.

| Way in | What it can do | Catch |
|---|---|---|
| Intents (used now) | Set alarms and timers, open apps and maps, fill in emails and texts | Often opens a screen for the user to finish |
| Normal permissions (used now) | Calendar, microphone, notifications; also contacts | One permission dialog each |
| Notification access (used now, Clock apps only) | See notifications and press their buttons | Android would let it see every app, so our code must limit itself |
| Display over other apps (used now) | Bring our screen to the front | Off by default |
| Accessibility service | Read the screen and tap in any app | Sees everything, including banking and passwords. Easy to get wrong with a small model |
| App Functions (Android 16 and later) | Other apps offer ready-made actions to AI agents | The permission to use other apps' functions is limited to approved agents, so not for our app today |
| Shizuku | Change many system settings without root | A separate app that has to be started again after a restart |

## Order we suggest
1. More intents: timer, flashlight, open an app, start navigation.
2. Contacts, so "text Ana I'm late" can fill in the message. The user still presses send.
3. Reading notifications out loud, only from apps the user picks.
4. Accessibility last, one app at a time, with a confirmation before each tap.

Rules: ask before anything that sends, buys, deletes or calls. Never give Gemma passwords or codes.

Sources: [App Functions](https://developer.android.com/ai/appfunctions), [foreground service limits](https://developer.android.com/develop/background-work/services/fgs/restrictions-bg-start)
