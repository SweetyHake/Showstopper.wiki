# Time Dilation API

Showstopper includes an authoritative real-time **Time Dilation** engine (`showstopper.time`) that slows or completely stops canvas time across all connected clients while keeping the camera and UI responsive.

It drives:
1. **PIXI Tickers** (`canvas.app.ticker`, `CanvasAnimation.ticker`, `PIXI.Ticker.shared`) — scales token movement, dynamic rings, lighting & weather shaders, particles, damage numbers, blood fades, doors, and finishers.
2. **Live Video Textures (`HTMLVideoElement`)** — scales `playbackRate` every frame on WebM tokens, video tiles, scene backgrounds, and **Sequencer / JB2A** effects (cleanly pausing below Chromium's `0.0625x` threshold and resuming on unfreeze).
3. **Sequencer Lifecycle Timers** — stretches Sequencer effect durations, `.fadeOut()`, `.scaleOut()`, `.rotateOut()`, and `.wait()` sections on scaled simulation time so effects never clip early in slow-motion.
4. **Real-Time WebAudio & Foundry Sound Warp** — pitch-shifts and slows active sounds like cinema tape (and freezes WebAudio buffer sources to `0x` during a time stop).
5. **Per-Token Ignore List** — tokens added to the ignore list bypass both slow-motion and `100%` time stop, moving, flying, attacking, animating video textures, and tracking footprints at normal `1.0x` speed.

---

## 1. Slowing & Stopping Time by Percentage (`1–100%`)

You can slow time by any percentage from **`1` to `100`**:
- `1%` = `0.99x` speed (subtle 1% slowdown)
- `50%` = `0.50x` speed (half speed)
- `75%` = `0.25x` speed (4x slower)
- `100%` = `0.00x` speed (**complete time stop / freeze**)
- `0%` = `1.00x` speed (restores normal time)

> **Multiplayer Sync:** When called by a **GM**, all time-dilation and token-ignore methods automatically broadcast to every connected player unless `{ local: true }` (or `{ broadcast: false }`) is passed.

```js
// Slow time by 75% (0.25x speed) with a smooth 260ms ramp
await showstopper.time.setPercent(75);

// Stop time completely (100%) with an icy blue overlay and procedural warp SFX
await showstopper.time.setPercent(100, {
  duration: 320,
  style: "freeze", // "none" | "bulletTime" | "chrono" | "freeze"
  sfx: true
});

// Any percentage (1..100, including decimals) works
await showstopper.time.slowDown(85, { style: "bulletTime", sfx: true });

// Pass `percent` directly into `set`, `pulse`, or `toggle`
await showstopper.time.set({ percent: 60, duration: 200 });
await showstopper.time.pulse({
  percent: 90,
  enter: 120,
  hold: 900,
  exit: 280,
  snapPeak: 1.85,
  style: "chrono",
  sfx: true
});

// Toggle between normal time and a specific percentage (or world default setting when omitted)
showstopper.time.togglePercent(100, { style: "freeze", sfx: true });

// Restore normal time (0% slowdown / 1.0x speed)
await showstopper.time.setPercent(0, { sfx: "exit" });
// or:
await showstopper.time.reset({ sfx: "exit" });

// Read current state
console.log(showstopper.time.percent);       // 0..100 (current live ramp percentage)
console.log(showstopper.time.targetPercent); // 0..100 (target percentage)
console.log(showstopper.time.scale);         // 1.0..0.0 (speed multiplier)
console.log(showstopper.time.isFrozen);      // true when stopped (100%)
```

---

## 2. Token Ignore List (Move Normally in Slow-Mo & Time Stop)

Tokens added to the ignore list completely ignore slow-motion and `100%` time stop, moving at full `1.0x` speed across all clients:
- Standard movement (`Token#animate` / `CanvasAnimation`, including chained WASD movement carry-over, rotation, vision, and dynamic ring flashes)
- 2.5D vertical movement (`fly`, `hover`, `jump`, `fall`, `swim`, `burrow` debris, and elevation changes)
- Combat lunges, dodges, and flashes (`showstopper.meshAnim` & ranged/thrown timings)
- Animated `.webm` token video textures and `Sequencer` effects sourced from the ignored token
- Progressive blood and footprint trails underfoot

All token-ignore methods accept a **`Token`**, **`TokenDocument`**, **token ID string**, **`Scene.<id>.Token.<id>` UUID**, **`Actor`** (resolves active scene tokens), or an **Array / Set** of any of them (such as `canvas.tokens.controlled`).

```js
// Add all currently selected tokens to the ignore list (synced to all players)
showstopper.time.ignoreTokens(canvas.tokens.controlled);

// Add or remove a single token (or Actor / UUID / ID)
showstopper.time.ignoreToken(token);
showstopper.time.unignoreToken(token);

// Toggle ignore status for a token (returns true if now ignored, false if removed)
const nowIgnored = showstopper.time.toggleIgnoreToken(token);

// Replace the entire ignore list at once
showstopper.time.setIgnoredTokens([casterToken, bossToken]);

// Inspect ignored tokens
console.log(showstopper.time.isTokenIgnored(token)); // boolean
console.log(showstopper.time.getIgnoredTokenIds());  // string[]
console.log(showstopper.time.getIgnoredTokens());    // Token[]

// Clear all ignored tokens
showstopper.time.clearIgnoredTokens();
```

> **Live Mid-Movement Switching:** Adding a frozen mid-stride token to the ignore list while time is at `100%` immediately resumes its movement from its current point; removing an ignored token mid-stride freezes it in place on the very next frame. The ignore list is automatically cleaned up when a token is deleted or when changing scenes (`canvasTearDown`), or via `showstopper.time.clear({ clearIgnored: true })`.

---

## 3. Ready-to-Use Macro Recipes

### Macro: *"Time Stop (Caster Moves Freely)"* (Toggle)
Select the caster token(s) and run the macro once to stop time at `100%` while letting the selected token(s) move freely; run it again to resume time and clear the ignore list:

```js
if (showstopper.time.isActive) {
  showstopper.time.clearIgnoredTokens();
  await showstopper.time.snap(1.8, { duration: 320, sfx: "exit" });
} else {
  showstopper.time.setIgnoredTokens(canvas.tokens.controlled);
  await showstopper.time.setPercent(100, {
    duration: 300,
    style: "freeze",
    sfx: "enter"
  });
}
```

### Macro: *"Toggle Time Immunity on Selected Tokens"*
Add or remove selected tokens from the ignore list at any moment (even while time is already slowed or stopped):

```js
for (const tok of canvas.tokens.controlled) {
  const ignored = showstopper.time.toggleIgnoreToken(tok);
  ui.notifications.info(`${tok.name}: Time Ignore ${ignored ? "ON" : "OFF"}`);
}
```

---

## 4. Composable Layers, Multiplier Methods & Scaled Timers

Multiple subsystems or macros can layer time dilation simultaneously using named `id`s and `priority` values (highest priority wins; equal-priority slow-mo layers pick the strongest slowdown):

```js
// Named layers with priority & auto-expiring TTL (real ms)
await showstopper.time.setPercent(60, { id: "weather-chrono", priority: 1 });
await showstopper.time.setPercent(95, { id: "boss-parry", priority: 10, ttl: 1500 });

// Reset only one layer (falls back smoothly to remaining active layers)
await showstopper.time.reset({ id: "boss-parry", duration: 220 });

// Snap out of slow-mo with a brief speed-up peak (e.g. 2.25x -> 1.0x)
await showstopper.time.snap(2.25, { duration: 360, sfx: "exit" });

// Scaled simulation clock & timers for custom canvas animations
const t0 = showstopper.time.simNow();
await showstopper.time.wait(500);                // 500 simulation ms (pauses at 100% stop)
await showstopper.time.waitReal(500);            // 500 real wall-clock ms
await showstopper.time.waitForToken(token, 500); // real ms if token is ignored, else scaled ms

// Subscribe to live scale/percent changes
const unsubscribe = showstopper.time.onChange((scale, prevScale, percent, prevPercent) => {
  console.log(`Time dilation: ${percent}% (${scale.toFixed(2)}x)`);
});
```

### `set` / `setPercent` Options Reference

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `id` | `string` | `"default"` | Layer identifier for independent updates and resets. |
| `priority` | `number` | `0` | Higher priority overrides lower-priority layers. |
| `duration` | `number` | `260` | Real-time ramp duration in milliseconds (`0` = instant). |
| `easing` | `string \| Function` | `"easeOutCubic"` | `linear`, `easeInQuad`, `easeOutQuad`, `easeInOutQuad`, `easeInCubic`, `easeOutCubic`, `easeInOutCubic`, `easeInOutSine`, `easeOutExpo`. |
| `style` | `string` | `"none"` | GPU screen tint preset: `"none"`, `"bulletTime"`, `"chrono"`, `"freeze"`. |
| `tint` | `number \| string` | `null` | Custom hex tint color (e.g. `"#4ca6d8"` or `0x4ca6d8`). |
| `tintAlpha` | `number` | `0.42` | Overlay opacity (`0..0.9`). |
| `sfx` | `boolean \| "enter" \| "exit"` | `false` | Plays procedural WebAudio time-warp sound effect. |
| `affectAudio` | `boolean` | `true` | Whether active Foundry sounds and WebAudio nodes warp with time. |
| `affectCamera` | `boolean` | `false` | Keep `false` so camera panning/zooming stays responsive during freeze. |
| `ttl` | `number` | `null` | Optional real-time auto-expiration in milliseconds. |
| `local` | `boolean` | `false` | Set `true` to apply on the current client only without socket broadcast. |