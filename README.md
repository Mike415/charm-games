# Charm Games

A games launcher for the **Muse Charm** — one space holding 21 small games for two kids (ages 3 and 5), built to the Charm's 480×480 round-cornered screen, its sensors, and its quirks.

The live space is a Muse Space (slug `charm-games`). This repo holds:

- **`charm-games.html`** — a self-contained snapshot export of the live space. Open it in any browser to play all 21 games (sensor games need a device with motion sensors; everything else works with mouse/touch). Kept fresh: re-exported and pushed whenever the live space changes — see [ACCESS.md](ACCESS.md).
- **`AGENTS.md`** — everything an agent (or a person) needs to build a similar space: the Charm platform rules, the sensor/audio/touch patterns that actually work on the hardware, and the kid-game design principles behind these games.
- **`ACCESS.md`** — how the live space is reached on the Charm, and the freshness procedure for this repo.

## The games

| # | Game | Player | Idea |
|---|------|--------|------|
| 1 | Whoopee Cushion | both | A very realistic cushion; sit on the Charm (motion trigger) or tap — real recorded fart sounds |
| 2 | Flappy Lotto | Jordan | Flappy-style flight, tuned floaty and forgiving for a 5-year-old |
| 3 | Magic 8 Ball | both | Shake or tap for an answer; answers are spoken in a bundled recorded voice (the Charm has no text-to-speech) |
| 4 | Simon | Jordan | Classic colour-and-sound memory sequence |
| 5 | Shake Dice | both | Shake the Charm, dice tumble |
| 6 | Whack-a-Mole | both | 30-second rounds with a gentle difficulty ramp |
| 7 | Coin Toss | both | Flip a coin, big and simple |
| 8 | Lightsaber | both | Tap the saber to ignite; synthesized hum, swing whooshes, and clash bursts from the gyro |
| 9 | Reaction Timer | Jordan | Wait for green, tap fast |
| 10 | Little Garden | Jordan | Plant, water, grow, harvest — no fail state |
| 11 | Tamagotchi | both | A pocket pet (Lotto) with feed/play/clean/sleep; session-only state |
| 12 | Bubble Pop | both | Tap the bubbles |
| 13 | Monster Truck Bounce | Connor | Hold to drive, release to slow; jumps, ramps, and crushable cars/crates/barrels |
| 14 | 20 Questions | Jordan | The game thinks of an animal/vehicle/food; 70 questions' worth of logic in a 118-item bank |
| 15 | Trash Truck | Connor | Drive stop to stop, line up, LIFT the can; after 6 houses, a player-triggered dump finale at the transfer station |
| 16 | Car Wash | Connor | Soap, scrub (drag the sponge — mud comes off where you rub), rinse (drag the hose), shine |
| 17 | Fireworks Show | both | Tap the sky for bursts, long-press for bigger ones, shake for the grand finale |
| 18 | Make Ten | Jordan | Catch falling numbered pieces in a bucket to build a target sum; overshoot and the sum starts over |
| 19 | Doodle Pad | both | Chunky bright finger drawing; shake to clear, Etch A Sketch-style |
| 20 | Hot Potato | family | Pass the Charm while the music plays; it pops on a random hidden timer |
| 21 | Freeze Dance | family | Dance while the music plays; freeze when it stops — the motion sensor judges both |

## Building a similar space

Read [AGENTS.md](AGENTS.md). The short version: design for the safe box inside a 480×480 squircle, route *all* audio through one master gain (the Charm's hardware volume buttons don't affect Web Audio), never rely on text-to-speech (there isn't any), treat drag as the fragile input and taps/holds/buttons as the reliable ones, and verify every game state with clipped screenshots and probes — then still expect the real hardware to teach you something the preview couldn't.
