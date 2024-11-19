Gives experience points or levels to the player.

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
"lootables:xp"
```

</td>
<td></td>
</tr>

<tr>
<td><code>"xp"</code></td>
<td>Integer, Float, or Object</td>
<td>

[[Lootable Number]]

</td>
<td>
Required<br><br>
Lootable Number defines the amount of XP to give.
</td>
</tr>

<tr>
<td><code>"levels"</code></td>
<td>Boolean</td>
<td>

```json
false
```

</td>
<td>
Optional, default true<br><br>
When true, will give XP levels, when false will give XP points.
</td>
</tr>
</table>

### Examples
A good example of a common or uncommon lootable pool entry. Some XP can always come in handy!
```json
{
  "type": "lootables:xp",
  "xp": {
    "min": 3.0,
    "max": 5.0
  },
  "levels": true
}
```