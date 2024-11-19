Item Modifier (Loot Function) that repairs equipment passed into it.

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
"lootables:repair_equipment"
```

</td>
<td></td>
</tr>

<tr>
<td><code>"percent"</code></td>
<td>Integer, Float, or Object</td>
<td>

[Number Provider](https://minecraft.wiki/w/Loot_table#Number_provider)

</td>
<td>
Optional, no default<br><br>
Defines the percentage of max durability the item is repaired. Will be clamped to a number between 0 and 1.<br><br>
⚠️ NOTE: This is a vanilla number provider, not a lootable number
</td>
</tr>

<tr>
<td><code>"amount"</code></td>
<td>Integer, Float, or Object</td>
<td>

[Number Provider](https://minecraft.wiki/w/Loot_table#Number_provider)

</td>
<td>
Optional, no default<br><br>
Defines the absolute durability amount the item is repaired. Will be clamped to a number >=0.<br><br>
⚠️ NOTE: This is a vanilla number provider, not a lootable number
</td>
</tr>
</table>

### Examples
Will repair 25% of an items durability, much like an anvil repair usage.
```json
{
  "type": "lootables:repair_durability",
  "percent": 0.25
}
```

Will repair about 50 durability.
```json
{
  "type": "lootables:repair_durability",
  "amount": {
    "n": 50,
    "p": 0.5
  }
}
```