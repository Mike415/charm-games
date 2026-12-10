# Getting started — build your own Charm games launcher

You want a little games space for the Muse Charm like this one. This guide is the path we wish we'd had: the order to build in, a starter skeleton to copy, and the table of traps that cost us the most time. The full rulebook lives in [AGENTS.md](AGENTS.md) — treat this file as the walkthrough and that one as the reference.

## What you're building

One static web **Space** (a single HTML app) containing:

- a **launcher view** — a scrollable list of games, and
- **one view per game**, shown/hidden inside the same page.

That's it. Don't split games into separate spaces: launching *between* spaces from inside a space isn't reliable on the Charm. One space, many views, and structure each game as its own module so you *could* split it later.

First, play the thing you're copying: open [`charm-games.html`](charm-games.html) in any browser. Everything except the motion-sensor games works with a mouse.

## The five platform facts that bite everyone

Learn these before writing code; each one cost us a debugging round.

1. **The screen is a 480×480 squircle** (144px corner radius, hardware-clipped) with a camera teardrop at top-centre. Keep everything readable inside the **safe box** (inset 48px on all sides) and never put anything important at x 176–304, y 0–64.
2. **There is no text-to-speech.** `speechSynthesis` doesn't exist on the device. If a game talks, record the clips beforehand (any TTS tool), bundle them as files, and play them like any other sound.
3. **The hardware volume buttons do not affect Web Audio.** Every sound must run through one master gain node *you* control, with an in-app volume control. No exceptions — audit for bypasses.
4. **Sensors read zero until the first touch.** Every sensor game needs a big "Start Sensors" button whose tap wakes the sensors and unlocks audio. Judge sensor liveness by *freshness* (a reading in the last ~2s), never by "got one once."
5. **Drag is the fragile input.** Taps, holds, and buttons just work. Drag needs `touch-action: none`, pointer capture, and per-pointer tracking — and even then, verify it with a real finger on the real device.

## Build order

Don't build 20 games. Build one game *well*, five times, in this order:

1. **Shell + launcher + one tap game.** Coin toss, bubble pop — anything tap-only. Get view switching, the safe box, and the launcher scroll right. Screenshot it at 480×480 with the squircle clip (`clip-path: inset(0 round 144px)`) and eyeball it.
2. **The audio engine.** One `AudioContext`, one master `GainNode`, a persisted volume setting, one synthesized beep/blip helper. Every later sound goes through it. This is 30 lines and it's the highest-leverage code in the project.
3. **A sensor game with the Start Sensors pattern.** Shake dice is the ideal second game: shake detection (acceleration magnitude > ~26 m/s², debounced ~450ms) plus the wake button, freshness check, and a watchdog that restarts stalled sensors.
4. **A canvas game.** A simple catcher or pop game teaches the game loop, edge-to-edge scenery (scenery *may* leave the safe box; scores and controls may not), and the corner-curve insets for anything that scrolls into the corners.
5. **Then grow one game at a time.** Each new game: build → screenshot every key state → probe the interactions (buttons move things, timers fire) → put it on the real Charm and watch a kid play it. The device will teach you something the preview couldn't, every time.

## Starter skeleton

