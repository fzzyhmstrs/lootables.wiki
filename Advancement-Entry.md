Grants the player an advancement, plain and simple. Useful for pools that unlock recipes or other advancement-gated progression mechanics.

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
"lootables:advancement"
```

</td>
<td></td>
</tr>

<tr>
<td><code>"advancement"</code></td>
<td>String</td>
<td>

```json
"minecraft:story/enter_the_nether"              
```

</td>
<td>
Valid advancement identifier.
</td>
</tr>
</table>

### Examples
Unlocks the `We Need To Go Deeper` advancement when rolled or chosen
```json
{
  "type": "lootables:advancement",
  "advancement": "minecraft:story/enter_the_nether"
}
```