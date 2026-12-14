# Charm Games

A games launcher for the **Muse Charm** — one space holding 30 small games for young kids, built to the Charm's 480×480 round-cornered screen, its sensors, and its quirks.

The live space is a Muse Space (slug `charm-games`). This repo holds:

- **`GETTING-STARTED.md`** — **start here if you want to build something similar.** A step-by-step path from an empty space to a working launcher, a copy-paste starter skeleton, and the pitfalls table that will save you the debugging we already did.
- **`charm-games.html`** — a self-contained snapshot export of the live space. Open it in any browser to play all 30 games (sensor games need a device with motion sensors; everything else works with mouse/touch). Kept fresh: re-exported and pushed whenever the live space changes — see [ACCESS.md](ACCESS.md).
- **`AGENTS.md`** — the full reference: every Charm platform rule, the sensor/audio/touch patterns that actually work on the hardware, and the kid-game design principles behind these games.
- **`ACCESS.md`** — how the live space is reached on the Charm, and the freshness procedure for this repo.

## The games

| # | Game | Player | Idea |
|---|------|--------|------|
| 1 | Whoopee Cushion | both | A very realistic cushion; sit on the Charm (motion trigger) or tap — real recorded fart sounds |
| 2 | Flappy Lotto | 5-year-old | Flappy-style flight, tuned floaty and forgiving for a 5-year-old |
| 3 | Magic 8 Ball | both | Shake or tap for an answer; answers are spoken in a bundled recorded voice (the Charm has no text-to-speech) |
| 4 | Simon | 5-year-old | Classic colour-and-sound memory sequence |
| 5 | Shake Dice | both | Shake the Charm, dice tumble |
| 6 | Whack-a-Mole | both | 30-second rounds with a gentle difficulty ramp |
| 7 | Coin Toss | both | Flip a coin, big and simple |
| 8 | Lightsaber | both | Tap the saber to ignite; synthesized hum, swing whooshes, and clash bursts from the gyro |
| 9 | Reaction Timer | 5-year-old | Wait for green, tap fast |
| 10 | Little Garden | 5-year-old | Plant, water, grow, harvest — no fail state |
| 11 | Tamagotchi | both | A pocket pet with feed/play/clean/sleep and a hat shop; in the live space it shares state with the standalone Tamagotchi space |
| 12 | Bubble Pop | both | Tap the bubbles |
| 13 | Monster Truck Bounce | 3-year-old | Hold to drive, release to slow; jumps, ramps, and crushable cars/crates/barrels |
| 14 | Trash Truck | 3-year-old | Drive stop to stop, line up, LIFT the can; after 6 houses, a player-triggered dump finale at the transfer station |
| 15 | Car Wash | 3-year-old | Soap, scrub (drag the sponge — mud comes off where you rub), rinse (drag the hose), shine |
| 16 | Fireworks Show | both | Tap the sky for bursts, long-press for bigger ones, shake for the grand finale |
| 17 | Make Ten | 5-year-old | Catch falling numbered pieces in a bucket to build a target sum; overshoot and the sum starts over |
| 18 | Doodle Pad | both | Chunky bright finger drawing; shake to clear, Etch A Sketch-style |
| 19 | Hot Potato | family | Pass the Charm while the music plays; it pops on a random hidden timer |
| 20 | Freeze Dance | family | Dance while the music plays; freeze when it stops — the motion sensor judges both |
| 21 | Little Driver | 3-year-old | A puttering truck drives itself; the player steers by tilting the Charm through signposted bends — miss one and it's a funny grass rumble, never a fail; honk at roadside animals, arrive at a beach picnic |
| 22 | Fire Truck Rescue | 3-year-old | The truck drives itself to houses with friendly flames; hold the giant SPRAY button to sizzle them out (they pause, never regrow), mash the WEE-WOO siren, rescue the roof cat down the ladder |
| 23 | Train Driver | 3-year-old | Giant GO/STOP button and a mashable WHISTLE; stop in the glowing zone at each station to board waving animals — blow past and they just wave; picnic party at the end of the line |
| 24 | Little Pilot | 3-year-old | Tilt-steer a propeller plane through rainbow rings and poofy clouds (same steering as Little Driver); giant LOOP-DE-LOOP button; sunset landing on a star-lined runway |
| 25 | Ice Cream Truck | 3-year-old | The truck jingles itself to each customer, who shows a thought bubble with the treat they want — tap the matching picture to serve them (2 choices, then 3); wrong taps just wiggle |
| 26 | Frog Pad Hop | 3-year-old | Tap a lily pad to hop the frog to it; tapping water just splashes and resets to the takeoff pad, and random flies appear for a tongue grab |
| 27 | Digger Bucket | 3-year-old | A dig hole that fills the screen top to bottom — scoop through layered dirt and uncover treasures in the bottom band |
| 28 | Blastoff Rocket | 3-year-old | Hold to charge, release to launch straight up through clouds, the Moon, and stars; tilt left/right to steer through four golden rings and land upright on the planet — no fail, missing a ring just means no chime |
| 29 | Spider Swing | 3-year-old | A spider hero auto-swings on webs across a sunset city; tap to let go and arc through the air, tap again to shoot a new web early, and a web catches him automatically if he waits too long — stars to collect, rooftop kittens to rescue, no fail |
| 30 | Race Car | 5-year-old | Top-to-bottom scrolling road; tilt left/right to steer through S-curves and stay on the road, hold the GAS and BRAKE pedals to speed up and slow down — start-lights countdown, stars, cones, puddles, a friendly rival, and a chequered finish; grass only rumbles and slows you |

## Building a similar space

Follow [GETTING-STARTED.md](GETTING-STARTED.md) — it walks the whole build in order and includes a starter skeleton you can copy. Keep [AGENTS.md](AGENTS.md) open beside it as the reference. The short version: design for the safe box inside a 480×480 squircle, route *all* audio through one master gain (the Charm's hardware volume buttons don't affect Web Audio), never rely on text-to-speech (there isn't any), treat drag as the fragile input and taps/holds/buttons as the reliable ones, and verify every game state with clipped screenshots and probes — then still expect the real hardware to teach you something the preview couldn't.
