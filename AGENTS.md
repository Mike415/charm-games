# AGENTS.md — building a games space for the Muse Charm

Instructions and hard-won platform facts for an agent building a Charm games launcher like this one. Everything here was learned by building 30 games and testing them on real hardware; where a fact is device-verified it says so. New to this? [GETTING-STARTED.md](GETTING-STARTED.md) turns this reference into a step-by-step build order.

## Deliverable shape

- Build **one Space** (static web artifact) that contains a launcher view plus one view per game. Cross-space launching from inside a space is not reliable on the Charm, so keep games as views inside the single space; structure the code so a game *could* be split into its own space later.
- **Never** deliver a game as an in-chat widget — widget taps are unreliable on the Charm.
- The launcher is a scrollable list. Rows may scroll into the curved corners (see safe-box rule), with per-row insets that follow the corner curve.
- Launcher layout that works for small hands: tall rows (~104px) with big icons (~76px), the title scrolls away so the list owns the full height, and the volume control lives on a slim vertical rail pinned to the right edge (speaker icon, +/− buttons, level dots) so it never eats vertical space. Rows reserve the rail's strip so labels never slide under it.
- A game view can call another space's published actions for shared state (here, the Tamagotchi view reads/writes the standalone Tamagotchi space's backend, so care persists across spaces). Verify the round-trip on the real device — an audit sandbox may block cross-space routes even when the device allows them, and the view must show an honest offline/retry state rather than invented numbers if the call fails.

## Display rules

- Viewport is **480×480 CSS px** (panel 466×466 physical, ~330 ppi). Never hard-code `width=480` in a meta viewport.
- The screen is a **squircle with 144px corner radius**, hardware-clipped. Backgrounds go edge-to-edge; do **not** round the stage yourself.
- **Safe box: inset 48px** (x and y from 48 to 432). All readable text, scores, and primary controls live inside it.
- **Camera keep-clear zone: x 176–304, y 0–64** (teardrop cutout at top centre). Never draw a fake lens. Any border/frame crossing top-centre counts as a frame and must dip as a teardrop.
- Full-width elements are only safe between **y 144 and y 336**.
- Overflow, chrome, and scenery **may** extend outside the safe box if shaped by the corner curve. Inset at distance `d` from a corner: `144 − √(144² − (144−d)²)` (d=20 → 71px, d=40 → 44px, d=60 → 27px, d=80 → 15px, d≥144 → 0).
- Tap targets **≥48px**. Type floors: labels 13px, body 17px, values 28px, hero 48px.
- Use **true black `#000`** backgrounds (AMOLED). The panel shifts browns pinker and greens tealer — final colours need an on-device check.
- Mandatory: `<meta name="color-scheme" content="dark only">` plus matching CSS, or the WebView auto-darkens your colours.

## Sensors

- Available: Accelerometer / Gyroscope / Orientation via the Generic Sensor API at 60Hz, `navigator.getBattery()`, Pointer Events, AudioContext. **No ambient light sensor is exposed.**
- **`speechSynthesis` does not exist on the Charm** (device-verified). If a game needs a voice, record the clips with TTS ahead of time, bundle them as assets, and play them through the audio engine.
- Sensors read **zero until the first touch**. Every sensor game needs the **Start Sensors pattern**: a big button (≥52px) at the top of the view inside the safe zone ("▶ Start Sensors — tap to wake"). Its tap re-kicks the sensors and unlocks audio. Hide it when readings are **fresh** (arrived within ~2s). Liveness = freshness, never a first-reading latch. Run an rAF watchdog that restarts stalls (~3.5s), and retry on `pageshow` / `focus` / `visibilitychange`. Legacy `devicemotion` listeners in `<head>` are a backup only.
- Tilt math: `pitch = atan2(ay, √(ax²+az²))`, `roll = atan2(ax, √(ay²+az²))`. Never `atan2(ax, az)`. Complementary filter alpha 0.90 (pitch uses gyro.x with sign −1, roll uses gyro.y with +; drop to 0.80 per-axis when |accel − filtered| > 6°). Gyro is rad/s; × 180/π for °/s.
- **Shake**: acceleration magnitude > ~26 m/s², debounced ~450ms.
- **Tilt steering convention** (Little Driver, Little Pilot, Race Car, Blastoff Rocket all share it): tilt left = move/turn left, tilt right = right, ~3° dead zone, full lock ~30°, slow recentring, plus an on-screen lean/steering indicator so the mapping is visible. If sensors aren't live, the game still plays straight — never block on tilt.
- **Movement judging** (Freeze Dance): judge dancing/stillness by acceleration-*vector change* plus gyro rotation, never by total magnitude vs gravity alone — smooth swaying reads as "standing still" under magnitude-only judging. Give a settle grace (~650ms) before judging a freeze.
- **Keep-awake**: hold a Screen Wake Lock (`navigator.wakeLock.request('screen')`, feature-detected) while the space is open — hands-free games (tilt steering, dancing, sit-triggered pranks) get no touches, so the device sleeps mid-game otherwise. Re-acquire on visibilitychange / pageshow / focus; the OS releases the lock when the page hides, which is correct — don't fight it. Whether the lock beats the device's covered/proximity sleep is untested; idle timeout is the sure win.
- A sit/impact trigger (Whoopee Cushion) that worked on-device: impact threshold ~17.5 m/s² plus a jerk trigger (+7 m/s² per 100ms) and spike-then-settle detection, armed-only firing, ~900ms cooldown. Expect false fires while the device is carried; that's the accepted trade-off for sensitivity.

