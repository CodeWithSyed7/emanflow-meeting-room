# Emanflow Meeting Room

A Zoom-style meeting room page for Emanflow Digital's specialist team.
Four characters sit in tiles, each with their own name, role, picture and voice:

- **Mahnoor** — Chair
- **Zara** — Researcher
- **Ali** — Developer
- **Muskan** — Social Media Specialist

Press **"Meeting Chalayein"** and they speak one by one. The speaking
character's tile lights up with an equalizer animation, and Roman Urdu
captions show what is being said.

## Honest note

This is a **prepared meeting (sequential playback), not a live multi-voice
call**. The voices are pre-recorded audio files embedded in the page.
Nobody is talking live, and the characters do not answer questions.

## How to run it

Open `index.html` in any browser. That is all.

- No build step, no server, no API key needed.
- The audio and images are embedded inside `index.html`, so the single
  file works on its own, even offline after download.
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
The current prepared-playback version needs none of that.

---

Emanflow Digital — Website Development, WhatsApp AI Agents, Social Media
Marketing. Jhelum, Pakistan. Follow @CodeWithSyed786.
