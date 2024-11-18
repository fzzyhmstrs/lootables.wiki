A Lootable pool, much like a vanilla loot pool, is the basic building block of a table. Unlike loot pools, Lootable pools can be defined separately and referenced by id in multiple places or defined inline like vanilla loot. Also unlike loot pools, they can be overriden in part or in whole, like tags.

### Defining Inline
Inline pool definition works exactly the same as in vanilla loot tables. Simply write out the json for the pool inside the `pools` list in the table json.

If you are only the same pool in one table, this is a good choice.

### Defining Separately
To create a standalone Lootable Pool, create a json file in a `lootable_pool` directory in any data namespace folder. You may nest it inside sub-folder(s).

`data/[mod_id]/lootable_pool/[your_pool].json`

The ID of the pool will be `mod_id:your_pool`, including any subfolders you may create inside `lootable_pool`.

⚠️ This ID MUST be unique to the pool, or to the ID of the existing pool you are overriding.

A pool defined this way will be shared between any table that references it. If you set a maximum number of uses, that maximum will be counted across all tables collectively, not separately. As such, this is best used for lower tier rewards that you are offering in many places.

### Overriding
Lootable Pools work similarly to vanilla tags, in that they have a `replace` flag, and will either composite with or replace a previously loaded pool of the same id based on it.

#### With `"replace": false`
To override specific features of a standalone pool, create your own standalone pool at the same resource location and replace the features you want with your own data.

To override features of a pool defined within a table, create your own table at the same resource location and add a pool with matching id to the `pools` list, with the features you want overridden added.

#### With `"replace": true`

To completely replace a standalone pool, create your own implementation at the same resource location and add `"replace": true`.

To completely replace a pool defined in a table, create your own table at the same resource location, add your new implementation to the `pools` list with the same id as the original, and add `"replace": true`.

Make sure yours loads after the original.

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
<td>
Required (inline), Not Required(standalone)<br><br>
Inline definition only. For a standalone pool, the resource location of the pool file will be used (see above)<br><br>
⚠️ MUST be unique to the pool. If you are trying to reuse a pool, define it in a file separately and reference it with its resource location.
</td>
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
Optional, default "common"<br><br>
Defines the default weight of the pool as well as the theme of the choice tile<br>
Common:    weight 12, white border tile<br>
Uncommon:  weight 6,  green border tile<br>
Rare:      weight 3,  blue border tile<br>
Epic:      weight 2,  purple border tile<br>
Legendary: weight 1,  golden border tile<br>
Rainbow:   weight 1,  rainbow border tile
</td>
</tr>

<tr>
<td><code>"entry"</code></td>
<td>Object</td>
<td>

See Entries Page

</td>
<td>
⚠️ Optional <b>only if</b> you are overriding features of another existing pool, otherwise Required<br><br>
Follow specific definition for the entry type needed
</td>
</tr>

<tr>
<td><code>"guaranteed"</code></td>
<td>Boolean</td>
<td>

```json
true
```

</td>
<td>
Optional, Default false<br><br>
If true, will always appear in the choices screen or be rolled randomly.
</td>
</tr>

<tr>
<td><code>"desc"</code></td>
<td><i>Various</i></td>
<td>

[See Text JSON Format](https://minecraft.wiki/w/Raw_JSON_text_format)

</td>
<td>
Optional, Default depends on entry used<br><br>
The text description of the pool seen in the choice tile. This should be succinct but descriptive. A good practice is to use a short assertive sentence stating what the player will get. <code>Get Haste II and Speed I for 1 minute.</code>; <code>Progress to the Bronze Age.</code>; <code>Get the boss key, used to summon Bossman Supreme</code>
</td>
</tr>

<tr>
<td><code>"weight"</code></td>
<td>Integer [1,)</td>
<td>

```json
10
```

</td>
<td>
Optional, Defaults to the weight of the chosen rarity (see above)<br><br>
If defined this will override the default rarity carried by the chosen rarity. Use this with caution, the default weights have been carefully selected and the examples in this wiki cover best practices considering the default weights.<br><br>
⚠️ NOTE: You can also override weights at the table-level. If you want to change the weights for every pool of certain rarities, consider that. This pool-level weight will take precedence over any other weight.
</td>
</tr>

<tr>
<td><code>"max_uses"</code></td>
<td>Integer [1,)</td>
<td>

```json
1
```

</td>
<td>
Optional, Defaults to infinite uses<br><br>
If defined, this is the maximum number of times this Lootable pool can be used by a specific player globally. Each player has their own count.<br><br>
This is very useful for progression related rewards, or truly "legendary" loot that you want to only appear once ever.
</td>
</tr>

<tr>
<td><code>"conditions"</code></td>
<td>Array</td>
<td>

```
[
predicate1,
predicate2,
precidateN
]
```

[See Predicate Format](https://minecraft.wiki/w/Raw_JSON_text_format)

</td>
<td>
Optional, Default no conditions<br><br>
Predicates that will be checked when pools are rolled to see if this pool can be included in the roll.<br><br>
⚠️ Conflicts with <code>"condition"</code>
</td>
</tr>

<tr>
<td><code>"condition"</code></td>
<td>Object</td>
<td>

```
{
  predicate1_data
}
```

[See Predicate Format](https://minecraft.wiki/w/Raw_JSON_text_format)

</td>
<td>
Optional, Default no condition<br><br>
Predicate that will be checked when pools are rolled to see if this pool can be included in the roll.<br><br>
⚠️ Conflicts with <code>"conditions"</code>
</td>
</tr>

<tr>
<td><code>"replace"</code></td>
<td>Boolean</td>
<td>

```
true
```

</td>
<td>
Optional, Default false<br><br>
When true, will completely overwrite any previous iterations of this pool from lower priority data packs.<br>
When false, will composite onto any previous iterations of this pool.<br><br>
⚠️ The pool ID still needs to be unique. If you make two pools in two different places with the same ID (e.g. one standalone, one in a table; or in two different tables), an error will be logged and the pool/table skipped.
</td>
</tr>
</table>

### Examples
A very basic single-item lootable pool. This is a great example of a common pool, and is the minimum inputs possible for a pool.
```json
{
  "id": "mod_id:iron_ingot",
  "entry": {
    "type": "lootables:item",
    "item": "minecraft:iron_ingot"
  }
}
```

A potential legendary pool; a permanent damage boost! This boost is only available once ever, but is in a large table, so we've buffed it's weight a bit. Also only available if the player has a certain advancement.
```json
{
  "id": "mod_id:damage_boost",
  "rarity": "legendary",
  "entry": {
    "type": "lootables:attribute",
    "attribute": "minecraft:generic.attack_damage",
    "id": "mod_id:damage_boost",
    "value": 1.0,
    "operation": "add_value",
    "persistent": true
  },
  "desc": {
    "translate": "mod_id.damage_boost.desc"
  },
  "weight": 2,
  "max_uses": 1,
  "condition": {
    "condition": "entity_properties",
    "entity": "this",
    "predicate": {
      "type_specific": {
        "type": "player",
        "advancements": {
          "minecraft:story/enter_the_nether": true
        }
      }
    }
  }
}
```