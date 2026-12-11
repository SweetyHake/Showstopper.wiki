# Time Dilation API

`showstopper.time` controls global canvas speed across all clients while keeping camera pan/zoom and UI responsive.

What scales with time dilation:
- PIXI tickers (`canvas.app.ticker`, `CanvasAnimation.ticker`, `PIXI.Ticker.shared`).
- `HTMLVideoElement` textures (WebM tokens, video tiles, backgrounds, Sequencer/JB2A clips; pauses below `0.0625x`).
- Sequencer effect lifetimes, `.fadeOut()`, `.scaleOut()`, `.rotateOut()`, and `.wait()`.
- Foundry sounds and WebAudio buffer nodes (pitch-shifted in slow motion, frozen at `0x`).

GM calls broadcast to all connected players by default. Pass `{ local: true }` for client-only changes.

## 1. Slowing & Stopping Time by Percentage (`1-100%`)

- `1` = 1% slower (`0.99x`)
- `50` = half speed (`0.50x`)
- `75` = 4x slower (`0.25x`)
- `100` = full time stop (`0.00x`)
- `0` = normal speed (`1.00x`)

```js
// Slow time by 75%
await showstopper.time.setPercent(75);

// Full time stop (100%)
await showstopper.time.setPercent(100, {
  duration: 300,
  style: "freeze", // "none" | "bulletTime" | "chrono" | "freeze"
  sfx: true
});

// Clamp strictly to 1..100%
await showstopper.time.slowDown(85, { style: "bulletTime", sfx: true });

// Pass `percent` to `set`, `pulse`, or `toggle`
await showstopper.time.set({ percent: 60, duration: 200 });
await showstopper.time.pulse({
  percent: 90,
  enter: 120,
  hold: 900,
  exit: 280,
  snapPeak: 1.85,
  sfx: true
});
showstopper.time.togglePercent(100, { style: "freeze", sfx: true });

// Restore normal speed
await showstopper.time.setPercent(0, { sfx: "exit" });
// or:
await showstopper.time.reset({ sfx: "exit" });

// Current state
showstopper.time.percent;       // 0..100
showstopper.time.targetPercent; // 0..100
showstopper.time.scale;         // 1..0
showstopper.time.isFrozen;      // true at 100%
```

## 2. Token Ignore List

Ignored tokens bypass slow motion and `100%` time stop, running at normal `1.0x` speed across all clients:
- Core `Token#animate` / `CanvasAnimation` movement (including WASD chain carry-over, rotation, vision, and ring flashes).
- 2.5D movement (`fly`, `hover`, `jump`, `fall`, `swim`, `burrow`, elevation changes).
- Combat `meshAnim` lunges/flashes and ranged timings.
- Token `.webm` video textures, Sequencer effects sourced from the token, and footprint delays.

Accepts a `Token`, `TokenDocument`, token ID string, `Scene.<id>.Token.<id>` UUID, `Actor`, or an Array / Set of them.

```js
showstopper.time.ignoreTokens(canvas.tokens.controlled);
showstopper.time.ignoreToken(token);
showstopper.time.unignoreToken(token);

const isNowIgnored = showstopper.time.toggleIgnoreToken(token);

showstopper.time.setIgnoredTokens([tokenA, tokenB]);
showstopper.time.clearIgnoredTokens();

showstopper.time.isTokenIgnored(token); // boolean
showstopper.time.getIgnoredTokenIds();  // string[]
showstopper.time.getIgnoredTokens();    // Token[]
```

Adding a frozen mid-move token to the ignore list resumes its movement immediately; removing it freezes it on the next frame. The list clears automatically on `canvasTearDown` (and per-token on `deleteToken`).

## 3. Macro Examples

### Toggle Time Stop (Selected Tokens Move Normally)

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

### Toggle Ignore on Selected Tokens

```js
for (const tok of canvas.tokens.controlled) {
  const on = showstopper.time.toggleIgnoreToken(tok);
  ui.notifications.info(`${tok.name}: Time Ignore ${on ? "ON" : "OFF"}`);
}
```

## 4. Layers, Timers & Options

```js
// Named priority layers (highest priority wins)
await showstopper.time.setPercent(60, { id: "aura", priority: 1 });
await showstopper.time.setPercent(95, { id: "parry", priority: 10, ttl: 1500 });
await showstopper.time.reset({ id: "parry", duration: 220 });

// Exit with a brief speed-up peak (2.25x -> 1.0x)
await showstopper.time.snap(2.25, { duration: 360, sfx: "exit" });

// Clocks & waits
const now = showstopper.time.simNow();
await showstopper.time.wait(500);
await showstopper.time.waitReal(500);
await showstopper.time.waitForToken(token, 500);

const unsub = showstopper.time.onChange((scale, prevScale, percent, prevPercent) => {
  console.log(percent, scale);
});
```

| Option | Type | Default | Notes |
| :--- | :--- | :--- | :--- |
| `id` | `string` | `"default"` | Layer ID. |
| `priority` | `number` | `0` | Higher value overrides lower layers. |
| `duration` | `number` | `260` | Ramp duration in real ms (`0` = instant). |
| `easing` | `string \| Function` | `"easeOutCubic"` | `linear`, `easeInQuad`, `easeOutQuad`, `easeInOutQuad`, `easeInCubic`, `easeOutCubic`, `easeInOutCubic`, `easeInOutSine`, `easeOutExpo`. |
| `style` | `string` | `"none"` | `"none"`, `"bulletTime"`, `"chrono"`, `"freeze"`. |
| `tint` | `number \| string` | `null` | Hex color override (`"#4ca6d8"` or `0x4ca6d8`). |
| `tintAlpha` | `number` | `0.42` | Tint opacity (`0..0.9`). |
| `sfx` | `boolean \| "enter" \| "exit"` | `false` | Play WebAudio warp sound. |
| `affectAudio` | `boolean` | `true` | Scale active Foundry/WebAudio sounds. |
| `affectCamera` | `boolean` | `false` | Scale camera delta (`false` keeps camera normal). |
| `ttl` | `number` | `null` | Auto-expire layer after real ms. |
| `local` | `boolean` | `false` | Client-only (skip GM socket broadcast). |