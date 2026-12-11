# Dynamic Blood and Trail Brush

Chunk-baked decal and particle blood system stored in bucketed scene flags (`flags.showstopper.blood`, v2). Respects walls, doors, overhead tiles, elevations, and 3D Canvas.

## Features

- **Hit Splatters & Pools**: Scales with HP loss, sprays away from the attacker, clips against walls/doors, splashes nearby tokens, and grows pools under dead tokens (skipping configured bloodless damage types).
- **Footprints & Bleeding Trails**: Stepping through fresh blood stains token soles and leaves fading footprints (`boot`, `paw`, `claw`, `hoof`). Wounded or bleeding tokens drop trails as they move.
- **Bloodied Token Coat**: Masks a blood layer onto damaged tokens. Animated `.webm` tokens use a 4x4 Lucas-Kanade motion tracker so the blood coat follows idle movement.
- **Drying & Rain Washout**: Stains darken as `game.time.worldTime` advances and wash away in rain (outside roofs, overhead tiles, and sheltered regions) or in **Wild Canvas** water.
- **Trail Brush (GM)**: **Drawings -> Trail Brush** opens the paint/erase HUD with `Ctrl+Z` undo.

## `showstopper.blood` API

### Token Splatters & Coat (GM)

```js
const token = canvas.tokens.controlled[0];

showstopper.blood.splat(token, { impact: 0.65 });

const level = showstopper.blood.getTokenBlood(token); // 0..1
await showstopper.blood.setTokenBlood(token, 0.75, { color: "#a51414d8" });
await showstopper.blood.addTokenBlood(token, 0.2);
await showstopper.blood.reduceTokenBlood(token, 0.3);
await showstopper.blood.washToken(token);
```

### Scene Stains (GM)

Call `groundStainDefs` before `addStains` to populate surface elevation/tile (`e`, `tid`, `lvl`) and wall clipping (`w`):

```js
const { STAIN } = showstopper.blood;
const token = canvas.tokens.controlled[0];

// Types: SPLAT=0, SPLASH=1, SMEAR=2, POOL=3, DROPLETS=4, FOOTPRINT=5, DRIP=6, HANDPRINT=7
const defs = showstopper.blood.groundStainDefs([
  {
    t: STAIN.POOL,
    x: token.center.x,
    y: token.center.y,
    s: 140,
    r: 0,
    a: 0.88,
    c: showstopper.blood.tokenColor(token),
    f: 600,
    g: 1
  }
], token.document.elevation);

const added = showstopper.blood.addStains(defs);

const nearby = showstopper.blood.getStainsAt(token.center.x, token.center.y, 100);
showstopper.blood.removeStains(added.map(s => s.i));
showstopper.blood.undo();
await showstopper.blood.flush();
showstopper.blood.clear();
```

### Creature Colors, Brush & Hook

```js
showstopper.blood.registerCreatureColor("construct", "#2b2b2be0");
showstopper.blood.openSettings();
showstopper.blood.brush.toggle("paint"); // "paint" | "erase"

Hooks.on("showstopperBloodChanged", ({ sceneId, kind, ids }) => {
  console.log(sceneId, kind, ids);
});
```