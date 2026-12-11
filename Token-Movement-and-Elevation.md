# Token Movement and Elevation

## Movement Modes

Each mode can be toggled in **Game Settings -> Showstopper -> Token Movement & Elevation**:

- **`walk`**: Step bounce, directional lean, continuous WASD step phase across grid cells.
- **`jump`**: Parabolic arcs across horizontal moves or upward elevation jumps.
- **`fly`**: Takeoff lift, idle hover bobbing, turn banking, inertial braking. Auto-detects D&D 5e fly speeds above ground.
- **`swim`**: Water bobbing and stroke motion (`swim` action or `swimming` status).
- **`climb`, `crawl`, `burrow`**: Wall climb, prone crawl, and underground burrow with clod/dust particles.
- **`fall`**: Gravitational dive when losing support or dropping elevation. Hold **`W`** before impact for a 360-degree landing roll.

## 2.5D Elevation Perspective

- **Scale**: Tokens above the observer scale up; tokens below the base floor scale down.
- **Ground Shadows**: Projected onto the supporting floor, tile, `defineSurface` region, or token below.
- **Parallax & DoF**: Camera parallax shift on elevated tokens/overhead tiles and optional high-altitude depth-of-field blur.
- **Auto-Zoom**: Widens camera zoom while controlling high-altitude tokens.

## `showstopper.tokenMovement` API

```js
const token = canvas.tokens.controlled[0];

showstopper.tokenMovement.getTokenMovementSettings();
showstopper.tokenMovement.isTokenInFlyMode(token);
showstopper.tokenMovement.isTokenFalling(token);
showstopper.tokenMovement.getTokenSupportElevation(token);

showstopper.tokenMovement.syncTokenFlyHover(token);
showstopper.tokenMovement.syncElevationPerspective();

// Override observer altitude (null = follow controlled token)
showstopper.tokenMovement.setObserverElevation(30);
showstopper.tokenMovement.setObserverElevation(null);

showstopper.tokenMovement.clearJumpStateForToken(token);
```