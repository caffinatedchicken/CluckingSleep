# Development status

## 0.5.1 – louder choir, single mantras, own fire layer (2026-12-19)
- Choir about twice as loud (owner: the other layers drowned it).
- Each bija mantra can be chosen alone (LAM, VAM, RAM, YAM, HAM, OM at its own pitch).
- Fire is its own layer, so it can play together with nature: campfire outdoors, fireplace indoors (small room reverb), dying embers. New engine: flickering roar, sap hiss, clustered crackles, log pops with a thump and sparks, settling logs. The nature list's fire uses the same engine.
- Tested headless (t7 + t3/t4/t5), no page errors.

## 0.5.0 – choir and chants (2026-12-19)
- New layer: formant-synthesised voices (several detuned voices through three "mouth" filters) in a generated 5.5 s stone-hall reverb.
- Types: chakra journey (LAM 131 Hz → VAM → RAM → YAM → HAM → OM 220 Hz, 2 min each, then silence; the cue line shows the current chakra), monks OM, AUM with choir, choir AH, throat singing (bandpass sweeping the harmonics).
- Consonants are suggested by the vowel opening up (L/Y from i, V from u, R from e, H with a breath of noise).
- Preset 🕉 Chakra journey. Tested headless (t5/t6 + t3/t4 regression), no page errors.

## 0.4.2 – soft hair to compare (2026-12-19)
- Owner: closer but "not there yet" (the old one sounded like "a man walking on dry leaves eating toast"; 0.4.1 is "hair-ish"). Added **Hair – soft and silky** next to **Hair – crisp scratching** for A/B: denser (3500–7000 clicks/s), more even and darker strand clicks, more silk between the strands, longer and slower motions (3.5–5.5 Hz), and a faint low fingertip touch on each forward motion.
- **Tested in headless Chrome:** no errors. Waiting for the owner's comparison.

## 0.4.1 – hair scratching rebuilt (2026-12-19)
- Owner: "scratching is not good enough" (rest good). Cause: it was shaped noise → sounded like hiss. Now: a bank of 48 pre-rendered finger motions, each a burst of hundreds of tiny sharp clicks (hair strands rubbing; Poisson density 900–2800/s, denser mid-motion, occasional louder strand) + a little "fur", high-passed; played as **back-and-forth scratches at 5–8 Hz**, the forward motion brighter than the return, with a 6 mm positional shift between directions. Single-ear clusters or bursts travelling over the head.
- Checked repos the owner found: deep-asmr/DeepASMR – 3-day hackathon GAN on crawled YouTube audio, no licence, no hair category → nothing usable.
- **Tested in headless Chrome:** no errors. **Owner listened (11:50): "significantly better – can hear the hair now".**

