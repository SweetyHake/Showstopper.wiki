# Showstopper

Foundry VTT v14 module for combat animations, blood decals, 2.5D token movement, lighting, player portraits, and roll statistics.

Public API lives on `globalThis.showstopper` (also exposed at `game.modules.get("showstopper").api`). `socketlib` is not required.

## Pages

- [[Configuration and Controls|Configuration-and-Controls]]: Settings windows, keybindings, scene tools, and document flags.
- [[Combat Animations and Damage Numbers|Combat-Animations-and-Damage-Numbers]]: Attack animations, close-dodge slow motion, Automated Animations sync, `meshAnim`, and damage numbers.
- [[Dynamic Blood and Trail Brush|Dynamic-Blood-and-Trail-Brush]]: Hit splatters, death pools, footprints, drying, rain washout, bloodied token coat, and GM trail brush.
- [[Token Movement and Elevation|Token-Movement-and-Elevation]]: Movement animations, jump arcs, flight, falling, and 2.5D elevation perspective.
- [[Lighting, Doors, and Vision|Lighting-Doors-and-Vision]]: Light falloff, creature vision profiles, outdoor light spill, animated door lighting, and mouse-wheel door peek.
- [[UI, Portraits, Camera, and Vignettes|UI-Portraits-Camera-and-Vignettes]]: Portrait dock, raised-hand queue, drag preview, vignettes, smooth camera, smooth scroll, letterbox bars, and inventory toasts.
- [[Roll Statistics|Roll-Statistics]]: Session and campaign roll tracking for D&D 5e (`dnd5e` 6.0+).
- [[Time Dilation API|Time-Dilation-API]]: Global slow motion and time stop (`1-100%`), audio/video sync, and token ignore lists.
- [[Developer SDK and Custom Effects|Developer-SDK-and-Custom-Effects]]: Custom cut-ins (`introductions`, `openings`, `endings`) and token finishers.

## Installation

Manifest URL (**Setup -> Add-on Modules -> Install Module**):

```text
https://github.com/SweetyHake/Showstopper/releases/latest/download/module.json
```

Manual install: download `showstopper.zip` from [Releases](https://github.com/SweetyHake/Showstopper/releases/latest) and extract into `<FoundryData>/Data/modules/showstopper`.

## Compatibility

| Feature | System | Optional Modules |
| :--- | :--- | :--- |
| Time Dilation & Token Ignore | Any (v14) | Sequencer, JB2A |
| Blood & Trail Brush | Any (auto-triggers in `dnd5e`) | Wild Canvas, 3D Canvas (`levels-3d-preview`) |
| 2.5D Movement & Elevation | Any (sheet speeds in `dnd5e`) | Wild Canvas, 3D Canvas (`levels-3d-preview`) |
| Lighting, Doors & Peek | Any (v14) | Boundless |
| Portraits, Camera, Scroll & Vignettes | Any (v14) | WebRTC voice |
| Inventory Notifications | `dnd5e`, `pf2e`, `sf2e` | - |
| Combat Animations | `dnd5e` 6.0+ | Midi-QOL, Sequencer, JB2A, Automated Animations, 3D Canvas |
| Roll Statistics | `dnd5e` 6.0+ | Midi-QOL |
| Cut-In & Finisher SDK | Any (v14) | Sequencer, JB2A |