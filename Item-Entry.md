Rolls a single predefined item. Includes whatever quantity, components, etc., without needing to use loot functions.

### JSON Definition
<table>
<tr>
<th>Key</th>
<th>Type</th>
<th>Value Example</th>
<th>Note</th>
</tr>

<tr>
<td><code>"type"</code></td>
<td>String</td>
<td>

```json
"lootables:item"
```

</td>
<td></td>
</tr>

<tr>
<td><code>"item"</code></td>
<td>String</td>
<td>

```json
"minecraft:iron_ingot"
```

</td>
<td>
Inline item definition. Count 1, no components
</td>
</tr>

<tr>
<td><code>"item"</code></td>
<td>Object</td>
<td>

```json
{
  "id": "minecraft:iron_ingot",
  "count": 4,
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