# Features

Player-facing additions on top of the core "every rolled item gets a name"
behaviour. This page lists features that are visible in-game — items,
commands, or world-gen — rather than the corpus organisation, which lives
on [Data Organization](Data-Organization).

---

## In-game config UI

**Added:** v0.18.2 (Mods-menu entry)

A built-in editor for naming pools, chains, selectors, spawn chances, and
datapack contributions. Three entry points (all open the same hub):

| Entry point | Loader | Where |
|---|---|---|
| **Mods → Adventure Item Names → Config** | Fabric (requires [Mod Menu](https://modrinth.com/mod/modmenu)) / Forge / NeoForge | Title screen or pause menu — works without a world loaded |
| `/adventureitemnames config` | All three | In-world chat command |
| Configurable keybind | All three | Unbound by default — set in Controls → Key Binds → Adventure Item Names |

At the title screen (mods-list entry), the editor shows the mod's shipped
packs (`mc_names`, `wholesome`, `discord`, `atla`, `adventuretime`) and
chains so you can browse and edit before loading a world. Once a world is
loaded, the full datapack set (shipped + user) takes over and any saved
edits land in the world's user-config file.

> Fabric: the **Config** button only appears when [Mod Menu](https://modrinth.com/mod/modmenu)
> is installed alongside Adventure Item Names. Mod Menu is **not bundled** —
> the mod still works without it via the command/keybind entry points.

---

## Random Chest items

**Added:** v0.6.0 (Random Chest); v0.7.0 (Random Named Chest, Random Enchanted Chest)
**Creative tab:** Tools & Utilities
**Requires:** OP-2 (server-op permission level 2)

Three sibling testing items for browsing AIN naming output without
authoring loot tables or hunting for naturally-spawned chests. Each
right-click on a block face places a vanilla chest with 27 single-count
stacks inside.

| Item | Icon | What every slot holds |
|---|---|---|
| `adventureitemnames:random_chest` | chest minecart | A random AIN-nameable item — named only if the natural `NameComposer.applyName` probability gate fires (30% plain, 50% enchanted). Most of the chest ends up unnamed. |
| `adventureitemnames:random_named_chest` | name tag | A random AIN-nameable item, **force-named** via `NameComposer.applyNameAlways` regardless of the probability gate. Full corpus coverage in one chest. |
| `adventureitemnames:random_enchanted_chest` | enchanted book (with foil glow) | A random AIN-nameable item, **enchanted** via vanilla `EnchantmentHelper.enchantItem` (level 30, `EnchantmentTags.IN_ENCHANTING_TABLE` set) and then force-named. Surfaces the `ENCHANTED` chain tier of the corpus. Items outside the enchanting-table tag (shields, some niche tools) come through unenchanted. |

### Shared behaviour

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

### How to get them

```
/give @s adventureitemnames:random_chest
/give @s adventureitemnames:random_named_chest
/give @s adventureitemnames:random_enchanted_chest
```

All three also appear in the creative inventory under **Tools & Utilities**.

### What they're for

- **`random_chest`** — see what loot drops would look like in the wild,
  including the natural unnamed / named mix.
- **`random_named_chest`** — eyeball naming output across the full pool of
  selector-matched items in one click, with no probability gating.
- **`random_enchanted_chest`** — visualise the `ENCHANTED` chain tier
  across the corpus, with vanilla enchantments stacked on top so each
  tooltip line tells you the item kind, the enchant level, *and* the
  rolled name.

All three share the "rebuild pool per placement" property, so iterating
on selectors / pools / chains shows immediately on the next chest you
place — no relog, just `/reload`.

---

## Vanilla item / block names in rolled names

**Added:** v0.25.0

The `mc_names` built-in pack now contributes two synthetic pools to the
mob-naming and title-combination chains. Both enumerate the loaded
vanilla content at runtime instead of shipping a fixed JSON list:

| Pool | What it covers |
|---|---|
| `adventureitemnames:mc_blocks` | Every `minecraft:` block name — Cobblestone, Crafting Table, Diamond Block, … (~1,059 entries on a vanilla MC 1.21.1 world, minus `minecraft:air`) |
| `adventureitemnames:mc_items` | Every `minecraft:` item name — Diamond Sword, Music Disc, Golden Apple, … (~1,332 entries) |

The pools are filtered to the `minecraft:` namespace so blocks and
items added by other mods stay out of the mc_names pack's flavour.

The mc_names pack overlay (i.e. when the Minecraft Pack is enabled —
on by default) adds weighted refs to these pools in three chains, so
the new content surfaces both in **mob names** and in **rolled weapon
/ armor names**:

| Chain | Segment(s) touched | Example output |
|---|---|---|
| [`mob_name`](https://github.com/bh679/adventureitemnames-mc/blob/main/common/src/main/resources/resourcepacks/mc_names/data/adventureitemnames/naming/chains/mob_name.json) | Title (segment 1) and Last Name (segment 3) | *"Cobblestone the Wise"*, *"Alice the Diamond Sword"* |
| [`the_something`](https://github.com/bh679/adventureitemnames-mc/blob/main/common/src/main/resources/resourcepacks/mc_names/data/adventureitemnames/naming/chains/the_something.json) | "THE something" segment | *"the Diamond Pickaxe"* surfacing inside a weapon title |
| [`title_combinations`](https://github.com/bh679/adventureitemnames-mc/blob/main/common/src/main/resources/resourcepacks/mc_names/data/adventureitemnames/naming/chains/title_combinations.json) | "of …" theme segment | *"King of Cobblestone"*, *"Whispering of the Music Disc"* |

Weights are tuned low (~10–20 vs. ~30+ on the existing themed pools) so
the existing curated content (mc_enchantments, mc_lore, mc_skins, …)
still dominates — the vanilla-name refs add occasional flavour rather
than swamping the rolls.

> The synthetic pools have always been registered, but a bug prior to
> v0.25.0 prevented refs to them from persisting through the in-game
> editor's Save-to-pack flow. v0.25.0 fixes the save path and ships
> the first uses of these pools in the mc_names chains.

---

## Composable determiner pools

**Added:** v0.36.0

The shipped `determiners_a` pool was a flat list that baked grammar into
every entry — adding "supreme" meant hand-writing "the supreme", "a
supreme", and so on, and most epithet variants were missing. v0.36.0
replaces it with a composable structure so any new epithet generates
multiple grammatical outputs automatically, and grammar-breaking
combinations like "a elder" or "ye olde supreme" can never be rolled.

### New pools

| Pool | What it covers |
|---|---|
| [`determiner_singular`](https://github.com/bh679/adventureitemnames-mc/blob/main/common/src/main/resources/data/adventureitemnames/naming/pools/determiner_singular.json) | 9 standalone determiners — `a`, `one`, `this`, `that`, `the`, `THE`, `The`, `some`, `another` |
| [`determiner_definite`](https://github.com/bh679/adventureitemnames-mc/blob/main/common/src/main/resources/data/adventureitemnames/naming/pools/determiner_definite.json) | The `the` / `THE` / `The` subset only — feeds the epithet sub-chain so composed names stay grammatical |
| [`epithet`](https://github.com/bh679/adventureitemnames-mc/blob/main/common/src/main/resources/data/adventureitemnames/naming/pools/epithet.json) | 76 bare qualifiers across age (elder, ancient, primordial), power (supreme, mighty, dread), sacred/cursed (holy, forbidden, hallowed), light/dark (radiant, shadowed), lost-found (forgotten, rediscovered), legend (chosen, fabled, so-called), and quirky (mere, lone, alleged) themes |
| [`determiner_phrase`](https://github.com/bh679/adventureitemnames-mc/blob/main/common/src/main/resources/data/adventureitemnames/naming/pools/determiner_phrase.json) | 21 pre-baked compounds that don't decompose — `the one true`, `a mere`, `yet another`, `what appears to be`, … |
| [`determiner_archaic`](https://github.com/bh679/adventureitemnames-mc/blob/main/common/src/main/resources/data/adventureitemnames/naming/pools/determiner_archaic.json) | 8 archaic forms — `ye`, `ye olde`, `olde`, `yon`, `yonder`, `thy`, `thine`, `mine` |

### New chains

| Chain | Role |
|---|---|
| [`the_epithet`](https://github.com/bh679/adventureitemnames-mc/blob/main/common/src/main/resources/data/adventureitemnames/naming/chains/the_epithet.json) | Composes `determiner_definite` + `epithet`. Produces *"the elder"*, *"THE supreme"*, *"The hidden"*, … |
| [`determiners`](https://github.com/bh679/adventureitemnames-mc/blob/main/common/src/main/resources/data/adventureitemnames/naming/chains/determiners.json) | The umbrella — a single segment that weight-picks across the four branches: `determiner_singular` (5), `the_epithet` (3), `determiner_phrase` (3), `determiner_archaic` (1) |

### Where you'll see them

The four base chains that previously referenced `determiners_a` now
reference `adventureitemnames:determiners`:

| Chain | Effect on output |
|---|---|
| [`similie_like_a`](https://github.com/bh679/adventureitemnames-mc/blob/main/common/src/main/resources/data/adventureitemnames/naming/chains/similie_like_a.json) | "Cleaves like a hammer" → also rolls "Cleaves like the elder hammer", "Cleaves like ye olde hammer", "Cleaves like a mere hammer" |
| [`the_something`](https://github.com/bh679/adventureitemnames-mc/blob/main/common/src/main/resources/data/adventureitemnames/naming/chains/the_something.json) | "the Diamond Pickaxe" → also rolls "THE supreme Diamond Pickaxe", "yon Diamond Pickaxe" |
| [`the_place`](https://github.com/bh679/adventureitemnames-mc/blob/main/common/src/main/resources/data/adventureitemnames/naming/chains/the_place.json) | "the Mountain" → also rolls "the forgotten Mountain", "thy Mountain" |
| [`has_a_x_x`](https://github.com/bh679/adventureitemnames-mc/blob/main/common/src/main/resources/data/adventureitemnames/naming/chains/has_a_x_x.json) | "Has a glowing edge" → also rolls "Has the cursed glowing edge", "Has yet another glowing edge" |

### Grammar by construction

The chain design eliminates broken combinations at composition time —
there's no engine-level a/an grammar correction needed:

- `a` + vowel-start epithet ("a elder", "a ancient", "a only") — only
  `the`/`THE`/`The` reach the epithet sub-chain
- non-`the` determiners + ordinal ("one second", "some only") — those
  determiners only fire on the standalone branch
- archaic + epithet ("ye olde elder") — archaic gets its own branch

### Resourcepack notes

`similie_like_a` and `the_place` split their hard-coded `" like a "`
and `"the "` connections into dedicated segments. The
`adventuretime`, `mc_names`, and `rickandmorty` resourcepack overlays
mirror the new segment shape (with empty refs), so existing pack
contents continue to overlay onto the new base structure.

The `adventureitemnames:determiners_a` pool is removed. Custom resource
packs or external configs that still reference it should rename to
`adventureitemnames:determiners` to pick up the new variety; the
umbrella chain produces a superset of the old pool's conceptual output.

---

## Villager trade naming

**Added:** v0.40.0

Items bought from villagers and wandering traders now get the same naming
treatment as loot and player-crafted gear, in two independent layers:

| Layer | What happens | Default chance |
|---|---|---|
| **Procedural name** | Selector-matched **gear** sold by a merchant gets a generated `CUSTOM_NAME`, shown in the trade menu *and* carried onto the bought item — the same engine as loot naming. | 75% (`trade_item`) |
| **Provenance description** | Every traded item except emeralds and raw nature blocks gains a crafted-style lore line naming the seller — e.g. *"Hand-Crafted with Love by Grumblefoot"*. | 100% (`purchased_description`) |

The provenance line uses the villager's own (procedurally generated) name via
the new `adventureitemnames:context/villager_name` context ref, through the
[`purchased_item_description`](https://github.com/bh679/adventureitemnames-mc/blob/main/common/src/main/resources/data/adventureitemnames/naming/chains/purchased_item_description.json)
chain — a duplicate of the crafted-item chain. The villager name shows in the
chain editor's ref-picker, so the line is editable in-game like any other chain.

Both `Villager` and `WanderingTrader` are covered by one shared hook; a
merchant's offers are named once, when it rolls them.

### Tuning

Three new sliders on the **Spawn Chances** screen (also `chances/*.json`
datapack keys):

| Key | Controls | Default |
|---|---|---|
| `trade_item` | Chance a gear trade gets a procedural name | 0.75 |
| `purchased_description` | Chance a trade gets the provenance lore line | 1.0 |
| `trade_stock_limit` | Chance a **named** trade is capped to a single use ("1 in stock") | 0.0 |

The provenance line is suppressed for items in the
[`trade_description_excluded`](https://github.com/bh679/adventureitemnames-mc/blob/main/common/src/main/resources/data/adventureitemnames/tags/item/trade_description_excluded.json)
item tag — emeralds, gravel/clay, and the nature tags (saplings, logs, leaves,
flowers, dirt, sand). Edit that tag to change the denylist.

### Dungeon Train: one in stock

`trade_stock_limit` defaults to **0** (unlimited stock — standalone behaviour).
The built-in **Dungeon Train pack** ships a `chances` override of **1.0**, so
when that pack is enabled every named trade is capped to a single use, making
each procedurally-named piece of gear a one-off purchase. No mod dependency —
the gate is entirely datapack-driven, and a host mod can flip it at runtime via
`NamingConfig.overrideChance(ChanceKind.TRADE_STOCK_LIMIT, 1.0f)`.
