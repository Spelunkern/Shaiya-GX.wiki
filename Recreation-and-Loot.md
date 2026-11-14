# Recreation and world drops

## Recreation requirements

Recreation uses the existing native requirements in SQL item definitions:

- The rune has `Special=62` and is carried in inventory.
- The target is one equipment item with `Server>0` and `ReqWis>0`.
- `Server` sets the number of distinct attributes rolled, limited by the
  applicable attribute pool.
- `ReqWis` sets the maximum rolled value, capped at 99 by the native encoding.

The player places equipment and a rune stack and presses the original action
button. There is no confirmation. A valid operation consumes one rune and
replaces the recreation attributes, preserving the current enchantment and
socketed lapis. It has no additional gold charge. The item stays placed; the
rune stack stays until exhausted or removed by clicking its slot.

The inventory tooltip remains visible beside the recreation panel. Its stats
are rebuilt from the latest confirmed inventory instance, not the old selection
snapshot. The client does not predict random stats or consume runes locally.

## Attribute pools and encoding

Weapons (real families 1–15) and real families 22, 23 and 25 roll only the six
base attributes. Other eligible equipment rolls from all nine:

```text
STR, DEX, REC, INT, WIS, LUC, HP, MP, SP
```

Each selected attribute receives an independent integer from 1 through
`min(ReqWis,99)`. Attributes are distinct and unselected attributes become zero.
The number selected is `min(Server, poolSize)`; this is not a guaranteed upgrade
and there is no character-level modifier.

`Craftname` contains 20 decimal digits, ten two-digit fields:

```text
STR DEX REC INT WIS LUC HP MP SP ENCHANT
```

HP/MP/SP fields represent hundreds: field 07 contributes 700. Weapon enchantment
uses the actual level; armor enchantment stores 50+level. Recreation preserves
the last pair. Code and validation:
[`rollCraftName`](https://github.com/Spelunkern/Shaiya-GX/blob/main/server/internal/world/crafting.go),
[`ParseCraftName`](https://github.com/Spelunkern/Shaiya-GX/blob/main/server/internal/world/character.go).

## New world loot

A newly generated eligible mob or sequence drop receives its recreation roll
once, when its ground item is created. The rules are the same Server/ReqWis and
attribute-pool rules as recreation; its initial enchantment is zero. Ineligible
items receive no recreation roll. Existing drop membership, probabilities,
ownership and party distribution are unchanged.

The ground item carries that Craftname in memory. On pickup, the normal item
persistence path stores it in `PS_GameData_CharItems.Craftname`. It survives
inventory moves, reconnects and later storage/trade through the existing item
metadata paths. A ground item is not itself a separately persisted inventory row
before someone picks it up.

Dropping an existing item, losing an existing item through PvP, or picking it up
again does **not** generate another roll. Those paths copy existing Craftname,
gems and quality. Randomizing only at the new-loot creation point prevents
throwing and picking up the same equipment to reroll it for free.

Sources: [`newDroppedItem` / mob loot](https://github.com/Spelunkern/Shaiya-GX/blob/main/server/internal/world/drops.go),
[pickup and player drops](https://github.com/Spelunkern/Shaiya-GX/blob/main/server/internal/world/inventory.go),
[item persistence](https://github.com/Spelunkern/Shaiya-GX/blob/main/server/internal/db/items.go).
