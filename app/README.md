# Mobile AI app

Our own build of [Google AI Edge Gallery](https://github.com/google-ai-edge/gallery) (Apache 2.0), with one extra action: `set_alarm`. Not made or endorsed by Google.

- `GALLERY_COMMIT`: the exact Edge Gallery version we build.
- `set-alarm.patch`: everything we change in it.
- `signing-key.enc`: our signing key, locked with the `SIGNING_PASSWORD` secret. The first signed build makes it. If the password is lost, new versions can't update the installed app.

GitHub builds the app with `.github/workflows/build-app.yml` and puts the APK in Releases.

Status: not tested on a phone yet. Test an alarm a few minutes away before trusting it to wake you up.
