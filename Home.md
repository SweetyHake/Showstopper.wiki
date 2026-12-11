# Showstopper Wiki

**Showstopper** is a cinematic enhancement, combat choreography, dynamic blood, 2.5D movement, lighting, UI, and analytics module for **Foundry VTT v14**.

Every subsystem is designed for smooth 60 FPS canvas rendering, native multiplayer synchronization over Foundry's built-in module socket (`socketlib` is not required), and clean programmatic control via `globalThis.showstopper` (`game.modules.get("showstopper").api`).

---

## Documentation Map

### Table Setup & Controls
- **[[Configuration and Controls|Configuration-and-Controls]]** — Settings menus, world vs. client preferences, keybindings, scene tools, and per-document flags.

### Core Subsystems
- **[[Combat Animations and Damage Numbers|Combat-Animations-and-Damage-Numbers]]** — Melee, ranged, firearm, and spell attack choreography, close-dodge slow-motion reactions, Automated Animations sync, mesh tweening, and arcing damage numbers.
- **[[Dynamic Blood and Trail Brush|Dynamic-Blood-and-Trail-Brush]]** — Directional splatters, death pools, footprints, drying and rain washout, bloodied token overlays (including video-token motion tracking), blood zones, and the GM Trail Brush HUD.
- **[[Token Movement and Elevation|Token-Movement-and-Elevation]]** — Grounded strides, jump arcs, aerial hover, swimming, climbing, crawling, burrowing, fall plunges with parkour landing rolls, and 2.5D elevation perspective.
- **[[Lighting, Doors, and Vision|Lighting-Doors-and-Vision]]** — Soft light edges, photometric falloff, creature peripheral vision profiles, Token-Eye preview, outdoor cave light spill, animated door lighting, and mouse-wheel door peeking.
- **[[UI, Portraits, Camera, and Vignettes|UI-Portraits-Camera-and-Vignettes]]** — Player portrait dock with voice activity and raised-hand requests, live token drag preview, health and condition vignettes, smooth camera & UI scroll, cinematic letterbox bars, and inventory toast notifications.
- **[[Roll Statistics|Roll-Statistics]]** — Session and campaign combat & roll analytics for D&D 5e (`dnd5e` 6.0+), summon attribution, dice karma, ally synergy, and chat exports.

### Scripting & Extension SDK
- **[[Time Dilation API|Time-Dilation-API]]** — Real-time global slow-motion and complete time stop (`1-100%`), layered time ramps, video/Sequencer/audio warp, and **token ignore lists** for tokens that move normally while time is slowed or stopped.
- **[[Developer SDK and Custom Effects|Developer-SDK-and-Custom-Effects]]** — Registering custom cut-ins (`introductions`, `openings`, `endings`, custom menu tabs) and token-destruction `finishers` with `FinisherRunner`.

---

## Installation

Install directly in Foundry VTT (**Setup -> Add-on Modules -> Install Module**) using the manifest URL:

```text
https://github.com/SweetyHake/Showstopper/releases/latest/download/module.json
```

Or download `showstopper.zip` from the [Latest Release](https://github.com/SweetyHake/Showstopper/releases/latest) and extract it into `<FoundryData>/Data/modules/showstopper`.

---

## System & Module Compatibility

| Feature | System Requirement | Optional Integrations |
| :--- | :--- | :--- |
| **Time Dilation & Token Ignore** | Any system (Foundry v14) | **Sequencer**, **JB2A** |
| **Dynamic Blood & Trail Brush** | Any system (D&D 5e auto-triggers) | **Wild Canvas**, **3D Canvas** (`levels-3d-preview`) |
| **2.5D Token Movement & Elevation** | Any system (D&D 5e sheet speeds) | **Wild Canvas**, **3D Canvas** (`levels-3d-preview`) |
| **Immersive Lighting, Doors & Peek** | Any system (Foundry v14) | **Boundless** |
| **Portraits, Camera, Scroll & Vignettes** | Any system (Foundry v14) | Native WebRTC / external voice modes |
| **Inventory Notifications & Rarity** | `dnd5e`, `pf2e`, `sf2e` | Respects unidentified items |
| **Combat Attack Choreography** | `dnd5e` (v6.0+) | **Midi-QOL**, **Sequencer**, **JB2A**, **Automated Animations**, **3D Canvas** |
| **Roll Statistics** | `dnd5e` (v6.0+) | **Midi-QOL** (including undo damage tracking) |
| **Cut-In & Finisher Extension SDK** | Any system (Foundry v14) | **Sequencer**, **JB2A** |