## Audio

- **Web Audio ignores the device's hardware volume buttons** (device-verified). Route *every* sound through a single master `GainNode`, and ship an in-app volume control. This build uses steps 0/20/45/70/100%, default 45%, persisted in localStorage. Audit that nothing bypasses the master gain.
- The Charm's small speaker distorts easily: for speech clips, **attenuate only, never boost** when normalizing, and cap the master ceiling for speech (this build maps 100% volume to a 0.75 gain ceiling for the 8 Ball voice, after boosted clips distorted on-device even though the source files measured clean).
- The clipping risk is not just speech: synthesized effects (a coin clink, a flip whoosh) can sound harsh/clipped on the small speaker even through the master gain. Turn effects down **at the source**, and check for a sound accidentally triggered twice at once — a doubled landing chime was half the harshness in one game here.
- Synthesized Web Audio is fine for effects (ignition hiss, hums, whooshes, pops). Real recordings beat synthesis for organic sounds (the fart sounds are CC0 Freesound recordings, rotated randomly with ±8% playback-rate variation).

## Touch — the fragile input

- Taps, holds, and buttons are reliable. **Drag is not**, and needed a dedicated fix at the touch level: on every drag surface set `touch-action: none`, track by `pointerId` with pointer capture, and use coalesced pointer events for smooth strokes. Give drag targets generous grab areas.
- Constrained 1-D drags (a bucket sliding on its rail) work well once the fix is in. Free-form 2-D drags (a sponge) work with the same fix but verify on-device — headless probes passed drags that the real panel still fumbled before the fix.
- Design toddler games on taps/holds/buttons first; add drag only where it's the point of the game (drawing, scrubbing, sliding a bucket).
- **Hold pedals work**: giant hold-to-press buttons in the bottom corners (Race Car's GAS/BRAKE) with per-`pointerId` tracking, so a second contact can brake while the first still holds gas, and tilting works at the same time. Release = coast; the game must never require two simultaneous holds to make progress.

## Kid-game design principles (ages 3 and 5)

- **Age 3:** no fail state, no timers, no reading. Pure cause-and-effect, huge targets, every action rewarded with sound and motion. Progress never goes backwards; mashing eventually succeeds.
- **Age 5:** light challenge is fine — memory sequences, counting, early addition. Prefer reversible mistakes; where a reset is the lesson (Make Ten's overshoot rule), make it friendly and instant, with no lives or penalty beyond retrying.
- Sounds for everything, all through the master gain. Vibration via `navigator.vibrate()` works — guard every call.
- `localStorage` only inside try/catch. Session-only game state is acceptable if you say so; don't silently imply persistence.
- **The auto-save pattern** (Spider Swing): the game plays itself by default (auto-swinging), one tap is the only decision (let go), a second tap acts early (shoot a new web), and if the player waits too long the game catches them automatically. One simple action, perfect timing rewarded, waiting never punished — and a hands-off run should loop safely forever. Test exactly that: 90 seconds of no input.
- **Rubber-band rivals**: a race opponent that keeps pace and always lets the kid finish first feels like a real race with no losing. Honks and near-misses sell it.
- Keep characters generic (a red-and-blue spider hero, not a licensed likeness) if the source will ever be shared publicly — and scrub personal names from comments too, since comments ride along in any exported snapshot.

## Verification standard

- Screenshot **every game's key states** at 480×480 with `clip-path: inset(0 round 144px)` applied, and eyeball them.
- Probe interactions headlessly (buttons move things, overshoots reset, timers fire, vibration is called). Use simulated **touch** drags, not mouse drags, for drag games.
- Console must be clean.
- Then say plainly what only the real device can judge: sensor feel and thresholds, speaker quality, drag feel, fit and colour. Headless success is not "fixed" — the device is the verdict.

## Facts about reaching the space on-device

- Asking the assistant on the Charm to *open* a space does not open it or add it to the tray. Asking for a **link/card** shows it in the dropdown, and tapping it opens the space.
- A sidebar pin does not surface in the Charm tray rail.
