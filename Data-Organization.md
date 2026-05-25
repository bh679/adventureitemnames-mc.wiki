# Data Organization

This page documents how Adventure Item Names' naming corpus is laid out
on disk and what each file contributes. Every name the mod produces is
composed from these JSON files at runtime, and every entry below links
directly to the file on GitHub so you can browse or fork it.

If you want to extend the corpus with your own datapack, see
[Extending with a datapack](https://github.com/bh679/adventureitemnames-mc#extending-with-a-datapack)
in the README.

---

## The three layers

The naming corpus is a small, opinionated three-layer system. Each
layer is one file per JSON document and lives under
[`src/main/resources/data/adventureitemnames/naming/`](https://github.com/bh679/adventureitemnames-mc/tree/main/src/main/resources/data/adventureitemnames/naming).

| Layer | Folder | What it is |
|---|---|---|
| **Selectors** | [`naming/selectors/`](https://github.com/bh679/adventureitemnames-mc/tree/main/src/main/resources/data/adventureitemnames/naming/selectors) | Bind an item tag (e.g. `minecraft:swords`) to a chain. One file per item type. |
| **Chains** | [`naming/chains/`](https://github.com/bh679/adventureitemnames-mc/tree/main/src/main/resources/data/adventureitemnames/naming/chains) | An ordered recipe of segments. Each segment fires with a probability, picks a weighted ref, and prepends a connector. |
| **Pools** | [`naming/pools/`](https://github.com/bh679/adventureitemnames-mc/tree/main/src/main/resources/data/adventureitemnames/naming/pools) | A flat list of candidate words or phrases. Optionally restricted to specific item tags. |

The flow on every loot roll is:

```
loot table rolls an item
        │
        ▼
selector for the item's tag        ← naming/selectors/*.json
        │ picks tier (plain or enchanted)
        ▼
chain                              ← naming/chains/*.json
        │ iterates segments, each picks a weighted ref
        ▼
pool / context ref / nested chain  ← naming/pools/*.json
        │ returns a string
        ▼
final name → CUSTOM_NAME on the ItemStack
```

A complete worked example is at the bottom of this page:
[Worked example](#worked-example).

---

## Directory map

```
src/main/resources/data/
├── adventureitemnames/
│   ├── loot_modifiers/                    (NeoForge GLM bindings)
│   ├── naming/
│   │   ├── pools/      ← 38 pool files, ~1,287 entries total
│   │   ├── chains/     ← 4 chain files
│   │   └── selectors/  ← 11 selector files
│   └── tags/
│       └── item/
│           ├── bows.json                    (custom item tag, bow + crossbow)
│           └── shields.json                 (custom item tag)
└── neoforge/
    └── loot_modifiers/                      (global registration)
```

[Browse the full tree on GitHub →](https://github.com/bh679/adventureitemnames-mc/tree/main/src/main/resources/data)

---

## Selectors (11)

Each selector binds an item tag to two chains: one for plain items and
one for enchanted items. The first registered selector whose
`applies_to` tag matches an item wins.

Every shipped selector uses the same pair —
[`weapon_name_short`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/chains/weapon_name_short.json)
for plain items,
[`weapon_name_full`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/chains/weapon_name_full.json)
for enchanted items — so the only difference between selectors today is
which item tag they bind to.

| Selector file | `applies_to` tag | Tier: plain | Tier: enchanted |
|---|---|---|---|
| [`sword.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/selectors/sword.json) | `minecraft:swords` | `weapon_name_short` | `weapon_name_full` |
| [`axe.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/selectors/axe.json) | `minecraft:axes` | `weapon_name_short` | `weapon_name_full` |
| [`pickaxe.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/selectors/pickaxe.json) | `minecraft:pickaxes` | `weapon_name_short` | `weapon_name_full` |
| [`shovel.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/selectors/shovel.json) | `minecraft:shovels` | `weapon_name_short` | `weapon_name_full` |
| [`hoe.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/selectors/hoe.json) | `minecraft:hoes` | `weapon_name_short` | `weapon_name_full` |
| [`bow.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/selectors/bow.json) | `adventureitemnames:bows` | `weapon_name_short` | `weapon_name_full` |
| [`helmet.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/selectors/helmet.json) | `minecraft:head_armor` | `weapon_name_short` | `weapon_name_full` |
| [`chestplate.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/selectors/chestplate.json) | `minecraft:chest_armor` | `weapon_name_short` | `weapon_name_full` |
| [`leggings.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/selectors/leggings.json) | `minecraft:leg_armor` | `weapon_name_short` | `weapon_name_full` |
| [`boots.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/selectors/boots.json) | `minecraft:foot_armor` | `weapon_name_short` | `weapon_name_full` |
| [`shield.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/selectors/shield.json) | `adventureitemnames:shields` | `weapon_name_short` | `weapon_name_full` |

Notes:
- `adventureitemnames:shields` is a custom item tag declared in
  [`tags/item/shields.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/tags/item/shields.json)
  because vanilla Minecraft does not ship a `minecraft:shields` tag.
- `adventureitemnames:bows` is a custom item tag declared in
  [`tags/item/bows.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/tags/item/bows.json),
  covering both `minecraft:bow` and `minecraft:crossbow` so projectile
  weapons share one selector + chain pair (added v0.9.0).
- The tag folder is `tags/item/` (singular) per the MC 1.21 datapack
  format. Files placed under the pre-1.21 plural path `tags/items/`
  are silently ignored.

---

## Chains (4)

A chain is an ordered list of segments. Each segment has:

- `refs`: weighted alternatives (a pool ID, a chain ID, or a context ref)
- `chance`: probability the segment fires at all (e.g. `0.4` = 40%)
- `connection`: string prepended to the picked ref's text (e.g. `" of "`)
- `newline`: whether to insert a line break before this segment

| Chain | Role |
|---|---|
| [`weapon_name_short.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/chains/weapon_name_short.json) | Used for **plain** (un-enchanted) items. Picks exactly one `title_combinations` and stops. Produces names like *"Princess of Silver"*. |
| [`weapon_name_full.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/chains/weapon_name_full.json) | Used for **enchanted** items. Picks up to four `title_combinations` joined by ` `, `, `, `. ` (with a newline on the last). Produces multi-clause names like *"King of Fire, Prince of the Plains. The Reaper"*. |
| [`title_combinations.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/chains/title_combinations.json) | The workhorse. Picks a `title_prefix` ("King", "Whispering"), then `" of "` + a weighted theme pool. Most of the corpus is referenced from here. |
| [`material_or_element.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/chains/material_or_element.json) | 50/50 between the item's actual material (`Iron`, `Diamond`, `Netherite`, …) via the `context/item_material` ref, and a poetic alternative from the [`elements`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/pools/elements.json) pool. |

---

## Pools (38)

Pools are flat lists of entries. An entry is either:

```json
{ "text": "Princess" }
```

…or item-tag-restricted, only valid for matching item types:

```json
{ "text": "Blade", "item_types": ["minecraft:swords"] }
```

### Structural pools

These provide the skeleton of a name (prefix, post-prefix, full
ready-made title, or item-type synonym).

| Pool | Entries | Sample | Used in |
|---|---|---|---|
| [`title_prefix.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/pools/title_prefix.json) | 99 | Princess, Prince, Queen, King, Whispering | First segment of every name (via `title_combinations`) |
| [`title_post_prefix.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/pools/title_post_prefix.json) | 34 | All Things, The Banished, Men, Plague | "of …" tail, weighted highest in `title_combinations` |
| [`titles.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/pools/titles.json) | 53 | The Immortal, The Reaper, The Bringer of Truth | "of …" tail, alt to post-prefix |
| [`type_synonyms.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/pools/type_synonyms.json) | 84 | Blade / Cleaver / Saber (swords); Hoofs / Stompers (boots); Bulwark (shields) | Item-type-restricted alternatives |

### Generic theme pools

These supply "of X" thematic content. Every entry is unrestricted.

| Pool | Entries | Sample |
|---|---|---|
| [`animals.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/pools/animals.json) | 23 | Puppies, Bats |
| [`colors.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/pools/colors.json) | 27 | Red, Aquamarine, Indigo |
| [`discord_people.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/pools/discord_people.json) | 58 | Discord handles from the dev community |
| [`elements.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/pools/elements.json) | 14 | Mithril, Fire, Ice, The Night, Runes |
| [`feelings.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/pools/feelings.json) | 16 | Doom, Irony |
| [`food.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/pools/food.json) | 11 | Butter, Bubblegum |
| [`inclusion.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/pools/inclusion.json) | 16 | Sexuality, Positive Masculinity |
| [`math.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/pools/math.json) | 23 | Infinity, Rationality |
| [`music.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/pools/music.json) | 15 | Music, Rock |
| [`names.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/pools/names.json) | 258 | Generic given names — the biggest pool |
| [`people.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/pools/people.json) | 20 | Brennan Hatton, Bernie Sanders |
| [`places.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/pools/places.json) | 30 | Cities, regions, fictional locales |
| [`technology.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/pools/technology.json) | 15 | The Developer, Binary |
| [`wholesome_things.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/pools/wholesome_things.json) | 15 | Cute Things, Good Things |

### Minecraft-themed pools

These reference Minecraft lore, mobs, biomes, and community.

| Pool | Entries | Sample |
|---|---|---|
| [`mc_animals.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/pools/mc_animals.json) | 36 | Cow, Pig, Sheep, Chicken |
| [`mc_biomes.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/pools/mc_biomes.json) | 26 | Plains, Desert, Forest, Jungle |
| [`mc_dimensions.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/pools/mc_dimensions.json) | 5 | Overworld, The Nether, The End, The Void |
| [`mc_enchantments.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/pools/mc_enchantments.json) | 42 | Sharpness, Smite, Bane of Arthropods |
| [`mc_events.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/pools/mc_events.json) | 12 | Raid, Patrol, Trial, Sunrise |
| [`mc_hostile_mobs.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/pools/mc_hostile_mobs.json) | 35 | Creeper, Zombie, Skeleton, Spider |
| [`mc_lore.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/pools/mc_lore.json) | 20 | Herobrine, The Old Builders, The Painter |
| [`mc_minigames.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/pools/mc_minigames.json) | 25 | Bedwars, Skywars, Skyblock, Hunger Games |
| [`mc_music_discs.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/pools/mc_music_discs.json) | 18 | 13, Cat, Blocks, Chirp |
| [`mc_potions_effects.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/pools/mc_potions_effects.json) | 42 | Speed, Slowness, Haste, Mining Fatigue |
| [`mc_skins.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/pools/mc_skins.json) | 10 | Steve, Alex, Bertha, Ari |
| [`mc_streamers.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/pools/mc_streamers.json) | 19 | Dream, GeorgeNotFound, Sapnap, BadBoyHalo |
| [`mc_structures.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/pools/mc_structures.json) | 24 | Village, Pillager Outpost, Igloo, Stronghold |
| [`mc_technoblade.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/pools/mc_technoblade.json) | 21 | TechnoBlade, TechnoGod, Pig King, Blood God |
| [`mc_villager_professions.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/pools/mc_villager_professions.json) | 14 | Librarian, Cleric, Farmer, Fisherman |

#### Synthetic Minecraft-themed pools (v0.25.0+)

Two pools in this category have no JSON file — they're enumerated at
runtime from Minecraft's registries by
[`VanillaRegistryPoolSource`](https://github.com/bh679/adventureitemnames-mc/blob/main/common/src/main/java/games/brennan/adventureitemnames/internal/VanillaRegistryPoolSource.java).
Filtered to the `minecraft:` namespace so modded content stays out of
the mc_names pack's flavour. The entry counts shift with each MC
version (vanilla 1.21.1 numbers below).

| Pool | Entries | Source | Sample |
|---|---|---|---|
| `adventureitemnames:mc_blocks` | ~1,059 | `BuiltInRegistries.BLOCK` (minus `minecraft:air`) | Cobblestone, Crafting Table, Diamond Block, Oak Planks |
| `adventureitemnames:mc_items` | ~1,332 | `BuiltInRegistries.ITEM` (minus `minecraft:air`) | Diamond Sword, Music Disc, Golden Apple, Spyglass |

Used in the mc_names overlay of [`mob_name`](https://github.com/bh679/adventureitemnames-mc/blob/main/common/src/main/resources/resourcepacks/mc_names/data/adventureitemnames/naming/chains/mob_name.json),
[`the_something`](https://github.com/bh679/adventureitemnames-mc/blob/main/common/src/main/resources/resourcepacks/mc_names/data/adventureitemnames/naming/chains/the_something.json),
and [`title_combinations`](https://github.com/bh679/adventureitemnames-mc/blob/main/common/src/main/resources/resourcepacks/mc_names/data/adventureitemnames/naming/chains/title_combinations.json)
to occasionally surface vanilla item / block names in rolled mob and
weapon names. See [Features → Vanilla item / block names](Features#vanilla-item--block-names-in-rolled-names).

### Avatar: The Last Airbender pools (v0.3.1+)

A themed category that adds characters, places, animals, bending forms,
and titles from Avatar: The Last Airbender and The Legend of Korra.
Aggregate weight in [`title_combinations`](https://github.com/bh679/adventureitemnames-mc/blob/main/common/src/main/resources/data/adventureitemnames/naming/chains/title_combinations.json)
is `0.115` — meaningful but not dominant.

| Pool | Entries | Sample |
|---|---|---|
| [`atla_characters.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/common/src/main/resources/data/adventureitemnames/naming/pools/atla_characters.json) | 34 | Aang, Katara, Zuko, Korra, Toph |
| [`atla_places.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/common/src/main/resources/data/adventureitemnames/naming/pools/atla_places.json) | 26 | Ba Sing Se, Omashu, the Northern Air Temple |
| [`atla_animals.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/common/src/main/resources/data/adventureitemnames/naming/pools/atla_animals.json) | 24 | Appa, Momo, the Lion Turtle, the Sky Bison |
| [`atla_elements.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/common/src/main/resources/data/adventureitemnames/naming/pools/atla_elements.json) | 21 | Airbending, Sozin's Comet, the Avatar State |
| [`atla_titles.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/common/src/main/resources/data/adventureitemnames/naming/pools/atla_titles.json) | 22 | the Avatar, Fire Lord, the Last Airbender |

Example outputs: *"Sword of Aang"*, *"Bow of the Avatar"*, *"Pickaxe of
the Lion Turtle"*, *"Axe of Sozin's Comet"*.

---

## Context refs

Context refs look like pool IDs but read from the item stack instead of
a static list. Currently one exists:

| Ref ID | Resolves to |
|---|---|
| `adventureitemnames:context/item_material` | The item's material prefix: `Iron`, `Diamond`, `Netherite`, `Gold`, `Stone`, `Wood`, `Leather`, `Chainmail`, `Turtle`. Empty string for items without a recognisable prefix. |

This is what makes names *material-aware*: a Diamond Sword can roll
*"Whispering Diamond Blade"* but a Netherite Sword rolling the same
chain will produce *"Whispering Netherite Blade"*.

The ref is used inside
[`material_or_element.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/chains/material_or_element.json),
which gives every name slot a 50% chance of using the real material vs.
50% chance of using a poetic alternative from the
[`elements`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/pools/elements.json)
pool.

---

## Mob naming (v0.3.0+)

The same chain/pool machinery is reused to name mobs at spawn time.
The entrypoint is `NameComposer.applyMobName(Mob, RandomSource)`, called
from a mixin on `Mob.finalizeSpawn(...)` so it fires exactly once per
fresh spawn (never on chunk reload). Mobs that already carry a custom
name — for example from `/summon … {CustomName:'"Bessie"'}` or a player
applying a name tag — are skipped.

### Who gets named

| Mob category | Probability | Name plate |
|---|---|---|
| `AbstractVillager` — Villager + Wandering Trader | **100%** | Hover-only (visible when you look at them, not floating) |
| `Animal` / `WaterAnimal` / `AmbientCreature` / `AbstractGolem` / `Allay` — but **not** `Enemy` | **5%** | Always-visible (floating plate, since a named one is rare) |
| Everything else (Monsters, Ender Dragon, Hoglin via Enemy gate, plain `Mob` subclasses) | 0% | — |

The `!(mob instanceof Enemy)` gate is important: Hoglin extends
`Animal` but implements `Enemy`, so it stays unnamed. Neutral mobs like
Bee, Polar Bear, Wolf, Llama implement `NeutralMob` (not `Enemy`) and
do get the 5% roll.

### How the name is built

A single chain drives it:

[`mob_name.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/common/src/main/resources/data/adventureitemnames/naming/chains/mob_name.json) — two segments:

1. **Segment 1** picks a first name from
   [`names.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/common/src/main/resources/data/adventureitemnames/naming/pools/names.json) (100% — always fires).
2. **Segment 2** appends a rare suffix title from a new pool:
   [`mob_titles.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/common/src/main/resources/data/adventureitemnames/naming/pools/mob_titles.json) (5% chance).

Example outputs: *"Olivia"*, *"Charlie"*, *"Alice the Brave"*, *"Frank
the Wandering"*.

The `mob_titles` pool ships with 30 simple, mob-appropriate suffix
titles (*the Brave, the Wise, the Lazy, the Old, the Curious, the
Quick, the Slow, the Gentle, …*). Datapacks can append more or
override the chain to change the style entirely.

### What's preserved

- Vanilla `CustomName` NBT — names persist across world reload, server
  restarts, and chunk unload.
- Trading with named villagers works unchanged.
- Save format is untouched — existing worlds keep already-spawned mobs
  nameless and only roll names for **future** spawns.

---

## Worked example

A loot table rolls an **enchanted Diamond Sword**.

1. **Selector match.** The item carries the `minecraft:swords` tag, so
   [`sword.json`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/selectors/sword.json)
   matches. Tier is `enchanted` → chain is
   [`weapon_name_full`](https://github.com/bh679/adventureitemnames-mc/blob/main/src/main/resources/data/adventureitemnames/naming/chains/weapon_name_full.json).

2. **Chain runs.** `weapon_name_full` has four segments, each picking a
   `title_combinations` with chances `1.0`, `0.4`, `0.75`, `0.2`. Say
   segments 1 and 3 fire.

3. **`title_combinations` segment 1.** Picks a `title_prefix` (weight
   1.0). Say it rolls *"Whispering"*. Then `" of "` + a weighted theme:
   say `material_or_element` (weight 0.10) wins.

4. **`material_or_element` runs.** 50/50 between `context/item_material`
   and `elements`. Say `context/item_material` wins → *"Diamond"*.

5. **First title is now** *"Whispering of Diamond"*.

6. **`title_combinations` segment 3 fires** (chance 0.75). Connector
   `, `. Picks a new `title_prefix` *"King"* + `" of "` + theme: say
   `mc_lore` wins → *"Herobrine"*.

7. **Final name:** *"Whispering of Diamond, King of Herobrine"*.

The mod sets this string on `DataComponents.CUSTOM_NAME`. The item is
otherwise unchanged — still a Diamond Sword with the same enchantments,
durability, and stats.

---

## Adding your own data

The registry picks up any datapack that drops JSON files into:

```
data/<your_namespace>/naming/pools/<your_pool>.json
data/<your_namespace>/naming/chains/<your_chain>.json
data/<your_namespace>/naming/selectors/<your_selector>.json
```

`/reload` re-scans. See
[Extending with a datapack](https://github.com/bh679/adventureitemnames-mc#extending-with-a-datapack)
in the README for full schemas, or fork any of the shipped files above
as a starting point.
