# Configuration and Controls

Showstopper organizes its options into dedicated settings dialogs under **Game Settings -> Configure Settings -> Showstopper**, keeping world rules separated from per-player visual and comfort preferences.

---

## Settings Dialogs

| Menu Button | Scope | What It Configures |
| :--- | :--- | :--- |
| **Portrait Panel Settings** | Client + World | Enable/disable player portrait dock, avatar size (`xs`..`xl`), FPS/ping widget, speaking shake, and raised-hand request options. |
| **Combat Animations** | World + Client | Melee, ranged, firearm, and spell choreography toggles, combat-only gate, camera focus, cinematic bars, close-dodge slow-mo, and Automated Animations sync. |
| **Dynamic Blood Settings** | World + Client | Master blood toggle, splatter intensity, footprints, bleeding trails, bloodied token coat, drying over in-game hours, rain washout, bloodless damage types, and particle quality. |
| **Token Movement & Elevation** | Client + World | Ground stride bounce, jump arcs, flying hover, swimming, climbing, crawling, burrowing, fall plunges, 2.5D elevation scale, ground shadows, parallax, and depth-of-field blur. |
| **Lighting, Doors & Vision** | World + Client | Soft light edges, photometric light curve, animated door lighting, mouse-wheel door peek, creature peripheral vision post-filter, and scene outdoor light spill. |
| **Screen Vignettes** | Client | Low-HP pulse vignette, condition overlays, damage/heal screen-edge flashes, and layer opacities. |
| **Damage Numbers** | Client + World | Floating arcing numbers for damage, healing, and temporary HP, font scale, crit emphasis, and D&D 5e damage-type colors. |
| **Smooth Camera** | Client | Critically damped camera pan and cursor-anchored zoom inertia, plus optional active-token camera follow. |
| **Smooth UI Scroll** | Client | Smooth wheel scrolling across Foundry sheets, chat, compendiums, and subtle window entrance transitions. |
| **Inventory Notifications** | Client | Item gained/lost toast feed and rarity color accents on sheets and tooltips (`dnd5e`, `pf2e`, `sf2e`). |
| **Roll Statistics** | World + Client | Open the Roll Statistics dashboard (`dnd5e`), configure party filter mode, or start a new session. |

### Standalone Module Settings
- **Time Dilation Percentage (`timeDilationPercent`, World, `1-100`, default `75`)** — Default slowdown percentage used when the GM triggers the **Toggle Time Dilation** keybinding (`75` = 4x slower, `100` = complete time stop).
- **Hide UI During Finishers (`finisherHideUi`, Client, default `true`)** — Temporarily fades Foundry HUD chrome during finisher animations.

---

## Keybindings

Configure shortcuts under **Game Settings -> Configure Controls -> Showstopper**:

| Action | Restriction | Description |
| :--- | :--- | :--- |
| **Toggle Time Dilation** | GM only | Toggles global slow-motion (or time stop when set to `100%`) for all connected players using the configured **Time Dilation Percentage**. |
| **Raise Hand (Normal)** | All players | Toggles a standard turn/attention request badge on the player's portrait. |
| **Raise Hand (Urgent)** | All players | Toggles an urgent highlighted request badge on the player's portrait. |
| **Accept Next Request** | GM only | Pops and accepts the oldest pending raised-hand request in the queue. |

### Canvas Modifier Keys
- **Token Drag Preview**:
  - Hold **`Shift`** while dragging an Actor onto the canvas to bypass grid snapping.
  - Hold **`Alt`** while dragging an Actor to spawn the token hidden (GM) or show a translucent ghost preview.
- **Parkour Landing Roll**:
  - Hold **`W`** before ground impact while a controlled token is plunging from height to transition into a 360-degree parkour landing roll.
- **Door Peek**:
  - Hover a closed or partially open animated door and scroll the **Mouse Wheel** (or **`Alt + Mouse Wheel`** when *Require Alt* is enabled) to smoothly crack the door open or shut.

---

## Scene Control Buttons (GM)

- **Drawings Layer -> Trail Brush (`fa-brush`)**: Activates the interactive canvas blood brush and floating HUD (`Paint` / `Eraser`, size, density, opacity, color swatches, no-wash flag, manual surface elevation, and clear actions). Supports native `Ctrl+Z` undo.
- **Tokens Layer -> Splat Blood (`fa-droplet`)**: Triggers a directional blood splatter on all currently selected tokens.
- **Tokens Layer -> Wash Blood (`fa-droplet-slash`)**: Washes persisted blood coats and stained boot soles off all selected tokens.
- **Tokens Layer -> Cinematic Effects (`fa-film`)**: Appears automatically whenever at least one cut-in or finisher is registered in `showstopper.cutIns` / `showstopper.finishers`.

---

## Per-Document Configuration Fields

Showstopper injects clean native fields into Foundry configuration sheets:
- **Token Config -> Appearance**:
  - **Blood Color** (`flags.showstopper.bloodColor`) — Custom `#rrggbbaa` hex override for the token's blood.
  - **Does Not Bleed** (`flags.showstopper.bloodDisabled`) — Disables bleeding splatters, pools, and bloodied overlays for constructs, ghosts, or elementals while keeping ground footprint interaction intact.
  - **Footprint Style** (`flags.showstopper.footprintStyle`) — `auto`, `boot`, `paw`, `claw`, `hoof`, `slither`, or `none`.
- **Token Config -> Vision**:
  - **Vision Profile** (`flags.showstopper.visionProfile`) — `auto` (inferred from creature type/traits) or explicit `default`, `elf`, `dwarf`, `beast`, `dragon`, `undead`, `fey`, `none`.
- **Ambient Light Config**:
  - **Immersive Light Override** (`flags.showstopper.immersiveLight`) — Per-light override for soft edge and photometric falloff curves.
- **Region Behavior (`Blood Zone`)**:
  - Scene Region behavior allowing GMs to suppress bleeding/footprints or prevent rain washout inside indoor/sheltered areas.