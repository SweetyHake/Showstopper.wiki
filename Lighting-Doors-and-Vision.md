# Lighting, Doors, and Vision

Configured in **Game Settings -> Showstopper -> Lighting, Doors & Vision** (`showstopper.immersiveVision.openSettings()`).

## Immersive Lighting & Vision (`showstopper.immersiveVision`)

- **Light Falloff**: Soft outer edges and photometric falloff on lights and vision sources. Per-light overrides live in **Ambient Light Config** (`flags.showstopper.immersiveLight`).
- **Vision Profiles**: Post-filter on `canvas.environment` (does not blur UI). Profiles: `default`, `elf`, `dwarf`, `beast`, `dragon`, `undead`, `fey`, `none`. Auto-detected from actor data or set in **Token Config -> Vision** (`flags.showstopper.visionProfile`).
- **Outdoor Light Spill**: Scene setting (`flags.showstopper.outdoorSpill`) casting directional ambient light (`daylight`, `sunset`, `moonlight`, `starlight`, `overcast`) into entrances while respecting walls and doors.

```js
showstopper.immersiveVision.openSettings("lights"); // "lights" | "vision" | "outdoor"
showstopper.immersiveVision.toggleTokenEyePreview();
showstopper.immersiveVision.resolveTokenProfile(canvas.tokens.controlled[0]);
```

## Animated Door Lighting (`showstopper.doorLighting`)

Updates light, sight, sound, and movement blocking edges every frame from live `DoorMesh` positions (`swing`, `swivel`, `slide`, `ascend`, `descend`, single and double leaves) instead of snapping open on click.

```js
await showstopper.doorLighting.setEnabled(true);
showstopper.doorLighting.syncAll();
```

## Mouse-Wheel Door Peek (`showstopper.doorPeek`)

Hover a door control and scroll the **Mouse Wheel** (or `Alt + Wheel` if *Require Alt* is enabled) to crack animated doors open incrementally with creak audio and live lighting updates.

```js
const wall = canvas.walls.placeables.find(w => w.document.door > 0);
showstopper.doorPeek.getProgress(wall); // 0..1
showstopper.doorPeek.setProgress(wall, 0.25, { broadcast: true });
```