# Dynamic Blood and Trail Brush

Showstopper features a deterministic, chunk-baked GPU decal and particle blood engine that persists across reloads using bucketed scene flags (`flags.showstopper.blood`, v2), respects walls, doors, overhead tiles, multi-level elevations, and 3D Canvas projection.

---

## Core Capabilities

- **Directional Hit Splatters & Arterial Bursts** — Scales with relative HP loss, angles spray away from the attacker, clips droplets against walls and closed doors, and optionally splashes nearby tokens standing behind the victim.
- **Death Pools & Corpse Imprints** — Expands pools beneath slain creatures while skipping damage types configured as bloodless (e.g., psychic, cold, necrotic).
- **Footprints & Bleeding Trails** — Tokens stepping through fresh blood pick up blood on their soles and track alternating boot, paw, claw, or hoof prints that fade with each stride. Wounded or bleeding tokens leave continuous blood trails.
- **Bloodied Token Coat & Video Motion Tracking** — Applies a pixel-masked blood coat directly onto damaged tokens. For animated `.webm` video tokens, a 4x4 pyramidal Lucas-Kanade optical tracker warps the blood overlay in real time so stains follow breathing and idle motion.
- **Drying & Weather Washout** — Stains darken and dry as Foundry `game.time.worldTime` advances, and gradually wash off ground surfaces and exposed tokens during rain (respecting roofs, overhead tiles, and sheltered regions) or when stepping into **Wild Canvas** water.
- **Trail Brush HUD (GM)** — Select **Drawings -> Trail Brush** to paint or erase trails directly on the map with adjustable size, density, opacity, color swatches, rain-proof (`noWash`) toggle, surface elevation lock, and `Ctrl+Z` undo.

---

## Per-Token Flags & Creature Colors

Configure per-token blood behavior in **Token Config -> Appearance** or via document flags:
- `flags.showstopper.bloodColor` — `#rrggbbaa` hex string (e.g., `"#32cd32d8"` for green ichor).
- `flags.showstopper.bloodDisabled` — `true` disables bleeding and bloodied overlays on the token.
- `flags.showstopper.footprintStyle` — `"auto" | "boot" | "paw" | "claw" | "hoof" | "slither" | "none"`.

---

## Blood Scripting API (`showstopper.blood`)

### Token Splatters & Bloodied Coat (GM)

```js
const token = canvas.tokens.controlled[0];

// Trigger a blood splatter on a token (impact: 0..1)
showstopper.blood.splat(token, { impact: 0.65 });

// Read or modify the persisted bloodied overlay coat (0..1) on a token
const current = showstopper.blood.getTokenBlood(token);
await showstopper.blood.setTokenBlood(token, 0.75, { color: "#a51414d8" });
await showstopper.blood.addTokenBlood(token, 0.2);
await showstopper.blood.reduceTokenBlood(token, 0.3);

// Wash all blood off a token and clean its soles
await showstopper.blood.washToken(token);
```

### Declarative Scene Stains (GM)

Always run `groundStainDefs` before `addStains` so stains snap to the proper tile/elevation (`e`, `tid`, `lvl`) and compute 16-sector wall clipping (`w`):

```js
const { STAIN } = showstopper.blood;
const token = canvas.tokens.controlled[0];

const rawDefs = [
  {
    t: STAIN.POOL,      // SPLAT=0, SPLASH=1, SMEAR=2, POOL=3, DROPLETS=4, FOOTPRINT=5, DRIP=6, HANDPRINT=7
    x: token.center.x,
    y: token.center.y,
    s: 140,             // diameter in scene pixels
    r: 0,               // rotation in radians
    a: 0.88,            // alpha (0..1)
    c: showstopper.blood.tokenColor(token),
    f: 600,             // fade-in duration (ms)
    g: 1                // grow pool from center during fade-in
  }
];

const grounded = showstopper.blood.groundStainDefs(rawDefs, token.document.elevation);
const added = showstopper.blood.addStains(grounded);

// Query, undo, flush, or clear stains
const nearby = showstopper.blood.getStainsAt(token.center.x, token.center.y, 100);
showstopper.blood.removeStains(added.map(s => s.i));
showstopper.blood.undo();
await showstopper.blood.flush();
showstopper.blood.clear();
```

### Creature Palette & Brush Control

```js
// Register a default blood color for a creature type
showstopper.blood.registerCreatureColor("construct", "#2b2b2be0");
showstopper.blood.registerCreatureColor("plant", "#3e7a2cd8");

// Open Settings or toggle the GM Trail Brush programmatically
showstopper.blood.openSettings();
showstopper.blood.brush.toggle("paint"); // "paint" | "erase"
```

### Hook: `showstopperBloodChanged`
Fired whenever scene stains are added, removed, cleared, or reconciled:
```js
Hooks.on("showstopperBloodChanged", ({ sceneId, kind, ids }) => {
  console.log("Blood updated:", sceneId, kind, ids);
});
```