Applies one or more [Item Modifiers](https://minecraft.wiki/w/Item_modifier) to items equipped in the relevant slots of the player.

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
"lootables:function"
```

</td>
<td></td>
</tr>

<tr>
<td><code>"function"</code></td>
<td>Object</td>
<td>

```json
{
  "function": "minecraft:enchant_randomly",    
  "options": "#minecraft:on_random_loot"
}
```

</td>
<td>
Either this or `functions` required<br><br>
Single function to apply to the given equipment.
⚠️ Conflicts with <code>"functions"</code>
</td>
</tr>

<tr>
<td><code>"functions"</code></td>
<td>Object</td>
<td>

```json
[
  {
    "function": "minecraft:enchant_randomly",    
    "options": "#minecraft:on_random_loot"
  },
  {
    "function": "minecraft:set_name",
    "name": "Chungus Supreme"
  }
]
```

</td>
<td>
Either this or `function` required<br><br>
List of functions to apply sequentially to the given equipment.
⚠️ Conflicts with <code>"function"</code>
</td>
</tr>

<tr>
<td><code>"slots"</code></td>
<td>String</td>
<td>

```json
"hand"
```

</td>
<td>
Optional, default <code>"mainhand"</code><br><br>
The equipment slot or slots that will be affected by the modifiers.<br>
<code>"any"</code>: Will affect both hands and all armor<br>
<code>"mainhand"</code>: Mainhand item only. If the player is holding a non-weapon, it will try to affect that still<br>
<code>"offhand"</code>: Offhand item only<br>
<code>"hand"</code>: Both hands<br>
<code>"feet"</code>: Armor in the boots slot<br>
<code>"legs"</code>: Armor in the leggings slot<br>
<code>"chest"</code>: Armor in the chestplate slot<br>
<code>"head"</code>: Armor in the helmet slot<br>
</td>
</tr>
</table>

### Special Modifiers
As of 0.1.0, Lootables adds one custom item modifier that repairs gear, a good option for a lower tier reward, perhaps in a long dungeon where players gear is being heavily used.

[[Repair Equipment Modifier]]

### Examples
Randomly add new enchantments to the items in the player main and offhand slots. These will stack with enchantments already on the item!

```json
{
  "type": "lootables:function",
  "function": {
    "function": "minecraft:enchant_randomly",
    "options": "#minecraft:on_random_loot"
  },
  "slots": "hand"
}
```