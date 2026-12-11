# Combat Animations and Damage Numbers

Showstopper drives real-time combat choreography directly on token meshes, layering weapon-specific motion, procedural VP9-alpha `.webm` effects, impact hitstop, camera framing, and arcing damage numbers.

---

## Combat Attack Choreography (`dnd5e`)

Attack animations trigger automatically on **`dnd5e.postRollAttack`** or **`midi-qol.AttackRollComplete`** (when Midi-QOL integration is active, the baseline `dnd5e` hook stays silent so attacks never play twice).

### Supported Attack Categories
- **Melee Weapon & Unarmed (`mwak`)** — Wind-up, directional lunge to the target's edge, weapon-profile strike arc (`slash`, `pierce`, `bludgeon`, `whirlwind`), hit flash, target knockback/block/dodge reaction, and smooth return home.
- **Ranged Weapon & Firearms (`rwak`)** — Shooter aim & recoil, projectile or tracer flight, shell ejection and muzzle smoke for firearms, wall ricochets on misses, and target impact/dodge.
- **Melee & Ranged Spells (`msak`, `rsak`)** — Cast flash/aura tinted by D&D 5e damage type, beam or projectile delivery, and elemental impact burst.

### Close-Dodge Slow Motion
When an attack misses a target by **1 or 2 points below AC** (without shield block), Showstopper can trigger a synchronized **Close-Dodge** reaction:
1. Enters a brief multiplayer-synced bullet-time layer (`showstopper.time`) with subtle blue tint and warp SFX.
2. Slips or vaults the defending token aside with graze sparks (and optional JB2A VFX when Sequencer + JB2A are installed).
3. Snaps back to normal speed with a brief acceleration burst.

### Automated Animations (AA) Sync
When **Automated Animations** is active and `aaSync` is enabled in Combat Animation settings:
- Showstopper coordinates wind-up, projectile release, and target impact timing directly against live Sequencer video playback (`effect.mediaCurrentTime` with cached optical timing).
- Respects AA's *"Play on Damage"* workflow mode and avoids duplicating camera shake or sound effects already handled by AA.

---

## Programmatic Combat API (`showstopper.attacks`)

```js
// Play an attack choreography manually between two tokens
await showstopper.attacks.play({
  attacker: canvas.tokens.controlled[0],
  target: game.user.targets.first(),
  attackState: "crit", // "hit" | "miss" | "blocked" | "crit"
  delivery: "mwak",    // "mwak" | "rwak" | "msak" | "rsak"
  damageType: "fire"   // optional damage type for tinting & SFX
});

// Inspect or override built-in attack VFX paths
console.log(showstopper.attacks.getVfx());
showstopper.attacks.registerVfx("SLASH", "worlds/my-world/vfx/custom-slash.webm");
```

---

## Token Mesh Animator (`showstopper.meshAnim`)

All combat lunges, dodges, recoils, and hit flashes run on a per-token serialized tween queue (`showstopper.meshAnim`) that safely coexists with Foundry core movement, Dynamic Token Rings, 2.5D jumps, and 3D Canvas (`levels-3d-preview`), while automatically respecting [[Time Dilation|Time-Dilation-API]] and token ignore lists.

```js
const token = canvas.tokens.controlled[0];

// Lunge +45px right, -20px up with a jump arc and squash/stretch, synced to all clients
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

// Flash the token mesh and dynamic ring rim on impact
showstopper.meshAnim.flash(token, {
  color: "#ff5522",
  duration: 110,
  intensity: 0.8
});

// Smoothly glide accumulated offsets back to zero (pass duration = 0 for immediate reset)
await showstopper.meshAnim.reset(token, 260, { easing: "easeOutCubic" });
```

**Supported `options.easing` curves**: `linear`, `easeIn`, `easeOut`, `easeInOut`, `easeInQuad`, `easeOutQuad`, `easeInOutQuad`, `easeInCubic`, `easeOutCubic`, `easeInOutCubic`, `easeInQuart`, `easeOutQuart`, `easeInOutQuart`, `easeOutQuint`, `easeInSine`, `easeOutSine`, `easeInOutSine`, `easeOutExpo`, `easeInBack`, `easeOutBack`.

---

## Floating Damage Numbers (`showstopper.damageNumbers`)

Replaces standard flat scrolling HP numbers with physics-arced floating numbers colored by damage type, healing, or temporary HP, with automatic 3D Canvas projection when `levels-3d-preview` is active.

```js
const token = canvas.tokens.controlled[0];

// Spawn one or multiple damage/healing popups on a token (broadcasts to permitted viewers)
showstopper.damageNumbers.spawn(token, [
  { amount: 24, type: "fire", isCrit: true },
  { amount: 8, type: "necrotic" }
]);

// Spawn a local-only healing popup
showstopper.damageNumbers.spawn(
  token,
  { amount: 15, kind: "heal" },
  { broadcast: false }
);

// Clear all currently floating popups
showstopper.damageNumbers.clear();
```