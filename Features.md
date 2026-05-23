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
