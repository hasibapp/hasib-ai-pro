# hasib-ai-pro — Jarvis Voice Assistant (Android)

Native Kotlin + Jetpack Compose voice assistant built from the uploaded Jarvis source archive.

## Features
- Gemni Live voice conversation with persistent chat history
- Wake word detection ("hey jarvis", "ok jarvis", "jarvis") via Vosk
- On-device phone control tools via Accessibility Service (screen reading, taps, typing, scrolling, calls, alarms, etc.)
- Monochrome orb UI with settings and API key management

## Build
GitHub Actions builds the debug APK on every push to `main` and publishes APK + source ZIP to GitHub Releases on `v*` tags. You can also build locally with:

```bash
./gradlew assembleDebug
```

Requires JDK 17 and Android SDK Platform 35.
