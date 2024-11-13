A Lootable pool, much like a vanilla loot pool, is the basic building block of a table. Unlike loot pools, Lootable pools can be defined separately and referenced by id in multiple places, or defined inline like vanilla loot.

### Defining A Pool Separately
To create a standalone Lootables Pool, create a json file in a `lootable_pools` directory in any data namespace folder.

`data/[mod_id]/lootable_pools/[your_pool].json`

The ID of the pool will be `mod_id:your_pool`, including any subfolders you may create inside `lootable_pools`

A pool defined this way will be shared between any table that references it. If you set a maximum number of uses, that maximum will be counted across all tables collectively, not separately. As such, this is best used for lower tier rewards that you are offering in many places.

### Defining Inline
Inline pool definition works exactly the same as in vanilla loot tables. Simply write out the json for the pool inside the list in the table json.

### JSON Definition
<table>
<tr>
<th>Key</th>
<th>Type</th>
<th>Value Example</th>
<th>Note</th>
</tr>

<tr>
<td><code>"id"</code></td>
<td>String</td>
<td>

```json
"modid:your_pool"
```

</td>
<td>Inline definition only. Should be unique to the pool. The resource location of the pool file will be used as the id for a standalone pool (see above)</td>
</tr>

<tr>
<td><code>"rarity"</code></td>
<td>String</td>
<td>

```json
"common"
"uncommon"
"rare"
"epic"
"legendary"
"rainbow"
```

</td>
<td>
Defines the default weight of the pool as well as the theme of the choice tile<br>
Common:    weight 12, white border tile<br>
Uncommon:  weight 7, green border tile<br>
Rare:      weight 4, blue border tile<br>
Epic:      weight 2, purple border tile<br>
Legendary: weight 1, golden border tile<br>
Rainbow:   weight 1, rainbow border tile
</td>
</tr>

<tr>
<td><code>"item"</code></td>
<td>Object</td>
<td>

```json
{
  "id": "minecraft:iron_ingot",
  "count": 4
  "components": {
    "minecraft:custom_name": "Bog Iron"           
  }
}
```

</td>
<td>Full stack definition including count and components</td>
</tr>

<tr>
<td><code>"drop_items"</code></td>
<td>Boolean</td>
<td>

```json
false
```

</td>
<td>Determines whether the item is added to the player inventory or scattered on the ground.<br>Default False (supplied to inventory)</td>
</tr>
</table>

### Examples
A single item provided with no components
```json
{
  "type": "lootables:item",
  "item": "minecraft:iron_sword"
}
```

An item with all the bells and whistles
```json
{
  "type": "lootables:item",
  "item": {
    "id": "minecraft:barrel",
    "count": 1,
    "components": {
      "minecraft:container_loot": {
        "loot_table": "chests/desert_pyramid"
      }
    }
  },
  "drop_items": true
}
```