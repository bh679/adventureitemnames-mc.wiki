# Features

Player-facing additions on top of the core "every rolled item gets a name"
behaviour. This page lists features that are visible in-game — items,
commands, or world-gen — rather than the corpus organisation, which lives
on [Data Organization](Data-Organization).

---

## Random Chest

**Added:** v0.6.0
**Item id:** `adventureitemnames:random_chest`
**Creative tab:** Tools & Utilities
**Requires:** OP-2 (server-op permission level 2)

A testing item for browsing AIN naming output without authoring loot
tables or hunting for naturally-spawned chests. Right-click any block
face → a vanilla chest appears with all 27 slots filled, each holding a
single-count stack of a different AIN-nameable item, each named through
`NameComposer.applyName`.

### Behaviour

- The placement target is the neighbour of the clicked face (replaces tall
  grass, snow layers, or any other `canBeReplaced()` block). If the
  neighbour isn't replaceable, the clicked block is used if *it* is
  replaceable. Otherwise placement is refused with a yellow action-bar
  notice and the item is not consumed.
- The chest faces the placer (`player.getDirection().getOpposite()`),
  forced single (never bonds with an adjacent chest).
- The nameable pool is rebuilt on every placement, so selector edits
  visible after `/reload` reflect on the next chest you place.
- Survival players have the chest consume one count from the hotbar.
  Creative players keep the stack.
- Non-OP players (permission level < 2) see a red action-bar
  `Random Chest is OP-only` denial; no chest is placed.

### How to get one

```
/give @s adventureitemnames:random_chest
```

It also appears in the creative inventory under **Tools & Utilities**.

### What it's for

- Eyeballing naming output across the full pool of selector-matched items
  in a single click.
- Iterating on new selectors / pools / chains and seeing the effect
  immediately on the next placement (no relog, just `/reload`).
- Triaging "is this nameable?" — items that show up named in a chest
  match an AIN selector; items that don't, don't.
