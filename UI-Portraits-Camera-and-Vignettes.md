# UI, Portraits, Camera, and Vignettes

Showstopper ships a cohesive suite of table-presence and camera comfort tools styled in Showstopper's warm dark and light UI design system.

---

## Player Portrait Panel & Raised-Hand Requests

Replaces the default bottom-left players list with an avatar dock showing live character portraits, voice activity rings, mute/deafen/AFK states, quick context actions, and an optional FPS/ping readout.

### Player Requests Queue (`showstopper.requests`)
Players can raise their hand with **Normal** or **Urgent** priority via keybindings, context menu, or macro; GMs can accept the next player in FIFO/priority order or dismiss requests.

```js
// Portrait panel API
showstopper.portraits.openSettings();
showstopper.portraits.setEnabled(true);
showstopper.portraits.render();

// Player raised-hand request API
showstopper.requests.toggle("normal"); // "normal" | "urgent"
showstopper.requests.raise("urgent");
showstopper.requests.cancel();

// GM queue management
console.log(showstopper.requests.getQueue());
showstopper.requests.popNext();
showstopper.requests.clear();
```

---

## Live Token Drag Preview (`showstopper.dragPreview`)

Displays a live, properly scaled token preview (including Dynamic Token Rings) while dragging an Actor from the Actors sidebar, a Compendium pack, or the Portrait Panel onto the canvas:
- Hold **`Shift`** to ignore grid snapping.
- Hold **`Alt`** to spawn hidden / ghosted.

---

## Screen Vignettes (`showstopper.vignette`)

Renders multi-layered screen-edge vignettes reacting to the watched character's **low HP**, **active conditions** (bleeding, burning, poisoned, stunned, paralyzed, blinded, charmed, frightened, petrified, unconscious, etc.), and **damage/healing flashes**, plus a full scripting & preset API.

```js
// One-shot screen flash (local or broadcast to all/specific players by GM)
await showstopper.vignette.flash("#ff2200", {
  intensity: 0.75,
  duration: 450,
  broadcast: true
});

// Persistent vignette overlay
await showstopper.vignette.show("#3a7bd5", {
  intensity: 0.55,
  size: 0.4,
  fadeIn: 400,
  broadcast: true
});
await showstopper.vignette.hide({ fadeOut: 600, broadcast: true });

// Register custom status vignettes or named presets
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

---

## Smooth Camera & Smooth UI Scroll

- **`showstopper.smoothCamera`** — Unifies pan and cursor-anchored wheel zoom into a single smooth inertial controller with optional active-token follow and temporary manual override immunity when the player pans away.
  ```js
  showstopper.smoothCamera.followToken(canvas.tokens.controlled[0]);
  showstopper.smoothCamera.stopFollow();
  showstopper.smoothCamera.cancelAll();
  ```
- **`showstopper.smoothScroll`** — Adds smooth wheel scrolling across Foundry VTT sheets, chat logs, and directories, plus subtle entrance animations on ApplicationV2 windows (automatically disabled under `prefers-reduced-motion: reduce`).
  ```js
  showstopper.smoothScroll.openSettings();
  ```

---

## Cinematic Letterbox Bars (`showstopper.cinematicBars`)

```js
// Show widescreen letterbox bars for all connected clients (duration in ms)
await showstopper.cinematicBars.show(3000, null, { aspect: 2.39 });

// Or control manually locally / globally
showstopper.cinematicBars.showLocal(0); // hold until hidden
await showstopper.cinematicBars.hide();
```

---

## Inventory+ Notifications (`showstopper.inventoryNotifications`)

Displays sleek item gained/lost toast notifications (coalescing rapid stack splits/merges within 450 ms so internal rearrangements stay quiet) and rarity color highlights on item sheets and tooltips in **`dnd5e`**, **`pf2e`**, and **`sf2e`** (automatically masking rarity on unidentified items).

```js
// Push a custom inventory toast notification
showstopper.inventoryNotifications.notify(
  { name: "Sunblade", img: "icons/weapons/swords/sword-gold-holy.webp", rarity: "rare" },
  { action: "gained", quantity: 1, force: true }
);
```