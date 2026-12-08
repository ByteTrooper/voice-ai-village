# CONTEXT: Voice AI Village

Written for an AI reviewer (e.g. Claude) picking this project up cold.

## What this is
An interactive portfolio for Harshith C, an AI backend engineer who builds voice agents (STT/LLM/TTS, SIP/WebRTC, Indic languages). Instead of a plain résumé page, visitors walk a small pixel village with Byte, a robot voice agent who lost his chips. Each building is a project: enter it, collect its chip, find hidden things, light the beacon.

Live: https://bytetrooper.github.io/voice-ai-village/ (GitHub Pages from `main`). Code: this repo, one file: `index.html` (~210 KB, no build step, no dependencies except optional models loaded from a CDN).

## Why it exists
Harshith wanted a portfolio that shows how he thinks and builds, not just lists skills: something memorable to share with recruiters and founders. The content (projects, numbers) is real; where a number comes from a simulated test it is labelled "(mock model)".

## How it is built
- Canvas 2D world (parallax, sprites from Kenney "Pixel Platformer", CC0, embedded as data URLs), DOM modals for scenes, Web Audio for chiptune and effects, localStorage (`vav1`) for progress.
- Mini-games tied to real work: Pipeline Rush, Spike Smasher, Bug Hunt, Latency Dragon boss, reaction game.
- Talk to Byte: a chat answering from résumé facts. Default is a keyword bot (`KB` array).
- v14: mobile-first layout, text menu, touch controls.
- v15: opt-in tiny on-device AI via Transformers.js (jsDelivr CDN): (1) all-MiniLM-L6-v2 q8 (~25 MB) matches questions by embedding similarity to the KB answers and a few example phrasings; below 0.35 cosine it falls back to keywords. (2) Whisper tiny.en (~40 MB) transcribes 5 s of mic audio in-browser. Nothing is sent to a server.
- v15.1: loading screen, and the render loop now catches per-frame errors (before, one exception killed world drawing permanently, leaving the UI alive over a blank canvas). After 20 consecutive errors it shows the error text with Reload / Reset buttons.

## Decisions and tradeoffs
- Single static file: easy to host and edit, but the file is large and the script is long and dense. A split into modules would help reviewers.
- AI features are opt-in and lazy so first load stays small and the page works offline of the CDN.
- Chose embeddings over a tiny chat LLM: far smaller, predictable, no hallucinated claims about the owner. A tiny LLM (e.g. SmolLM2-135M via WebGPU, 100+ MB) was considered and not built.
- Sound off by default; progress saved locally only.

## What was tested
- Headless Chrome on the live page: loads and renders fresh, and with a fully-completed save, at 900, 1300 and 1920 px widths; no JS errors.
- AI brain self-test (`#aitest` in the URL): on-topic questions scored 55-77% and matched the right answer; an off-topic question scored 8% and fell back.
- Failure injection: transient render errors recover; persistent errors show the error screen.
- Phone emulation (iPhone UA, 390x844 and 844x390): layout, controls, chat modal and building modals fit.
- NOT tested: Whisper ears with a real mic, real touch/iOS Safari audio, frame rate on a real phone. A user once reported a blank canvas after v15; the cause was never reproduced (the loop fix above is the likely remedy).

## Known issues / weak spots
- Dense one-file code, little structure, no automated tests.
- Semantic chat covers only about a dozen answers; threshold 0.35 was picked by hand.
- Models depend on the jsDelivr CDN and a pinned Transformers.js version (3.5.1).
- Landscape phones: the intro dialog covers much of the screen until dismissed.
- Accessibility (screen readers, keyboard-only in modals) is weak.

## What review is wanted
1. Bugs and robustness: anything that can blank or freeze the page; mobile touch behaviour.
2. Code quality: propose a sensible split or cleanup without breaking the single-file deploy.
3. The AI features: better retrieval (more phrasings, threshold), safer fallbacks, a small and worthwhile addition.
4. Game feel, performance on low-end phones, accessibility.
Keep it free to run (no paid APIs, no keys on the page) and keep the owner's facts accurate; do not invent claims about him.
