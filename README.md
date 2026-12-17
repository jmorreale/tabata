# Tabata Timer

A simple, modern interval timer for HIIT workouts. It runs in the browser, installs to your iPhone home screen like an app, and works offline. No accounts, no tracking, no build step.

**Live app:** `https://YOUR-USERNAME.github.io/tabata/` (replace with your own link once Pages is on)

## Features

- Adjustable **work**, **rest** and **rounds** (defaults: 60s / 60s / 4)
- 5-second get-ready countdown before round one
- Large circular countdown ring that changes color by phase: pink for work, cyan for rest, amber for get-ready
- Beeps for the last 3 seconds of every phase, plus distinct tones for work, rest and finish
- **Named presets:** save your favorite workouts, tap to load, press and hold to rename or delete
- **Voice callouts:** "Begin workout" when round 1 starts, "Halfway" in the middle of work and rest (phases of 10s or longer), "Last round" at the final work interval, and "Workout complete." at the end. Turn voice on or off with the speaker button in the top right; your choice is remembered
- Keeps the screen awake during a workout (Screen Wake Lock API)
- Pause, resume and reset at any time
- Works offline after the first visit
- Presets are stored on your device only

## Install on iPhone

1. Open the live link in **Safari** (not Chrome).
2. Tap **Share**, then **Add to Home Screen**, then **Add**.
3. Launch it from the new icon so it opens full screen.

## How to use

1. Set work time, rest time and rounds with the + and − buttons (hold a button to repeat).
2. Optional: tap **+ Save** to store the settings under a name. Tap any preset chip to load it.
3. Tap **Start**. The timer counts down 5 seconds, then runs work and rest for each round.
4. The workout ends after the final work interval (there is no trailing rest).
5. Tap **Go again** to repeat.

During a workout, a small line under the Start button appears only if the screen can't be kept awake on your browser.

## Files

| File | Purpose |
|---|---|
| `index.html` | The entire app: HTML, CSS and JavaScript in one file |
| `sw.js` | Service worker that caches the app for offline use |
| `manifest.webmanifest` | Lets the app install full screen with a name and icon |
| `apple-touch-icon.png` | 180×180 icon iOS uses on the home screen |
| `icon-192.png`, `icon-512.png` | Standard icons for Android, desktop browsers and install checks |

All files must sit at the top level of the repository.

## Deploy to GitHub Pages

1. Create a public repository (for example `tabata`) and upload all files to the root.
2. Go to **Settings → Pages**.
3. Set Source to **Deploy from a branch**, Branch **main**, folder **/ (root)**, then Save.
4. Wait a minute or two. Your link appears at the top of the Pages settings.

## Updating the app

1. Edit the file in GitHub (open it, click the pencil icon) or upload a replacement.
2. **Bump the version** at the top of `sw.js`, for example change `tabata-v1` to `tabata-v2`. Without this, your phone may keep serving the old cached version.
3. Commit, wait a minute for Pages to rebuild, then close and reopen the app on your phone. It may take one extra reopen to show the update.

## Customizing

All of this is in `index.html`:

- **Default work, rest and rounds:** search for `const S = {` and change `work`, `rest` and `rounds`.
- **Allowed ranges and step sizes:** search for `const LIMITS`.
- **Starter preset:** search for `Classic Tabata`. Starter presets only apply to a device that has no saved presets yet. To reset your phone, clear Safari website data for the site.
- **Get-ready length:** change `const PREP = 5`.
- **Colors:** edit the `--work`, `--rest`, `--prep` and `--idle` values at the top of the `<style>` block.
- **Sounds:** edit the `cue()` function. Each `tone(frequency, delay, length)` call is one beep.
- **Voice phrases:** search for `speak(` to change what is said. The second number is a delay in milliseconds so a beep can finish first.

## Known limitations

- **No haptics on iPhone.** iOS Safari does not allow vibration from web pages, so the app relies on sound and the full-screen color change. (Android phones will vibrate.)
- **Keep the screen on.** The timer cannot beep while the phone is locked or the app is in the background. The wake lock keeps the screen awake while a workout runs. If you switch apps mid-workout, the countdown stays accurate when you return but you will miss beeps.
- **Voice quality varies.** Voice uses the phone's built-in speech engine, so the voice depends on your device. Speech can start a fraction of a second late, which is why the 3-2-1 countdown stays as beeps.
- **Sound needs a tap first.** Browsers only allow audio after you interact, so sound starts when you press Start.
- **Silent switch.** The app tries to play over the iPhone silent switch, but this is best effort and depends on your iOS version. If you hear nothing, check volume and the switch.
- **Wake lock support.** Needs iOS 16.4 or later. Home-screen web apps were unreliable until iOS 18.4, so keep your phone updated.
- **Presets live on one device.** Clearing site data deletes them.

## Troubleshooting

| Problem | Try this |
|---|---|
| Page shows 404 on GitHub | Confirm `index.html` is at the repo root (not inside a folder) and Pages is set to the main branch |
| Screen dims during a workout | Check the status line. If it says the screen may dim, update iOS and re-add the app to the home screen |
| No beeps | Raise the volume, check the silent switch, and make sure you tapped Start |
| Changes don't show up | Bump `VERSION` in `sw.js`, then fully close and reopen the app |
| Icon looks wrong or is blank | Delete the home screen icon and add it again after updating `apple-touch-icon.png` |

## Roadmap ideas

- Warm-up and cool-down phases
- Named exercises per round
- Multiple sets with a longer rest between them
- Custom sounds and voice choice
- Skip forward and back
- Workout history and streaks
- Export and import presets
- Native iOS version for haptics

## License

Personal project. Use and modify it however you like.
