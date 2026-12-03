# EchoEase: making conversations comfortable for neurodivergent people

EchoEase changes how speech sounds so conversations feel safer and less overwhelming, especially for neurodivergent people who find some voices, volumes or speeds stressful.

## Two modes

- **Safe Mode:** captures live speech, transcribes it (faster-whisper with voice-activity detection), cleans up the punctuation with Google Gemini, optionally hides words from a censor list, and speaks it back in a familiar, calm voice the user chose (ElevenLabs).
- **Group Mode:** records the conversation and changes its pitch, speed and volume (SoundStretch) to a level the user is comfortable with.

## Architecture

```
React frontend  →  FastAPI backend (main.py)  →  safe_mode.py / group_mode.py
```

API: `/safe_mode/start`, `/safe_mode/stop`, `/safe_mode/words`, `/group_mode/start`, `/group_mode/stop`.

## Setup

1. `pip install fastapi uvicorn sounddevice soundfile numpy webrtcvad faster-whisper google-generativeai elevenlabs` and install SoundStretch
2. Set your own keys: `GEMINI_API_KEY`, `ELEVEN_API_KEY`, `ELEVEN_VOICE_ID` (they're blank in the code on purpose)
3. `uvicorn main:app --reload`
4. Start the React app and open http://localhost:3000

## Competitions

- Eureka! Junior 2025, E-Cell IIT Bombay: participated (Idea Refinement and Prototype rounds)

## Author

**Anvay Varshney** ([@Anvay2011](https://github.com/Anvay2011))

## Licence

[MIT](LICENSE) © 2025 Anvay Varshney
