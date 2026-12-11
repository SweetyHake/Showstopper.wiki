# Combat Animations and Damage Numbers

## Attack Animations (`dnd5e`)

Triggers on `dnd5e.postRollAttack` or `midi-qol.AttackRollComplete` (when Midi-QOL is active, the `dnd5e` hook is skipped to prevent double playback).

- **`mwak`**: Wind-up, lunge to target edge, weapon arc (`slash`, `pierce`, `bludgeon`, `whirlwind`), hit flash, target reaction, return home.
- **`rwak`**: Aim, recoil, projectile/tracer flight, shell ejection and smoke on firearms, wall ricochets on misses.
- **`msak` / `rsak`**: Cast flash tinted by damage type, beam or bolt flight, elemental impact.
- **Close-Dodge**: Near-misses (1 or 2 below AC without shield block) trigger a short slow-motion dodge with graze sparks and a speed-up snap.
- **Automated Animations Sync (`aaSync`)**: Reads Sequencer video timing to align lunges, projectile release, and target reactions with AA, including AA's *"Play on Damage"* mode.

### `showstopper.attacks`

```js
await showstopper.attacks.play({
  attacker: canvas.tokens.controlled[0],
  target: game.user.targets.first(),
  attackState: "crit", // "hit" | "miss" | "blocked" | "crit"
  delivery: "mwak",    // "mwak" | "rwak" | "msak" | "rsak"
  damageType: "fire"
});

showstopper.attacks.getVfx();
showstopper.attacks.registerVfx("SLASH", "worlds/my-world/vfx/slash.webm");
```

## Token Mesh Animator (`showstopper.meshAnim`)

Per-token queued mesh tweens used by combat animations and custom macros. Works with Dynamic Token Rings, 2.5D elevation, 3D Canvas, and [[Time Dilation|Time-Dilation-API]].

```js
const token = canvas.tokens.controlled[0];

await showstopper.meshAnim.animate(
  token,
  { x: 45, y: -20, angle: 12 },
  {
    duration: 180,
    easing: "easeOutBack",
    jumpHeight: 28,
    peakScaleX: 0.12,
    peakScaleY: -0.08
  }
);

showstopper.meshAnim.flash(token, {
  color: "#ff5522",
  duration: 110,
  intensity: 0.8
});

// Return accumulated offsets to 0 (duration = 0 resets immediately)
await showstopper.meshAnim.reset(token, 260, { easing: "easeOutCubic" });
```

Easings: `linear`, `easeIn`, `easeOut`, `easeInOut`, `easeInQuad`, `easeOutQuad`, `easeInOutQuad`, `easeInCubic`, `easeOutCubic`, `easeInOutCubic`, `easeInQuart`, `easeOutQuart`, `easeInOutQuart`, `easeOutQuint`, `easeInSine`, `easeOutSine`, `easeInOutSine`, `easeOutExpo`, `easeInBack`, `easeOutBack`.

## Damage Numbers (`showstopper.damageNumbers`)

Arcing canvas popups colored by damage type, healing, or temp HP.

```js
const token = canvas.tokens.controlled[0];

showstopper.damageNumbers.spawn(token, [
  { amount: 24, type: "fire", isCrit: true },
  { amount: 8, type: "necrotic" }
]);

showstopper.damageNumbers.spawn(
  token,
  { amount: 15, kind: "heal" },
  { broadcast: false }
);

showstopper.damageNumbers.clear();
```