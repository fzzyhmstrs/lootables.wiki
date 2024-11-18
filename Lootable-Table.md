The heart of Lootables, Lootable Tables work similarly to vanilla loot tables on the surface, but have several crucial differences that make constructing them more nuanced. If you haven't already, reading the information in [[Home]] should give you an idea of the capabilities and nuances of Lootable tables.

### Defining
To create a Lootable Table, create a json file in a `lootable_table` directory in any data namespace folder. You may nest it inside sub-folder(s).

`data/[mod_id]/lootable_table/[your_table].json`

The ID of the table will be `mod_id:your_table`, including any subfolders you may create inside `lootable_table`.

The table will be referenced by the API in-game with the ID generated per the above.

[Jump To JSON Definition](https://github.com/fzzyhmstrs/lootables/wiki/Lootable-Table#json-definition)

### Considerations
The Getting Started guide in [[Home]] covers some of the overarching concepts of Lootable Tables, and how these tables can be best utilized. An important consideration is the breakdown of pool counts by rarity.

If you are supplying loot with choice tiles
1. The player should feel like common and uncommon choices aren't flooding every single roll.
2. Rare pools can be used as this middle ground to keep interest.
3. Epic and Legendary choices are best kept as "chase" choices that are legitimately exciting to pull (especially legendary)
4. Remember that you can make a pool guaranteed, if you have a pool with important progression loot etc.
5. Relatively high numbers of pools is recommended, or pools with variability built in

If you are supplying loot randomly
1. The player won't be visually interacting with the loot, so it can be thought of more like vanilla loot.
2. Judicious usage of the pool `weight` field may be handy, allowing you to fine tune the relative chances different loot is received.
3. Relatively fewer pools may be needed, or pools that each have their own loot pools or tables.

Some rare loot probability numbers for reference
1. Wither Skeleton Skulls drop **2.5% - 5.5%** of the time, based on looting.
2. A Mythic Rare card in a Magic: the Gathering pack is **~1%** chance to pull.
3. Tridents drop **8.5% - 11.5%** of the time from Drowned with tridents, based on looting.
4. Nautilus shells appear on **3%** of drowned.

### Example table compositions 
These tables are set up with probabilities that a particular rarity appears 1 or more times in a roll of 3 choices (pick 1).

**Typical Choices Table** - This pool will almost always include 1-2 common and uncommon choices, but there is a strong chance (cumulatively about 55%) that a pool of higher rarity will show up.

The Legendary pool in this case is about as common as a Wither Skeleton Skull, give or take, so it's relative power level shouldn't be *too* high. For a very powerful choice, I would set the rarity at about 1% and use the Epic Pools for more varied but slightly tamer rewards.

| Rarity    | Count | P(1 or more) |
|-----------|-------|--------------|
| Common    | 3     | 82.5%        |
| Uncommon  | 5     | 74.5%        |
| Rare      | 4     | 37.5%        |
| Epic      | 2     | 14.0%        |
| Legendary | 1     | 3.5%         |
| Sum       | 15    |              |

**Tiny Table** - This table isn't recommended overall, half the choices will appear in every roll! But for a table that is rolled very infrequently, that might be a good thing. For a hard-to-find loot box, the player won't see that many rolls anyway, so the variability might not be as important.

What might be important is making sure that the "chase" option isn't *too* hard to find in the already hard-to-find box. The legendary in this table is sitting at a decent 7.5% chance. Still a "YES" pull, but achievable in a realistic time frame. If the box is rare enough, bumping the pool weight to 2 might be prudent, and maybe another rare and uncommon pool in the mix, pushing that find rate to 11.5%.

| Rarity    | Count | P(1 or more) |
|-----------|-------|--------------|
| Common    | 2     | 74.0%        |
| Uncommon  | 2     | 64.5%        |
| Rare      | 1     | 20%          |
| Epic      | 0     | N/A          |
| Legendary | 1     | 7.5%         |
| Sum       | 6     |              |

With some tweaks for really hard-to-find box:

| Rarity    | Count        | P(1 or more) |
|-----------|--------------|--------------|
| Common    | 2            | 76.5%        |
| Uncommon  | 3            | 74.5%        |
| Rare      | 2            | 32.5%        |
| Epic      | 0            | N/A          |
| Legendary | 1 (weight 2) | 11.5%        |
| Sum       | 8            |              |

**The Card Set** - A beast of a table, we are getting into territory where the player is rolling this loot a lot. Maybe some sort of card or trinket "pack"? Note that there are more Uncommon than Common pools, to avoid flooding with common picks. Remember, this isn't the same as an *actual* card pack, where each pack has a set number of each rarity. This is a completely randomized set of choices. Rolling 3 commons over and over is bleh!

We also want the legendary pulls to be truly legendary! As such, the weight of most rarities have been shifted.

| Rarity    | Count          | P(1 or more) |
|-----------|----------------|--------------|
| Common    | 15 (weight 10) | 78.5%        |
| Uncommon  | 25             | 78.5%        |
| Rare      | 10 (weight 5)  | 35.0%        |
| Epic      | 8 (weight 3)   | 18.0%        |
| Legendary | 2              | 1.5%         |
| Sum       | 15             |              |

### JSON Definition
<table>
<tr>
<th>Key</th>
<th>Type</th>
<th>Value Example</th>
<th>Note</th>
</tr>

<tr>
<td><code>"replace"</code></td>
<td>Boolean</td>
<td>

```json
true
```

</td>
<td>
Optional, Default false<br><br>
When true, will completely overwrite any previous iterations of this table from lower priority data packs.<br>
When false, will composite onto any previous iterations of this table.
</td>
</tr>

<tr>
<td><code>"pools"</code></td>
<td>Array of Strings and/or Objects</td>
<td>

```json
[
  "mod_id:reference_pool",
  {
    "id": "mod_id:inline_pool",
    "entry": {
      "type": "lootables:item",
      "item": "minecraft:stick"
    }
  }
]    
```

</td>
<td>
Pool definitions go here. The list can be a mix of references to standalone pools and inline pool definitions.
</td>
</tr>

<tr>
<td><code>"weights"</code></td>
<td>Object</td>
<td>

```json
{
  "common": 8,
  "legendary": 2
}
```

</td>
<td>
Overrides for the default weights of the Lootable Pool rarities (see that article for details)<br><br>
Any weight defined within a Lootable Pool will still take precedence over this table-wide override.
</td>
</tr>
</table>

### Examples
A simple lootable table with both reference and inline pools, and the weight of common and uncommon pools trimmed a bit.

The table also includes a progression choice. This choice will always appear until picked, and then won't appear again.
```json
{
  "replace": false,
  "pools": [
    "mod_id:reference_pool",
    "mod_id:reference_pool_2",
    "lootables:common_1",
    "lootables:uncommon_2",
    {
      "id": "mod_id:atk_dmg_rare",
      "rarity": "rare",
      "entry": {
        "type": "lootables:attribute",
        "attribute": "minecraft:generic.attack_damage",
        "value": 0.5,
        "operation": "add_value",
        "persistent": false
      }
    },
    {
      "id": "mod_id:progression_adv_1",
      "rarity": "rainbow",
      "guaranteed": true,
      "desc": {
        "translate": "mod_id.progression_1.desc"
      },
      "entry": {
        "type": "lootables:advancement",
        "advancement": "mod_id:progression_1"
      },
      "max_uses": 1
    }
  ],
  "weights": {
    "common": 8,
    "uncommon": 4
  }
}
```