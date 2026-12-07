# Voice AI Village

An interactive portfolio for Harshith C, an AI backend engineer who builds voice agents.

Walk a small pixel village with Byte, a robot voice agent who has lost his chips. Each building is a project. Enter it, collect its chip, and light the beacon at the end.

**Live:** https://bytetrooper.github.io/voice-ai-village/

## Controls
- Desktop: arrow keys or A / D to walk, E / Enter / Space to enter a building, Esc to close.
- Mobile: on-screen arrows and ENTER button, or tap the ground to walk there.
- Sound is off by default. Use the sound button (chiptune music and effects, generated in the browser).

## What is inside
- **Origin Hut**: who I am, career road.
- **Voice Lab**: voice agents over PSTN/SIP, WebRTC and WhatsApp, including a lending collections voice pilot.
- **Latency Tower**: knowledge-base turn latency cut from 2.13s to 0.87s. Load test of 200 concurrent calls at p95 1.5s (mock model).
- **Eval Arena**: multilingual tool-calling evals in Hindi, Telugu, Tamil and Kannada.
- **Open Source Dock**: [local-hindi-voice-bot](https://github.com/ByteTrooper/local-hindi-voice-bot).
- **Arcade**: games and hobbies.

## Tech
One static `index.html`. Canvas 2D for the world (parallax, animated characters, particles), plain DOM for the scenes, Web Audio for sound. No build step, no dependencies. Hosted on GitHub Pages.

## Note
Load-test numbers labelled "(mock model)" come from simulated load tests, not a production model.
