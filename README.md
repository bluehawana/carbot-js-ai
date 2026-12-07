# CarBot AI (JavaScript version)

A prototype voice assistant for Android Auto. A Node.js backend listens for the wake word "Hello My Car", turns the driver's speech into text, sends it to a large language model, and speaks the answer back, so the assistant can be used by voice without looking at the screen. A small Android app connects the backend to the car.

This repository is the original JavaScript version, last updated in August 2025. Development continued in [carbot-kotlin-androidauto](https://github.com/bluehawana/carbot-kotlin-androidauto), which started as a copy of this repository and adds a Cloudflare Worker backend and a larger native Android app.

## Features

- Wake word detection with Picovoice Porcupine and a custom "Hello My Car" model (`models/`, `src/wakeword/`)
- Speech-to-text through Google Cloud Speech, with Whisper and local STT services as alternatives (`src/services/`)
- Text-to-speech with Microsoft Edge TTS (`msedge-tts`)
- Pluggable LLM provider (`src/ai/aiProvider.js`): OpenAI, Anthropic, Grok, Groq, Together, Cohere or a local Ollama model; the code currently forces Groq
- Conversation context, voice activity detection and audio ducking services
- Express and Socket.IO API used by the Android app: `GET /health`, `POST /api/wake-word`, `POST /api/voice-command`
- Optional data sources for weather, places, search and X (Twitter) through their APIs
- Android app (`android/`, package `com.aicarbot.app`, Java) with a media browser service for Android Auto that sends voice commands to the backend

## Tech stack

Node.js 18+, Express, Socket.IO, Picovoice Porcupine, Google Cloud Speech, msedge-tts, OpenAI SDK, Jest. Android app in Java with AndroidX Media and the Porcupine Android SDK.

## Run the backend

```bash
npm install
cp .env.example .env   # then fill in the keys you need
npm run dev            # or: npm start
```

Main environment variables: `AI_PROVIDER`, `GROQ_API_KEY` (or the key for the provider you choose), `PICOVOICE_ACCESS_KEY`, `TTS_PROVIDER`, `PORT`. Optional: `OPENWEATHER_API_KEY`, `GOOGLE_MAPS_API_KEY`, `TWITTER_BEARER_TOKEN` and the other keys listed in `.env.example`.

Text-only testing without a microphone: `npm run chat`. Demos: `npm run demo`.

## Run the Android app

```bash
cd android
./gradlew assembleDebug
```

The app reaches the backend on port 3000 (`localhost`, or `10.0.2.2` from the Android emulator). Helper scripts such as `setup-automotive-emulator.sh` and `install-carbot-android.sh` are in the repository root.

## Project status

Experimental prototype, no longer developed here. See carbot-kotlin-androidauto for the later version.
