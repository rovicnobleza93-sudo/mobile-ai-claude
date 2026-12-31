# Mobile AI app

Our own build of [Google AI Edge Gallery](https://github.com/google-ai-edge/gallery) (Apache 2.0) with an alarm that wakes you by talking. Not made or endorsed by Google.

- `GALLERY_COMMIT`: the exact Edge Gallery version we build.
- `mobile-ai.patch`: everything we change in it. New code is in the `wake` package.
- `signing-key.enc`: our signing key, locked with the `SIGNING_PASSWORD` secret. The first signed build makes it. If the password is lost, new versions can't update the installed app.

GitHub tests and builds the app with `.github/workflows/build-app.yml` and puts the APK in Releases.

## How the alarm works
1. You ask Gemma to wake you. Gemma writes three lines, from kind to impatient, and sets the alarm.
2. At the time, the phone says the first line softly, then listens. Each unanswered round is louder and the screen gets brighter. From the third round a ringtone plays between lines.
3. "I'm awake" stops it. "Ten more minutes" (or another number up to 30) snoozes it. The buttons do the same.
4. After 20 minutes with no answer it tries again 10 minutes later, three times in total.

Gemma does not run while the alarm goes off. The phone's own voice and speech recognition do that part, so it starts at once and still works if the model can't load.

## Limits
- One alarm at a time: within 24 hours, or every day.
- Answering out loud needs the alarm screen open, the microphone allowed and English speech recognition on the phone.
- After a restart, the phone must be unlocked once before the alarm works.

Status: not tested on a phone yet. Keep another alarm on.
