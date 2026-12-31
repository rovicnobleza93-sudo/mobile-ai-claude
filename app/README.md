# Mobile AI app

Our own build of [Google AI Edge Gallery](https://github.com/google-ai-edge/gallery) (Apache 2.0), with one extra action: `set_alarm`. Not made or endorsed by Google.

- `GALLERY_COMMIT`: the exact Edge Gallery version we build.
- `set-alarm.patch`: everything we change in it.
- `signing-key.enc`: our signing key, locked with the `SIGNING_PASSWORD` secret. The first signed build makes it. If the password is lost, new versions can't update the installed app.

GitHub builds the app with `.github/workflows/build-app.yml` and puts the APK in Releases.

## Install
1. On the phone, open this repo's **Releases** and download `mobile-ai.apk`. Allow installs from the browser if Android asks.
2. Open **Mobile AI** on Wi-Fi and download a Gemma 4 model. It is a separate app from Edge Gallery, so it needs its own copy.
3. Open Agent Skills, tap **Skills**, and check that `set-alarm` is on.

Ignore any "new release" banner in the app. It leads to the official Edge Gallery, which has no `set_alarm`.

## Test
1. Turn on airplane mode, check the alarm volume, and say "Set an alarm in 3 minutes".
2. Allow the action. The Clock app opens. If it shows a Save button, tap it. Check that the alarm is there and on.
3. Swipe Mobile AI away from recent apps, lock the phone and wait for the ring.
4. Repeat with a clock time, such as "wake me up at 6:30 in the morning", and check the time in the Clock app.

Status: compiles, but not tested on a phone yet. Pass the test above before trusting it to wake you up.
