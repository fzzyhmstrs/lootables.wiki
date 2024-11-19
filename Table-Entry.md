Rolls an entire vanilla loot table and supplies the item drops from that.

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
"lootables:table"
```

</td>
<td></td>
</tr>

<tr>
<td><code>"table"</code></td>
<td>Object</td>
<td>

```json
"minecraft:chests/desert_pyramid"
```

</td>
<td>
Required<br><br>
Loot Table to roll when this entry is chosen.
</td>
</tr>

<tr>
<td><code>"drop_items"</code></td>
<td>Boolean</td>
<td>

```json
true
```

</td>
<td>
Optional, default false<br><br>
When false (default) the items are added to the player inventory, when true the items are scattered on the ground.
</td>
</tr>
</table>

### Examples
Entry that drops items from the Desert Pyramid loot table. The items will scatter on the ground.
```json
{
  "type": "lootables:table",
  "drop_items": "true",
  "table": "minecraft:chests/desert_pyramid"
}
```