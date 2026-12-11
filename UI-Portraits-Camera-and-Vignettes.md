# UI, Portraits, Camera, and Vignettes

## Portrait Panel & Requests (`showstopper.portraits`, `showstopper.requests`)

Bottom-left player avatar dock with voice activity rings, mute/AFK badges, context actions, FPS/ping readout, and a two-tier raised-hand queue (`normal` / `urgent`).

```js
showstopper.portraits.openSettings();
showstopper.portraits.setEnabled(true);
showstopper.portraits.render();

// Player requests
showstopper.requests.toggle("normal"); // "normal" | "urgent"
showstopper.requests.raise("urgent");
showstopper.requests.cancel();

// GM queue control
showstopper.requests.getQueue();
showstopper.requests.popNext();
showstopper.requests.clear();
```

## Token Drag Preview (`showstopper.dragPreview`)

Shows a live grid-snapped token preview (including Dynamic Token Rings) when dragging Actors onto the canvas. Hold `Shift` for gridless placement or `Alt` to spawn hidden.

## Screen Vignettes (`showstopper.vignette`)

Screen-edge overlays for low HP, active status conditions, damage/heal flashes, and custom presets.

```js
await showstopper.vignette.flash("#ff2200", {
  intensity: 0.75,
  duration: 450,
  broadcast: true
});

await showstopper.vignette.show("#3a7bd5", {
  intensity: 0.55,
  size: 0.4,
  fadeIn: 400,
  broadcast: true
});
await showstopper.vignette.hide({ fadeOut: 600, broadcast: true });

showstopper.vignette.registerStatus({
  id: "cursed",
  color: "#7b2cbf",
  intensity: 0.6,
  size: 0.35
});

showstopper.vignette.registerPreset("boss-aura", {
  mode: "flash",
  color: "#b8001f",
  intensity: 0.85,
  duration: 700
});
await showstopper.vignette.playPreset("boss-aura", { broadcast: true, users: [game.user.id] });
```

## Smooth Camera & Smooth Scroll

```js
// Smooth Camera
showstopper.smoothCamera.followToken(canvas.tokens.controlled[0]);
showstopper.smoothCamera.stopFollow();
showstopper.smoothCamera.cancelAll();

// Smooth UI Scroll
showstopper.smoothScroll.openSettings();
```

## Cinematic Bars (`showstopper.cinematicBars`)

```js
await showstopper.cinematicBars.show(3000, null, { aspect: 2.39 });
showstopper.cinematicBars.showLocal(0);
await showstopper.cinematicBars.hide();
```

## Inventory Notifications (`showstopper.inventoryNotifications`)

Item gain/loss toasts and rarity highlights for `dnd5e`, `pf2e`, and `sf2e` (hides rarity on unidentified items and merges stack splits within 450 ms).

```js
showstopper.inventoryNotifications.notify(
  { name: "Sunblade", img: "icons/weapons/swords/sword-gold-holy.webp", rarity: "rare" },
  { action: "gained", quantity: 1, force: true }
);
```