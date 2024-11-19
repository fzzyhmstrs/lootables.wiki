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
See Item Definition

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

<td>
Optional, default false<br><br>
When false (default) the item is added to the player inventory, when true the item is scattered on the ground.
</td>
</tr>
</table>

### Item Definition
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
"minecraft:stick"
```

</td>
<td></td>
</tr>

<tr>
<td><code>"count"</code></td>
<td>Integer, Float, or Object, 1 to 99</td>
<td>

[[Lootable Number]]

</td>
<td>
Lootable Number defines count. Can be inlined with a simple int or float.
</td>
</tr>

<tr>
<td><code>"components"</code></td>
<td>Object</td>
<td>

[See Data Components JSON Format](https://minecraft.wiki/w/Data_component_format)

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

An item with variable count
```json
{
  "type": "lootables:item",
  "item": {
    "id": "minecraft:iron_ingot",
    "count": {
      "min": 4,
      "max": 8
    }
  }
}
```