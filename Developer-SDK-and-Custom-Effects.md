# Developer SDK and Custom Effects

Showstopper exposes a complete extension framework on `globalThis.showstopper` (`game.modules.get("showstopper").api`) so companion modules, world scripts, and macros can register custom **Cut-Ins** (`introductions`, `openings`, `endings`, or custom menu tabs) and **Finishers** without bundling or importing internal Showstopper files.

The **Cinematic Effects (`fa-film`)** toolbar button and **Actor Sheet Intro Config (`fa-clapperboard`)** button appear automatically as soon as at least one effect is registered.

---

## Lifecycle Hooks

Register your effects inside `showstopper.init` or `showstopper.ready` (or standard Foundry `ready` when checking `globalThis.showstopper`):

```js
Hooks.once("showstopper.ready", (api) => {
  // api === globalThis.showstopper
  console.log("Showstopper SDK ready:", api);
});
```

---

## 1. Registering Custom Cut-Ins (`showstopper.cutIns`)

Use `showstopper.cutIns.register(definition)` (or `registerIntro`, `registerOpening`, `registerEnding`) to create multiplayer-synced full-screen overlays with automatic `introQueue` serialization, per-effect user settings UI, actor portrait resolution, and safe teardown on scene change.

```js
Hooks.once("showstopper.ready", ({ cutIns }) => {
  cutIns.registerIntro({
    id: "crimson-spotlight-intro",
    name: "Crimson Spotlight",
    description: "Dramatic crimson title card for bosses and rivals.",
    icon: "fa-solid fa-masks-theater",
    settings: [
      {
        name: "accentColor",
        type: "color",
        label: "Accent Color",
        default: "#d53038"
      },
      {
        name: "holdMs",
        type: "range",
        label: "Display Duration (ms)",
        min: 1500,
        max: 6000,
        step: 250,
        default: 3200
      }
    ],
    styles: `
      .my-crimson-intro {
        display: flex;
        align-items: center;
        justify-content: center;
        gap: 2rem;
        background: radial-gradient(circle, rgba(25, 8, 14, 0.86), rgba(5, 4, 8, 0.96));
        color: #f4e8d8;
      }
      .my-crimson-intro img {
        max-height: 72vh;
        object-fit: contain;
      }
      .my-crimson-intro h1 {
        font-size: 3.2rem;
        margin: 0;
        text-transform: uppercase;
      }
    `,
    async render(payload, ctx) {
      const accent = ctx.settings.accentColor || "#d53038";
      const holdMs = Number(ctx.settings.holdMs) || 3200;

      await ctx.playSound();
      ctx.synth.playImpactBoom?.();

      const overlay = ctx.createOverlay({
        clickDelay: 400,
        autoCloseDelay: holdMs,
        fadeMs: 320,
        html: `
          <div class="my-crimson-intro-overlay my-crimson-intro">
            ${payload.portrait ? `<img src="${ctx.escapeHtml(payload.portrait)}" style="${ctx.escapeHtml(payload.portraitStyle || "")}" />` : ""}
            <div>
              <h1 style="color: ${ctx.escapeHtml(accent)}">${ctx.escapeHtml(payload.displayName || "Unknown")}</h1>
              ${payload.title ? `<p>${ctx.escapeHtml(payload.title)}</p>` : ""}
            </div>
          </div>
        `
      });

      await overlay.done;
    }
  });
});
```

### Playing & Previewing Cut-Ins

```js
// Broadcast to all connected clients
await showstopper.cutIns.play("crimson-spotlight-intro", {
  token: canvas.tokens.controlled[0]
});

// Preview locally on your screen only
await showstopper.cutIns.preview("crimson-spotlight-intro", {
  token: canvas.tokens.controlled[0]
});

// Play the preferred intro configured on an Actor's sheet
await showstopper.playActorIntro(actor);

// Add a custom tab category to the Cinema Menu
showstopper.cutIns.registerCategory({
  id: "interludes",
  label: "Interludes",
  icon: "fa-solid fa-hourglass-half",
  hideWhenEmpty: true
});
```

