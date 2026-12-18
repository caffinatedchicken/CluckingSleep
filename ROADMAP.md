# Roadmap

## Next (planned 2026-12-19)
- **Better fireplace** (owner: "lacks fire vibe"): low roar/whoosh that breathes (band-passed brown ~150–400 Hz with drift), soft gas hiss (4–8 kHz), crackles in clusters instead of single clicks, an occasional log settling (low thump + rustle), and a few sharp pops.
- **3D sound around the head** – Web Audio HRTF panner: birds above, drops around, thunder far away, cars passing around you, cat close by. (Inspired by auto-asmr, GPLv3.)
- **ASMR category** – generated: hair/scalp scratching (first – owner's trigger), tapping, brushing, pencil writing, bubbling stream. Mouth sounds are not synthesised (they sound artificial) – use your own files.
- **Import your own audio** – drag a file in; it stays on your machine (never uploaded); loops or plays once, with the soundscape and sleep timer around it.
- **Audiobook scenes** – Dungeon (castle drips + torch crackle + low drone, no binaural – for LitRPG), Campfire in the forest, Stormy night, Spaceship. Kept low under the narrator.

## Later
- **Soundscape that follows the book**
  1. *Cue file* next to the book, like subtitles: `00:12:30 castle` – Hen Zen crossfades scenes in time with playback; files can be shared.
  2. *Chapter titles* – when chapters have descriptive titles ("The Dungeon", "Storm over the Pass"), a keyword table (Danish + English) picks the scene per chapter. Only works when titles say something; "Chapter 12" falls back to the user's default scene. Natural home: an app that already plays Audiobookshelf and knows the chapters (e.g. MANTRA).
  3. *Automatic* – local speech-to-text (e.g. Whisper on your own machine) listens and switches on words like castle/forest/rain. Most magical, least reliable, heaviest.
- **Near-ear voice layer** – your own recordings placed close to the ear and moving between the ears, possibly reusing auto-asmr's WebAssembly engine (GPLv3; KU100 data CC BY 4.0, with credit).
- **Shareable sessions** – stages, frequencies and layers as small files people can share freely (instead of paid "packs").
- **Friendly thanks after a session** – "Have a nice day 🐔 – buy the hens tea and cheese doodles, 5 kr", at most weekly, never during or after a sleep-timer fade, "don't show again" means forever.
- **Android** – F-Droid (free, no ID needed); Play Store only if/when possible.
