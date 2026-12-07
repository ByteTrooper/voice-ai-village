# Voice AI Village

An interactive portfolio for Harshith C, an AI backend engineer who builds voice agents.

Walk a small pixel village with Byte, a robot voice agent who has lost his chips. Each building is a project. Enter it, collect its chip, find the hidden things, and light the beacon at the end.

**Live:** https://bytetrooper.github.io/voice-ai-village/

## Controls
- Desktop: arrow keys or A / D to walk, Space or W to jump, Enter to enter a building, Esc to close.
- Mobile: on-screen arrows, jump and ENTER buttons, or tap the ground to walk there.
- Sound is off by default (button in the top bar). Chiptune music and effects are generated in the browser.
- 📷 saves a PNG of the current view. 🏆 shows achievements. Progress is saved in the browser.

## What is inside
- **Origin Hut**: who I am, career road.
- **Voice Lab**: voice agents over PSTN/SIP, WebRTC and WhatsApp, including a lending collections voice pilot. Live pipeline and waveform.
- **Latency Tower**: knowledge-base turn latency cut from 2.13s to 0.87s. Load test of 200 concurrent calls at p95 1.5s (mock model).
- **Eval Arena**: multilingual tool-calling evals in Hindi, Telugu, Tamil and Kannada, plus a "Name that language" quiz.
- **Open Source Dock**: [local-hindi-voice-bot](https://github.com/ByteTrooper/local-hindi-voice-bot).
- **Arcade**: games and hobbies, plus a "Stop at 0.87s" reaction game.
- 12 floating bits to collect, 17 achievements (some hidden), and a few secrets. Happy hunting.

## Tech
One static `index.html`. Canvas 2D for the world (parallax, animated characters, particles, jump physics), plain DOM for the scenes, Web Audio for sound, localStorage for progress. No build step, no dependencies. Hosted on GitHub Pages.

## Note
Load-test numbers labelled "(mock model)" come from simulated load tests, not a production model.

## v4 additions
- Hear Byte say hello in Hindi, Telugu, Tamil or Kannada (short prerecorded clips, generated once with Sarvam Bulbul; no API key on the page).
- Landing and walking dust, a world edge sign, more tiny secrets and 3 new achievements.

## v5 additions
- Three playable levels tied to real work: Pipeline Rush (Voice Lab), Spike Smasher (Latency Tower), Bug Hunt (Open Source Dock).
- Talk to Byte: a chat window that answers from Harshith's resume (keyword answers, no AI model, no API key).
- Quest log, rain and thunder toggle, 7 more achievements.

## v6 additions
- Final boss: the Latency Dragon (button in the finale).
- Project Showcase (🎬): four animated scenes from his real work.
- Day/night toggle (🌗), mic input for Talk to Byte (where the browser supports it).

## v7 additions
- Two NPCs in the village: a wise monk (answers about Harshith from his resume) and a quirky chai vendor. Walk up and press Enter.

## v8 art pass
- Sprites and tiles from Kenney "Pixel Platformer" 1.2 (CC0, https://kenney.nl, https://opengameart.org/content/pixel-platformer-0), embedded in the page.
- v9: night lighting with glows from lamps, windows, Byte and the beacon, fog bands, drifting petals and embers, vignette.
- v10: redesigned detailed building facades (brick, framed windows, awnings, signs, props) and mountain/ridge parallax layers.
- v11: Projects Hall building: cabinets for every public project and game (embedded where allowed, otherwise opened in a new tab). Private repos are not included.
- v12: sprint and double jump, minimap, fast travel, astronaut colour picker, settings with credits, lamp light cones and foreground bushes.
- v12.1: removed foreground bushes.
- v13: menu with card gallery, local bests and bag.
- v14: mobile first layout (portrait and landscape), text menu instead of emoji icons, safe areas, no zoom or scroll gestures.
