# Token Movement and Elevation

Showstopper enhances Foundry VTT v14 token movement with physically responsive 2.5D motion modes, automatic movement-speed scaling, vertical physics, and elevation perspective.

---

## Movement Modes

Each movement mode can be toggled individually in **Game Settings -> Showstopper -> Token Movement & Elevation**:

- **Walk & Run (`walk`)** — Rhythmic grounded step bounce, directional lean, seamless WASD step-phase continuation across chained cells, and smooth post-step settling.
- **Jump (`jump`)** — Parabolic jump arcs across horizontal gaps or upward onto unsupported elevations (`_ssAirJump`), with squash-and-stretch launch and landing compression.
- **Fly & Idle Hover (`fly`)** — Smooth takeoff lift, gentle airborne idle bobbing, forward banking into flight turns, and inertial braking when releasing WASD keys. Automatically detects innate fly speeds on D&D 5e actor sheets when elevated above supporting surfaces.
- **Swim (`swim`)** — Buoyant water bobbing and stroke cadence when using the `swim` movement action or `swimming` status (integrates with **Wild Canvas** water surfaces for takeoff/landing splashes).
- **Climb, Crawl & Burrow (`climb`, `crawl`, `burrow`)** — Distinct body kinematics for climbing walls, prone/crawling movement, and subterranean burrowing with clod and dust debris particles.
- **Fall Plunge & Parkour Landing Roll (`fall`)** — High-speed gravitational dive when stepping off roofs, bridges, or losing flight altitude, synchronized with D&D 5e `Falling` status and landing impact. Holding **`W`** before ground contact latches a 360-degree parkour landing roll across all clients.

---

## 2.5D Elevation Perspective

Tokens above or below the observer's elevation gain realistic depth cues:
- **Elevation Scale** — High-altitude tokens scale up toward the camera while tokens below the base floor compress subtly.
- **Dynamic Ground Shadows** — Soft projected ground shadow offset and softened by height above the supporting surface (floors, overhead tiles, `defineSurface` regions, or supporting tokens).
- **360° Camera Parallax** — Subtle perspective shift relative to screen center as the camera pans around airborne tokens and overhead tiles.
- **Depth-of-Field Blur** — Optional focus blur on extreme altitude differences while keeping low-altitude tokens crisp.
- **Airborne Auto-Zoom** — Automatically widens camera framing when controlling high-altitude flyers so tokens stay comfortably in view.

All token movement animations and vertical physics obey [[Time Dilation|Time-Dilation-API]] and continue at full `1.0x` speed for tokens added to the time-dilation ignore list.

---

## Token Movement API (`showstopper.tokenMovement`)

```js
const token = canvas.tokens.controlled[0];

// Query current movement settings and token vertical state
const settings = showstopper.tokenMovement.getTokenMovementSettings();
const isFlying = showstopper.tokenMovement.isTokenInFlyMode(token);
const isFalling = showstopper.tokenMovement.isTokenFalling(token);
const supportElev = showstopper.tokenMovement.getTokenSupportElevation(token);

// Force a perspective or hover state resync on a token or the entire scene
showstopper.tokenMovement.syncTokenFlyHover(token);
showstopper.tokenMovement.syncElevationPerspective();

// Override or reset the observer viewpoint altitude (null = follow controlled token)
showstopper.tokenMovement.setObserverElevation(30);
showstopper.tokenMovement.setObserverElevation(null);

// Clear transient jump/hover visual offsets
showstopper.tokenMovement.clearJumpStateForToken(token);
```