## 0.4.0 – closer, slower, less predictable + your own sound (2026-12-19)
- ASMR tuned after what makes good ear-to-ear videos work (owner's reference: binaural "ear" ASMR): sources now 12–19 cm from the head centre (just outside the ear) instead of 20–30 cm; a low-shelf "proximity" warmth on the ASMR bus; hair strokes in two layers (crisp nails 5–8 kHz + softer scalp body 2–3 kHz, dense and sparse grain textures); phrases either stay by one ear and swell/fade, or **travel slowly from one ear over the top of the head to the other**; pauses mostly short, 20 % long expectant silences.
- New: **Slow scalp massage**.
- New: **Your own sound** – pick an audio file; it stays on the machine (decoded locally, never sent). *Endless* mode finds the separate sounds (onset detection on a 10 ms energy envelope) and shuffles them forever at random spots close to the head; *loop* mode plays it as is. Synthetic ASMR pauses while your own sound shuffles. Volume follows the ASMR slider.
- **Tested in headless Chrome:** every ASMR type, own file (test clip: 8 pieces found), loop/shuffle switching, restart, full regression – no errors. Not yet listened to.

## 0.3.0 – ASMR close to the ear (2026-12-19 morning)
- New layer **ASMR – close to the ear** with hair scratching (grain-textured strokes, 3.2–5.8 kHz, in groups of 2–5, owner's trigger), finger tapping (decaying wood-like tones + click), soft brush (pink-noise swishes crossing the head) and pencil writing. Placed with the browser's **HRTF 3D panner** 0.2–0.3 m from the head and moving during each stroke. Preset **Morning ASMR**. Mouth sounds deliberately not synthesised.
- **Tested in headless Chrome:** all four ASMR types while playing, the new preset, everything else as before – no errors. Not yet listened to.

## 0.2.0 – better engine (2026-12-19)
- Organic "drift" control signals (smoothed random, looped) replace sine LFOs for forest gusts, tunnel howl, fire flicker and castle wind.
- Ocean: crest brightens with the swell (low-pass follows it); lapping/storm get an extra irregular swell; calm waves stay breath-synced.
- Rain: Poisson-timed droplets (short decaying tones + tick, panned) on top of the hiss; roof drops lower and longer.
- Birds: phrases of 2–6 chirps with sin² envelope, pitch sweep, vibrato and a soft 2nd harmonic.
- Thunder: 2–4 overlapping bursts, the first strongest – rolling instead of one boom.
- Ideas from Ambient Sound Mixer (MIT), credited in README; own implementation.
- **Tested in headless Chrome:** load, play, all ocean/rain/nature types, presets, pickers, language, stop – no errors.
- **Listened to by the owner (00:55):** works and sounds good overall; the hum (Cluck Tuning) and the castle drips are favourites ("would suit a good LitRPG"). **Fireplace lacks a real fire feel** – to improve.

## 0.1.4 – fix (2026-12-19)
- 0.1.2/0.1.3 did not start: `SEL` was used before it was declared → script stopped at load, page showed no texts and nothing reacted (found by the owner, 00:36). Fixed.
- **Now tested in headless Chrome (Playwright):** load without errors; play; every ocean, rain and nature type switched while playing; all presets; frequency pickers; language switch; stop. Not yet listened to by a person.

## 0.1.3 – go nuts (2026-12-19)
- Nature and places adds: cars driving by (frequent passes with tyre hiss, left↔right), crackling fireplace (low rumble + random crackles and pops), castle stone hall (wind through a generated 3.2 s stone-hall reverb + echoing drips), summer night crickets, spaceship engine room (deep rumble + beating 50 Hz hum + air), purring cat (26 Hz purr with slow breathing). All synthesised.
- **Verified:** syntax only (and it did not start – see 0.1.4).

## 0.1.2 – more places (2026-12-19)
- Ocean: calm waves (breath-synced, egg follows), lapping at the shore, storm at sea. Rain: light, heavy, on the roof, with thunder (random low bursts every 22–60 s, panned). New layer **Nature and places**: forest (wind in leaves + synthesised bird chirps), waterfall, wind howling in a tunnel (high-Q band-pass with wandering frequency and gusts), distant city at night (low rumble + cars passing left↔right). All generated; no recordings.
- Breathing cue shown only for calm waves. Hen Nap preset now has forest + birds.
- **Verified:** syntax only – needs a listen on Windows and Android.

## 0.1.1 – known frequencies (2026-12-19)
- Pickers for frequencies people experiment with: Δ 2/4/6/7.83 (Schumann)/10/14/40 Hz; base tones 111, 136.1 ("Om"), solfeggio 174–528, 432 Hz. Base tone range up to 600 Hz, Δ in 0.01 Hz steps. Neutral note in both languages: most claims about them are undocumented.
- **Live (GitHub Pages) since 2026-12-19 00:17**, opened by the owner on Windows.

## 0.1 – first version (2026-12-19)
- Web Audio app: ocean (brown noise, low-passed, breathing LFO), rain (high-passed white), noise bed (brown/pink/white), soft pad (A1–E2–A2–E3), two binaural layers with staged glides, Cluck Tuning drone (120/240/360 Hz with slight vibrato), compressor on the sum, sleep timer, egg-scale presets, DA/EN, settings in localStorage.
- Origin: a 2-minute Python prototype ("Hen Zen demo") the owner liked; then this browser version.
- **Verified:** script syntax only. **To test:** desktop browser + Android phone (screen lock behaviour), loop seams of the noise buffers, timer fade.
