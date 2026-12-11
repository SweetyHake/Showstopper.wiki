# Roll Statistics

In **D&D 5e (`dnd5e` 6.0+)**, Showstopper automatically records combat and d20 roll statistics across both the **current session** and the **all-time campaign**, accessible from Actor Sheet header controls (`fa-chart-column`), **Game Settings -> Showstopper -> Roll Statistics**, or `showstopper.stats.open()`.

---

## What Is Tracked

- **D20 Rolls & Dice Karma** — Attack rolls, saving throws, ability checks, skill checks, natural 20s, natural 1s, roll averages, streaks, and luck/karma analytics.
- **Authoritative Damage & Healing** — Tracked directly from actual HP deltas on `dnd5e.preApplyDamage` (eliminating overkill inflation on corpses and overhealing inflation, and automatically rolling back stats when Midi-QOL's undo-damage button is clicked).
- **Weapons, Spells & Damage Types** — Per-character breakdowns of most-used weapons, spells, hit rates, max single-hit records, kills, and damage dealt/taken by damage type.
- **Summon Attribution** — Damage, healing, and kills performed by summoned creatures (`dnd5e` summons, `chris-premades`, `foundry-summons`, `automated-evocations`, `warpgate`, `cat`) are automatically credited to their summoner without double-counting party KPIs.
- **Synergy, Drama & Hottest Round** — Ally healing/support synergy pairs, nemesis/vendetta tracking, survival metrics (times downed, death saves), and combat round highlights.
- **Live Rolls Feed & Chat Export** — Searchable roll log with player/character filtering and one-click formatted exports to Foundry chat.

---

## Statistics Scripting API (`showstopper.stats`)

```js
// Open the statistics window (optionally focused on a specific Actor or UUID)
showstopper.stats.open();
showstopper.stats.open(actor);

// Read stats for one character ("session" | "all")
const charStats = showstopper.stats.getActorStats(actor, "session");

// Read aggregated stats for all active characters (optionally PCs only)
const partyStats = showstopper.stats.getAllStats("session", {
  pcOnly: true,
  includeInactive: false
});

// Read the recent roll log array
const recentRolls = showstopper.stats.getLog();

// Export a character card or party summary to Foundry chat
await showstopper.stats.exportToChat(actor, "session");
await showstopper.stats.exportSummaryToChat("session", { pcOnly: true });

// Rotate to a new session (GM only; pass confirm: false for headless macro rotation)
await showstopper.stats.newSession({ confirm: true });
```