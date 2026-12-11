# Roll Statistics

Tracks session and campaign combat/d20 rolls in **D&D 5e (`dnd5e` 6.0+)**. Open from Actor Sheet header buttons, **Game Settings -> Showstopper -> Roll Statistics**, or `showstopper.stats.open()`.

## Tracked Data

- **D20 Rolls**: Attacks, saves, ability checks, skills, nat 20s/1s, averages, streaks.
- **Damage & Healing**: Recorded from actual HP deltas on `dnd5e.preApplyDamage` (no overkill or overheal inflation; reverses automatically on Midi-QOL undo).
- **Breakdowns**: Per-weapon, per-spell, and per-damage-type totals, kills, hit rates, single-hit records, times downed, death saves.
- **Summons**: Damage, healing, and kills by summoned creatures are credited to their summoner without double-counting party totals.
- **Analytics & Feed**: Ally support pairs, nemesis tracking, hottest combat round, searchable roll feed, chat export.

## `showstopper.stats` API

```js
showstopper.stats.open();
showstopper.stats.open(actor);

const charStats = showstopper.stats.getActorStats(actor, "session"); // "session" | "all"
const partyStats = showstopper.stats.getAllStats("session", {
  pcOnly: true,
  includeInactive: false
});
const log = showstopper.stats.getLog();

await showstopper.stats.exportToChat(actor, "session");
await showstopper.stats.exportSummaryToChat("session", { pcOnly: true });

// Start a new session (GM only)
await showstopper.stats.newSession({ confirm: true });
```