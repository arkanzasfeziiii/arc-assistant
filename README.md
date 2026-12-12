<p align="center"><img src="assets/banner.svg" width="100%" alt="ARC: a Persian-first voice assistant for Android"></p>

> [!NOTE]
> This repository describes the project. The source code and APKs are private and nothing here can be installed.

ARC is a bilingual (Persian / English) voice assistant for Android. You talk to it, it answers out loud, and
when a request needs the phone (open an app, send a message, change a setting) it operates other apps through
an accessibility service, asking for a spoken "yes" before anything that matters. It thinks through an
OpenAI-compatible API that is reachable from Iran without a VPN, and keeps a small on-device model as an offline fallback.

<p align="center"><img src="assets/screens.png" width="100%" alt="ARC dashboard, a Persian conversation and the settings sheet"></p>
<p align="center"><sub>Screens from an earlier build, when the app was still called J.A.R.V.I.S. (Android 15 emulator).</sub></p>

### What it does

- **Hands-free, even with the phone locked.** Say the wake word, give the command, hear the answer, keep
  talking without repeating it. You can cut it off mid-answer and it listens again.
- **Speaks while it thinks.** Answers are streamed sentence by sentence into speech, so the first words come
  out before the whole reply is written.
- **Instant commands without a model.** Time and Jalali date, battery, timers, alarms, reminders, calculator,
  flashlight, volume, media, maps, calls, and opening apps by their Persian name, in under 100 ms.
- **Learns from use.** Facts, preferences and corrections are extracted in the background with a confidence
  score that fades over time; "whenever I say X, do Y" becomes a routine that runs without a model call.
  Everything it remembers can be read and deleted in Settings.
- **Looks at the screen and the web.** "What is this?" takes a screenshot and asks the model about it;
  questions like today's exchange rate get a short answer with sources.
- **Speaks first, when asked to.** Low-battery warnings, spoken reminders, and message announcements that
  name the sender but never read the text. Quiet at night.

### Under the hood

| Layer | What is used |
| --- | --- |
| App | Kotlin, Jetpack Compose, minSdk 26 / targetSdk 35 |
| Agent | command router → plan parser → policy engine → tool executor, with a closed list of tools |
| Cloud brain | OpenAI-compatible chat, speech and vision; model ids are read from the provider's live list, never hard-coded |
| Offline | Gemma 4 E2B through llama.cpp over JNI (KV-cache reuse: 127 ms to first token on a follow-up turn), Vosk for wake word and speech recognition, Piper for Persian speech |
| Tests | 160 JVM unit tests plus instrumented UI tests |

### Status

v4.0.0, with an arm64 release build for the POCO X6 Pro.

<sub>© 2026 Alireza Fazlollahi. All rights reserved. See [LICENSE](LICENSE). Third-party components keep their own licences (llama.cpp MIT, Vosk Apache-2.0, Gemma weights Apache-2.0, Vazirmatn OFL).</sub>
