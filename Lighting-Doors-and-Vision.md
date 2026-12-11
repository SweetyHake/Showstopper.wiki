# Lighting, Doors, and Vision

Showstopper upgrades Foundry VTT v14 lighting, fog/vision perception, and animated doors through a unified **Lighting, Doors & Vision** configuration dialog (`showstopper.immersiveVision.openSettings()`).

---

## Immersive Lighting & Vision (`showstopper.immersiveVision`)

### Soft Light Edges & Photometric Falloff
- Patches Foundry's `AdaptiveLightingShader` and light/vision source uniforms to replace harsh circular light cutoffs with smooth soft edges and natural photometric inverse-square falloff.
- Every `AmbientLight` can optionally override global world curves via **Ambient Light Config** (`flags.showstopper.immersiveLight`).

### Creature Peripheral Vision Profiles
Applies a zero-UI-blur post-filter to `canvas.environment` reflecting the active observer token's creature physiology (auto-detected from actor type/race or set explicitly in **Token Config -> Vision** via `flags.showstopper.visionProfile`):
- Built-in profiles: `default`, `elf`, `dwarf`, `beast`, `dragon`, `undead`, `fey`, `none`.
- **GM Token-Eye Preview**: Preview the canvas directly through any selected token's vision profile without switching user accounts.

### Outdoor Light Spill
- Configured per scene (`flags.showstopper.outdoorSpill`) in the **Outdoor** tab of the Lighting, Doors & Vision window.
- Projects directional ambient daylight, sunset, moonlight, starlight, or overcast spill into cave mouths, doorways, and windows while respecting walls and animated doors.

```js
// Open the unified Lighting, Doors & Vision settings dialog
showstopper.immersiveVision.openSettings("lights"); // "lights" | "vision" | "outdoor"

// Toggle GM Token-Eye Preview on the currently controlled token
showstopper.immersiveVision.toggleTokenEyePreview();

// Inspect resolved vision profile for a token
const profile = showstopper.immersiveVision.resolveTokenProfile(canvas.tokens.controlled[0]);
```

---

## Enhanced Animated Door Lighting (`showstopper.doorLighting`)

In standard Foundry VTT, light and vision snap open at frame 0 the instant a door is clicked. Showstopper synchronizes dynamic lighting, sight, sound, and movement edges with the **live animated position of door leaves** (`swing`, `swivel`, `slide`, `ascend`, `descend`, single and double doors) on every frame:
- Light and vision sweep open and shut smoothly at 60 FPS with zero frame lag.
- Open door leaves retain physical sight/movement geometry in their open position, and Door Controls remain visible even when a token stands behind an open leaf.

```js
// Toggle or force-resync animated door edges
await showstopper.doorLighting.setEnabled(true);
showstopper.doorLighting.syncAll();
```

---

## Mouse-Wheel Door Peek (`showstopper.doorPeek`)

Lets players and GMs crack any unlocked animated door open incrementally using the **Mouse Wheel** while hovering the door control (or **`Alt + Mouse Wheel`** when *Require Alt* is enabled):
- Driven by critically damped spring physics and procedural creak audio.
- Continuously updates **Animated Door Lighting** so tokens can peek through a narrow crack before swinging the door wide enough to walk through (`showstopper.doorPeek.PASSABLE_THRESHOLD`).

```js
// Inspect or set a door's peek progress (0 = closed, 1 = fully open)
const wall = canvas.walls.placeables.find(w => w.document.door > 0);
const progress = showstopper.doorPeek.getProgress(wall);
showstopper.doorPeek.setProgress(wall, 0.25, { broadcast: true });
```