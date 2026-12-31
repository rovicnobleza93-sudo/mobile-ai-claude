# Mobile AI app

Our own build of [Google AI Edge Gallery](https://github.com/google-ai-edge/gallery) (Apache 2.0), where Gemma sets your alarm and wakes you by talking with you. Not made or endorsed by Google.

- `GALLERY_COMMIT`: the exact Edge Gallery version we build.
- `mobile-ai.patch`: everything we change in it. The alarm is in the `wake` package.
- `signing-key.enc`: our signing key, locked with the `SIGNING_PASSWORD` secret. If the password is lost, new versions can't update the installed app.

GitHub tests and builds the app with `.github/workflows/build-app.yml`. The `main` branch puts an APK in Releases. Branches named `gemma-...` only check that it builds.

## How the alarm works
1. You ask Gemma for an alarm. It goes into the phone's Clock app, with its label. This app also keeps its own backup, 15 seconds later.
2. When the Clock rings, Gemma loads while the ringing goes on.
3. Once Gemma has something to say, the app presses the Clock's stop button and Gemma talks. The words are made up live from your instructions, the label, the time and what you answer.
4. "I'm awake" ends it. "Ten more minutes" (or another number up to 30) snoozes it. The buttons do the same.

## What if
| What if | What happens |
|---|---|
| Nobody answers | Louder each time, with ringing between lines. After 20 minutes it waits 10 and tries again, 3 times in total. Then a "missed alarm" notification |
| Gemma can't load, or crashes the app | The Clock keeps ringing. Within 3 minutes the app comes back with plain lines instead of Gemma |
| The Clock can't be silenced | It keeps ringing until you turn it off, for up to 3 minutes. Then the app joins in |
| The Clock never got the alarm | This app rings by itself |
| "I'm not awake" is misheard | Any "not" in what was heard keeps the alarm going |
| You are on a call | It shakes the phone and waits up to 2 minutes |
| The chat is still open | It is closed first, because two copies of Gemma don't fit |
| The phone was off | Goes off after the restart if it is less than an hour late. Otherwise a "missed alarm" notification |
| The microphone or screen is blocked | The buttons and the notification still work |

## Limits
- Gemma holds one alarm at a time: within 24 hours, or every day. Alarms you set yourself in the Clock app wake Gemma too.
- Android gives apps no dependable way to delete a Clock alarm. Cancelling opens the Clock app so you can switch it off.
- The app can only press the Clock's stop button if the button has English words, or if there are just two buttons and one says snooze.
- After a restart, the phone must be unlocked once before this app's part works.
- Snoozing is not limited, even if your instructions say so.
- English only for now.

Status: passes its automatic tests. Not tested on a phone yet, so keep another alarm on.
