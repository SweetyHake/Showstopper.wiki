# Developer SDK and Custom Effects

Register custom cut-ins (`introductions`, `openings`, `endings`, or custom tabs) and token finishers through `globalThis.showstopper` without importing internal module files.

The **Cinematic Effects (`fa-film`)** scene button and **Actor Sheet Intro Config (`fa-clapperboard`)** button stay hidden until at least one effect is registered.

## Lifecycle Hooks

```js
Hooks.once("showstopper.ready", (api) => {
  // Register effects here
});
```

## 1. Custom Cut-Ins (`showstopper.cutIns`)

```js
Hooks.once("showstopper.ready", ({ cutIns }) => {
  cutIns.registerIntro({
    id: "boss-card-intro",
    name: "Boss Card",
    description: "Title card overlay for actors.",
    icon: "fa-solid fa-masks-theater",
    settings: [
      { name: "accentColor", type: "color", label: "Accent Color", default: "#d53038" },
      { name: "holdMs", type: "range", label: "Duration (ms)", min: 1500, max: 6000, step: 250, default: 3200 }
    ],
    styles: `
      .boss-card-intro {
        display: flex;
        align-items: center;
        justify-content: center;
        gap: 2rem;
        background: rgba(8, 6, 12, 0.92);
        color: #f4e8d8;
      }
      .boss-card-intro img { max-height: 70vh; object-fit: contain; }
      .boss-card-intro h1 { font-size: 3rem; margin: 0; }
    `,
    async render(payload, ctx) {
      const accent = ctx.settings.accentColor || "#d53038";
      const holdMs = Number(ctx.settings.holdMs) || 3200;

      await ctx.playSound();

      const overlay = ctx.createOverlay({
        clickDelay: 400,
        autoCloseDelay: holdMs,
        fadeMs: 300,
        html: `
          <div class="boss-card-intro-overlay boss-card-intro">
            ${payload.portrait ? `<img src="${ctx.escapeHtml(payload.portrait)}" style="${ctx.escapeHtml(payload.portraitStyle || "")}" />` : ""}
            <div>
              <h1 style="color: ${ctx.escapeHtml(accent)}">${ctx.escapeHtml(payload.displayName || "")}</h1>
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

### Playback & Categories

```js
await showstopper.cutIns.play("boss-card-intro", { token: canvas.tokens.controlled[0] });
await showstopper.cutIns.preview("boss-card-intro", { token: canvas.tokens.controlled[0] });
await showstopper.playActorIntro(actor);

showstopper.cutIns.registerCategory({
  id: "interludes",
  label: "Interludes",
  icon: "fa-solid fa-hourglass-half",
  hideWhenEmpty: true
});
```

## 2. Custom Finishers (`showstopper.finishers`)

Finishers slice the target token (and its Dynamic Token Ring) into sprite tiles inside `canvas.primary` with a seeded PRNG (`ctx.rand`, `ctx.pick`, `ctx.chance`) synced across clients.

```js
Hooks.once("showstopper.ready", ({ finishers }) => {
  const { Ease } = finishers;

  finishers.register({
    id: "radiant-shatter-finisher",
    name: "Radiant Shatter",
    description: "Splits the target into light shards.",
    icon: "fa-solid fa-sun",
    damageType: "radiant",
    synth: "holy",
    playback: { duration: 2600, camera: true },
    // aftermath: "ringOnly", // keep token as a ring-only marker instead of deleting

    async play(ctx) {
      await ctx.dashStrike({ ms: 240, color: 0xffe082, strength: 1.0 });

      const cap = ctx.capture({ cols: 7, rows: 7 });
      if (!cap) return;

      ctx.zoomCamera({ scale: 1.35, ms: 260, holdMs: 1400 });
      ctx.flash({ color: 0xfff3c4, radius: ctx.grid * 1.4, ms: 260 });
      ctx.shockwave({ color: 0xffd54f, r0: ctx.grid * 0.2, r1: ctx.grid * 1.8, ms: 520 });
      ctx.shake({ ms: 320, intensity: 10 });

      const dir = ctx.dirFromAttacker;
      const tasks = [];

      cap.eachTile((t) => {
        ctx.tweenTileTint(t, 0xffe082, { ms: 220, ease: Ease.outQuad });

        const spread = ctx.rand(-0.7, 0.7);
        const cos = Math.cos(spread), sin = Math.sin(spread);
        const vx = (dir.x * cos - dir.y * sin) * ctx.grid * ctx.rand(0.9, 2.1);
        const vy = (dir.x * sin + dir.y * cos) * ctx.grid * ctx.rand(0.9, 2.1);
        const state = { p: 0 };
        const x0 = t.hx, y0 = t.hy;

        tasks.push(
          ctx.tween(state, { p: 1 }, {
            delay: Math.round((1 - t.v) * 140),
            ms: 720,
            ease: Ease.outCubic,
            onUpdate: (k) => {
              const sp = t.sprite;
              if (!sp || sp.destroyed) return;
              sp.x = x0 + vx * k;
              sp.y = y0 + vy * k;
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

### Triggering Finishers & Audio

```js
await showstopper.finishers.play("radiant-shatter-finisher", Array.from(game.user.targets));
await showstopper.finishers.playForDamage("radiant", [victimToken]);
await showstopper.finishers.clearCorpse(victimToken);

showstopper.finisherSounds.getFlavors();
showstopper.finisherSounds.play("thunder", { volume: 0.8 });
```