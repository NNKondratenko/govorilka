# Govorilka — speech therapy practice app for children (Android)

**English** · [Русский](README.ru.md)

The child listens to a short phrase and repeats it. The app runs the loop by itself: **speaks → listens → scores → praises (confetti and a fanfare) or gently asks to repeat → next phrase**. There are 30 three-word phrases, grouped by sound: warm-up, S (С), Sh (Ш), L (Л), R (Р). It installs from an APK; Google Play is not needed.

| Home screen | The child speaks | «Почти! Ещё раз» ("Almost! Once more") | Success! |
|---|---|---|---|
| ![](docs/screenshots/web-1-home.png) | ![](docs/screenshots/web-2-listening.png) | ![](docs/screenshots/web-3-retry.png) | ![](docs/screenshots/web-4-success.png) |

**[⬇ Download APK](https://github.com/NNKondratenko/govorilka/releases/latest)** · try it in a browser: `npm run serve` → `http://localhost:8095/?demo`

### On Android (Android 14 emulator, captured in CI)

| Explanation before the prompt | System prompt, asked once | Home screen | Exercise: listening |
|---|---|---|---|
| ![](docs/screenshots/android-1-permission.png) | ![](docs/screenshots/android-2-system-dialog.png) | ![](docs/screenshots/android-3-home.png) | ![](docs/screenshots/android-4-play.png) |

## The brief (from the job posting)

> There is a prototype of a children's speech therapy app in HTML/CSS/JS: exercises, 30 three-word phrases, text-to-speech, speech recognition, comparison with the target phrase, praise and confetti. Needed: build an APK without Google Play; natural Russian speech with correct word stress, preferably a female voice; an automatic loop "speaks → listens → scores → praises or asks to repeat"; a celebratory sound and animation on success; microphone permission asked only once; working offline where possible; hand over the APK and the source code.

## How it's solved

| Requirement | Solution |
|---|---|
| APK without Google Play | A native Kotlin shell; the web part is packed inside a 158 KB APK. Signed with a permanent key: a new version installs over the old one, and the child's progress is kept. CI builds the APK on every commit. |
| Speech with correct stress | Stress marks are placed in every phrase (`М+ама м+ыла р+аму`, "Mom washed the window frame"). They reach the synthesizer as the stress sign U+0301, which Google's engine takes into account. The voice and speed are chosen in the settings. By default the app uses an offline voice and speaks a little slower, for children. |
| Natural voice | **«Свой голос»** ("Your own voice"): a parent or speech therapist records the phrases in the app once; after that the app plays the recordings instead of the synthesizer. Natural intonation and correct stress; works offline. |
| Automatic loop | The `cycle.js` module speaks, listens and scores. If it hears nothing, it asks the child to speak louder. If the answer is almost right, it asks to repeat. After 3 attempts (configurable) it gently moves on to the next phrase. |
| Scoring the answer | The recognizer returns up to 5 alternatives, and all of them are checked. The comparison is word by word, word order does not matter, and the allowed slips depend on the strictness setting: in lenient mode, «лыба» (lyba) instead of «рыба» (ryba, "fish") is accepted. Words are highlighted: green for said, orange for missed. |
| Celebration on success | Confetti on a canvas and a fanfare synthesized with Web Audio: no sound files, works offline. Spoken praise: «Молодец!» ("Well done!"), «Умница!» ("Smart kid!"). |
| Microphone permission once | The WebView does not request the microphone: recognition is native (`SpeechRecognizer`). The system permission is requested once, after a short explanation for the parent. If it was denied permanently, a button opens the system settings. |
| Works offline | The whole interface is inside the APK. On Android 12+ the app first uses **on-device recognition**; otherwise, the standard recognizer with the "prefer offline" flag. Speech comes from an offline voice or the recordings. |
| Code and APK | This repository; the APK is in Releases. |

**Why not just "wrap the HTML in a WebView":** the Web Speech API does not work in Android WebView (`speechSynthesis` is silent, `SpeechRecognition` is missing). So synthesis, recognition and recording are native, and the web part calls them through the `GovorilkaNative` bridge. In a browser, the same web code works through the Web Speech API, which is handy for development and for showing the app.

## For parents

Settings open with a **long press on ⚙️**, so the child does not get there by accident. They include:
- voice and speech rate;
- how strict the check is, and the number of attempts;
- auto-advance to the next phrase, and showing stress marks;
- recording your own voice for each phrase;
- resetting the stars.

Stars: 3 for success on the first try, 2 on the second, 1 after that.

## How it's built

```
web/                    UI and logic (ES modules, no frameworks, no build step)
  phrases.js            30 phrases with stress marks, groups by sound, praise
  match.js              normalization, Levenshtein distance, word-by-word scoring
  cycle.js              automatic loop, platform-independent (tested in Node)
  speech.js             Android bridge · Web Speech API · demo mode
  celebrate.js          confetti and fanfare
app/                    Android (Kotlin, no Compose): MainActivity + WebViewAssetLoader
  NativeBridge.kt       JS ↔ Android: speak / listen / record / permission
  Speaker.kt            TextToSpeech, Russian voice, stress marks
  Listener.kt           SpeechRecognizer: on-device → standard, up to 5 alternatives
  Recorder.kt           recording your own voice (AAC) and playback
scripts/emulator-smoke.sh  smoke test on an Android emulator in CI
```

## Build and test

```bash
npm test                      # logic: phrases, matching, automatic loop (Node 22)
./gradlew assembleRelease     # APK: app/build/outputs/apk/release/app-release.apk (JDK 21, Android SDK)
```

On every commit, CI does three things:
1. runs the logic tests and the Kotlin unit tests;
2. builds a signed APK;
3. **installs it on an Android 14 emulator** and walks through the first launch: the explanation and the system microphone prompt, the home screen, starting an exercise, a restart without a second prompt. Along the way it takes screenshots, and it fails on JavaScript errors and crashes.

An APK built from a `v*` tag is published to Releases.

## License

MIT
