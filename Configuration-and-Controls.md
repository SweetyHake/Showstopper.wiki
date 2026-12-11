# Configuration and Controls

Settings live under **Game Settings -> Configure Settings -> Showstopper**.

## Settings Windows

| Menu | Scope | Options |
| :--- | :--- | :--- |
| Portrait Panel Settings | Client / World | Toggle dock, avatar size (`xs`..`xl`), FPS/ping readout, speaking shake, raised-hand queue. |
| Combat Animations | World / Client | Melee, ranged, firearm, and spell animations, combat-only gate, camera pan, letterbox bars, close-dodge slow motion, Automated Animations sync. |
| Dynamic Blood Settings | World / Client | Master toggle, splatter scale, footprints, bleeding trails, token blood coat, drying hours, rain washout, bloodless damage types, particle cap. |
| Token Movement & Elevation | Client / World | Walk, jump, fly, swim, climb, crawl, burrow, fall plunges, 2.5D elevation scale, shadows, parallax, depth-of-field blur. |
| Lighting, Doors & Vision | World / Client | Soft light edges, photometric falloff, animated door lighting, mouse-wheel door peek, creature vision post-filter, outdoor light spill. |
| Screen Vignettes | Client | Low-HP pulse, status overlays, damage/heal flashes, layer opacities. |
| Damage Numbers | Client / World | Floating damage/heal/temp HP numbers, font scale, crit styling, damage-type colors. |
| Smooth Camera | Client | Pan and zoom damping, active-token follow. |
| Smooth UI Scroll | Client | Wheel scrolling for sheets/chat/directories, window open transition. |
| Inventory Notifications | Client | Item gain/loss toasts and rarity highlights (`dnd5e`, `pf2e`, `sf2e`). |
| Roll Statistics | World / Client | Open stats window (`dnd5e`), party filter mode, session reset. |

### Direct Settings
- **Time Dilation Percentage (`timeDilationPercent`, World, `1-100`, default `75`)**: Slowdown percentage used by the **Toggle Time Dilation** keybinding (`75` = 0.25x speed, `100` = full stop).
- **Hide UI During Finishers (`finisherHideUi`, Client, default `true`)**: Hides HUD elements while a finisher runs.

## Keybindings

Configured in **Game Settings -> Configure Controls -> Showstopper**:

| Keybinding | Access | Action |
| :--- | :--- | :--- |
| Toggle Time Dilation | GM | Toggles global slow motion (or stop at `100%`) for all clients. |
| Raise Hand (Normal) | All | Toggles a normal request badge on the player's portrait. |
| Raise Hand (Urgent) | All | Toggles an urgent request badge on the player's portrait. |
| Accept Next Request | GM | Accepts the next request in the queue. |

### Canvas Modifiers
- **`Shift` while dragging an Actor**: Skip grid snapping in drag preview.
- **`Alt` while dragging an Actor**: Spawn hidden (GM) / ghost preview.
- **`W` while falling**: Trigger a 360-degree landing roll on ground contact.
- **`Mouse Wheel` (or `Alt + Wheel`) over a door icon**: Crack an unlocked animated door open or closed.

## Scene Controls (GM)

- **Drawings -> Trail Brush (`fa-brush`)**: Open the canvas blood brush HUD (`Paint` / `Eraser`, size, density, opacity, color, no-wash toggle, elevation, clear). Supports `Ctrl+Z` undo.
- **Tokens -> Splat Blood (`fa-droplet`)**: Spawn a splatter under selected tokens.
- **Tokens -> Wash Blood (`fa-droplet-slash`)**: Clear blood coat and stained soles on selected tokens.
- **Tokens -> Cinematic Effects (`fa-film`)**: Shown when at least one cut-in or finisher is registered.

## Document Flags

- **Token Config -> Appearance**:
  - `flags.showstopper.bloodColor`: Custom `#rrggbbaa` blood color.
  - `flags.showstopper.bloodDisabled`: Disable bleeding and bloodied coat on this token.
  - `flags.showstopper.footprintStyle`: `"auto" | "boot" | "paw" | "claw" | "hoof" | "slither" | "none"`.
- **Token Config -> Vision**:
  - `flags.showstopper.visionProfile`: `"auto" | "default" | "elf" | "dwarf" | "beast" | "dragon" | "undead" | "fey" | "none"`.
- **Ambient Light Config**:
  - `flags.showstopper.immersiveLight`: Per-light soft edge and photometric curve override.
- **Scene Region Behavior (`Blood Zone`)**:
  - Suppress bleeding/footprints or block rain washout inside the region.