Copy this as your starting point. It has the dark-only colour scheme (without it the WebView "helpfully" darkens your colours), the safe box, a two-game launcher, view switching, the master-gain audio engine, and the Start Sensors button pattern.

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="color-scheme" content="dark only">
<style>
  :root { color-scheme: dark only; }
  * { box-sizing: border-box; margin: 0; }
  body { background: #000; color: #fff; font-family: system-ui, sans-serif;
         width: 100vw; height: 100vh; overflow: hidden; }
  .stage { position: absolute; inset: 48px; }        /* the safe box */
  .view { display: none; height: 100%; }
  .view.on { display: block; }
  .row { display: flex; align-items: center; gap: 16px; width: 100%;
         min-height: 84px; margin-bottom: 12px; border-radius: 24px;
         background: #1c1c22; border: 2px solid #33333d; color: #fff;
         font-size: 26px; padding: 0 20px; }
  .big { min-height: 64px; font-size: 24px; border-radius: 20px;
         background: #2b6cb0; color: #fff; border: none; padding: 12px 20px; }
  .back { min-height: 52px; font-size: 20px; }
  #launcher { overflow-y: auto; height: 100%; }
</style>
</head>
<body>
<div class="stage">

  <!-- Launcher -->
  <div class="view on" id="view-home">
    <div id="launcher">
      <button class="row" data-go="coin">🪙 Coin Toss</button>
      <button class="row" data-go="dice">🎲 Shake Dice</button>
    </div>
  </div>

  <!-- Coin Toss -->
  <div class="view" id="view-coin">
    <button class="big back" data-go="home">← Games</button>
    <div id="coinFace" style="font-size:120px; text-align:center; margin-top:40px;">🪙</div>
    <button class="big" id="flipBtn" style="width:100%; margin-top:32px;">FLIP</button>
  </div>

  <!-- Shake Dice -->
  <div class="view" id="view-dice">
    <button class="big back" data-go="home">← Games</button>
    <button class="big" id="sensorBtn" style="width:100%;">▶ Start Sensors — tap to wake</button>
    <div id="dieFace" style="font-size:120px; text-align:center; margin-top:32px;">🎲</div>
    <p style="text-align:center; font-size:20px;">Shake the Charm!</p>
  </div>

</div>
<script>
  // --- view switching ---
  const show = id => document.querySelectorAll('.view')
    .forEach(v => v.classList.toggle('on', v.id === 'view-' + id));
  document.querySelectorAll('[data-go]').forEach(b =>
    b.addEventListener('click', () => show(b.dataset.go)));

  // --- audio: ONE master gain, everything routes through it ---
  const AC = new (window.AudioContext || window.webkitAudioContext)();
  const master = AC.createGain();
  master.gain.value = parseFloat(localStorage.getItem('vol') || '0.45');
  master.connect(AC.destination);
  function blip(freq = 660, dur = 0.12) {
    const o = AC.createOscillator(), g = AC.createGain();
    o.frequency.value = freq;
    g.gain.setValueAtTime(0.5, AC.currentTime);
    g.gain.exponentialRampToValueAtTime(0.001, AC.currentTime + dur);
    o.connect(g); g.connect(master); o.start(); o.stop(AC.currentTime + dur);
  }

  // --- Coin Toss ---
  document.getElementById('flipBtn').addEventListener('click', () => {
    document.getElementById('coinFace').textContent =
      Math.random() < 0.5 ? '😀' : '🦅';   // heads / tails
    blip(880);
  });

  // --- Shake Dice: Start Sensors pattern + shake detection ---
  let lastMag = 0, lastShake = 0, lastReading = 0;
  const sensorBtn = document.getElementById('sensorBtn');
  function onMotion(e) {
    const a = e.accelerationIncludingGravity; if (!a) return;
    lastReading = Date.now();
    const mag = Math.hypot(a.x || 0, a.y || 0, a.z || 0);
    if (mag > 26 && Date.now() - lastShake > 450) {       // shake!
      lastShake = Date.now();
      document.getElementById('dieFace').textContent =
        ['⚀','⚁','⚂','⚃','⚄','⚅'][Math.floor(Math.random() * 6)];
      blip(520);
      if (navigator.vibrate) navigator.vibrate(60);
    }
    lastMag = mag;
  }
  sensorBtn.addEventListener('click', async () => {
    if (AC.state === 'suspended') AC.resume();
    if (typeof DeviceMotionEvent?.requestPermission === 'function')
      await DeviceMotionEvent.requestPermission().catch(() => {});
    window.addEventListener('devicemotion', onMotion);
    sensorBtn.textContent = 'Sensors waking…';
  });
  setInterval(() => {   // freshness: hide the button only while readings are live
    sensorBtn.style.display = (Date.now() - lastReading < 2000) ? 'none' : 'block';
  }, 500);
</script>
</body>
</html>
```

Notes on the skeleton: production sensor code should use the Generic Sensor API at 60Hz with `devicemotion` as backup, plus an rAF watchdog — see the Sensors section of [AGENTS.md](AGENTS.md). The volume control (steps 0/20/45/70/100%) and the drag fix are also in there. Speech clips: attenuate-only when normalizing, or the Charm's little speaker will distort them even when the files measure clean.

## Designing for little kids

- **Age 3:** no fail state, no timers, no reading. Cause → effect, huge targets (≥48px, bigger is better), sound and motion reward for *every* action. Progress never goes backwards; mashing eventually succeeds.
- **Age 5:** light challenge is fine — memory, counting, first addition. Make mistakes reversible, or where resetting *is* the lesson, make it instant and friendly.
- Judge "movement" games by **change** (acceleration vector + rotation), not by how far total acceleration strays from gravity — smooth dancing barely moves that number, and a game that can't see dancing will end rounds on a dancing kid. (Ask us how we know.)
- Expect to tune every sensor threshold on the real device, in the real room, with the real kid. Budget for two or three tuning rounds; that's normal, not failure.

## Pitfalls

| Symptom | Cause | Fix |
|---|---|---|
| Colours look washed/darkened on device | WebView auto-dark | `<meta name="color-scheme" content="dark only">` + matching CSS |
| No sound until something is tapped | AudioContext starts suspended | Create/resume it inside a tap handler (the Start Sensors button does both jobs) |
| Sensor values all zero | No touch yet / sensors asleep | Start Sensors pattern; liveness by freshness, watchdog restarts |
| Drag scrolls the page instead | Browser claims the gesture | `touch-action: none` on the surface, pointer capture, track by `pointerId` |
| Voice lines silently never play | `speechSynthesis` doesn't exist | Pre-record clips, bundle as assets, play via the audio engine |
| Hardware volume buttons "don't work" | Web Audio ignores them | In-app volume control on the master gain |
| Recorded voice sounds distorted on device, clean in files | Normalizing *boosted* it into the little speaker | Attenuate-only normalization; cap the speech ceiling (~0.75 gain at max volume) |
| Real dancing reads as "standing still" | Judging total acceleration vs gravity | Judge vector change + gyro rotation; show the player a live "it's working" indicator |
| Game works in preview, fails on device | Preview sensors/touch/speaker aren't the device | Verify on hardware early; treat preview success as a hypothesis |

## Where things live

- [AGENTS.md](AGENTS.md) — every platform rule and pattern in full (display geometry, tilt math, clash/shake thresholds, verification standard).
- [ACCESS.md](ACCESS.md) — how the live space is opened on the Charm (card/link tap; asking the assistant to open it doesn't), and how this repo stays in sync with the live space.
- [`charm-games.html`](charm-games.html) — the complete working example: all 21 games, one file.
