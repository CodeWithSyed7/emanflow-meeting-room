<h1 align="center">Emanflow Meeting Room</h1>

<p align="center"><strong>A Zoom-style AI team meeting room in a single HTML file — four specialist characters, each with their own name, role, picture and voice, speaking one by one with captions.</strong></p>

<p align="center">Multi-agent meeting UI · Virtual team meeting · AI characters with voice · No API key · Works offline</p>

Four characters sit in tiles, like a video call:

- **Mahnoor** — Chair
- **Zara** — Researcher
- **Ali** — Developer
- **Muskan** — Social Media Specialist

Press **"Meeting Chalayein"** and they speak one by one. The speaking
character's tile lights up with an equalizer animation, and Roman Urdu
captions show exactly what is being said. A side panel shows the meeting
topic, elapsed/remaining time for the 5-minute meeting, and the decision.

## Features

- Four character tiles with names, roles and speaking highlight
- Pre-recorded voice for every character, matched to their own name/role
- Roman Urdu captions synced with the speaking character
- Glassmorphism design over a flower background, water-ripple click effect
- Audio preloads first, so playback does not cut on slow networks
- Single file: audio and images embedded, works offline after download
- No build step, no server, no database, no API key
- Mobile-friendly, plain HTML/CSS/JavaScript, easy to read and edit

## Honest note

This is a **prepared meeting (sequential playback), not a live multi-voice
call**. The voices are pre-recorded audio files embedded in the page.
Nobody is talking live, and the characters do not answer questions.

## How to run it

Open `index.html` in any browser. That is all.

- To put it online, upload `index.html` to any static hosting
  (for example Vercel, Netlify or GitHub Pages).

## Code

Plain HTML, CSS and JavaScript in one file, kept easy to read and edit:

- CSS variables at the top control the colours.
- The character list and captions are plain JavaScript objects.
- Playback preloads all audio first, then plays the segments in order:
  Mahnoor intro, Zara, Ali, Muskan, Mahnoor decision.

## Making a new meeting

1. Record or generate one audio file per character.
2. Replace the embedded audio and caption text in `index.html`.
3. Keep each character's audio matched to their own name and role.

## Live voices (future idea)

A live version where characters answer in real time would need extra
services: a speech-to-text service, an AI model API, and a text-to-speech
API for four different voices. Those need API keys and cost money per use.
The current prepared-playback version needs none of that. Any future API
key must stay server-side, never in browser code or a public repo.

---

Built by **Syed Eman (CodeWithSyed786)** — Emanflow Digital: Website
Development, WhatsApp AI Agents, Social Media Marketing. Jhelum, Pakistan.
Portfolio: https://codewithsyed786-official.vercel.app