---

## 2. Registering Custom Finishers (`showstopper.finishers`)

Finishers run directly on the Foundry PIXI canvas inside `canvas.primary` (respecting scene darkness and lighting), slicing the victim token (and its Dynamic Token Ring) into an animated sprite-tile mosaic with seeded deterministic PRNG (`ctx.rand`, `ctx.pick`, `ctx.chance`) so particles and shards match pixel-for-pixel across every connected client.

```js
Hooks.once("showstopper.ready", ({ finishers }) => {
  const { Ease } = finishers;

  finishers.register({
    id: "radiant-shatter-finisher",
    name: "Radiant Shatter",
    description: "Strikes the target and scatters golden light shards.",
    icon: "fa-solid fa-sun",
    damageType: "radiant",       // optional D&D 5e damage-type binding
    synth: "holy",               // procedural WebAudio flavor
    playback: { duration: 2600, camera: true },
    // aftermath: "ringOnly",    // optional: leave a ring-only corpse marker instead of deleting

    async play(ctx) {
      // 1. Optional melee lunge from the controlled attacker token
      await ctx.dashStrike({ ms: 240, color: 0xffe082, strength: 1.0 });

      // 2. Capture victim token into a 7x7 sprite mosaic (hides original token automatically)
      const cap = ctx.capture({ cols: 7, rows: 7 });
      if (!cap) return;

      ctx.zoomCamera({ scale: 1.35, ms: 260, holdMs: 1400 });
      ctx.flash({ color: 0xfff3c4, radius: ctx.grid * 1.4, ms: 260 });
      ctx.shockwave({ color: 0xffd54f, r0: ctx.grid * 0.2, r1: ctx.grid * 1.8, ms: 520 });
      ctx.shake({ ms: 320, intensity: 10 });

      // 3. Tint and scatter every captured body tile away from the attacker
      const dir = ctx.dirFromAttacker;
      const tasks = [];

      cap.eachTile((t) => {
        ctx.tweenTileTint(t, 0xffe082, { ms: 220, ease: Ease.outQuad });

        const spread = ctx.rand(-0.7, 0.7);
        const cos = Math.cos(spread);
        const sin = Math.sin(spread);
        const vx = (dir.x * cos - dir.y * sin) * ctx.grid * ctx.rand(0.9, 2.1);
        const vy = (dir.x * sin + dir.y * cos) * ctx.grid * ctx.rand(0.9, 2.1);
        const state = { p: 0 };
        const startX = t.hx;
        const startY = t.hy;

        tasks.push(
          ctx.tween(state, { p: 1 }, {
            delay: Math.round((1 - t.v) * 140),
            ms: 720,
            ease: Ease.outCubic,
            onUpdate: (k) => {
              const sp = t.sprite;
              if (!sp || sp.destroyed) return;
              sp.x = startX + vx * k;
              sp.y = startY + vy * k;
              sp.rotation = k * ctx.rand(-1.8, 1.8);
              sp.alpha = 1 - k;
            }
          })
        );
      });

      await Promise.all(tasks);
    }
  });
});
```

### Triggering Finishers Programmatically

```js
// Play on current user targets (or explicit token array)
await showstopper.finishers.play("radiant-shatter-finisher", Array.from(game.user.targets));

// Play the first enabled finisher bound to a specific damage type
await showstopper.finishers.playForDamage("radiant", [victimToken]);

// Restore a token that was left in corpse / ring-only aftermath state
await showstopper.finishers.clearCorpse(victimToken);
```

### Procedural Finisher Sound Flavors (`showstopper.finisherSounds`)

```js
// Inspect built-in WebAudio synth flavors or register your own
console.log(showstopper.finisherSounds.getFlavors());
showstopper.finisherSounds.play("thunder", { volume: 0.8 });
showstopper.finisherSounds.register("my-laser", (ctx, volume) => {
  // custom WebAudio node graph
});
```