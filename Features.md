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
