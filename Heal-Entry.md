Heals the player the given amount.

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
"lootables:heal"
```

</td>
<td></td>
</tr>

<tr>
<td><code>"amount"</code></td>
<td>Integer, Float, or Object</td>
<td>

[[Lootable Number]]

</td>
<td>
Required<br><br>
Lootable Number defines the amount the player is healed.
</td>
</tr>
</table>

### Examples
Heal approximately 3 hearts. A good common or uncommon pool!
```json
{
  "type": "lootables:heal",
  "amount": {
    "n": 6,
    "p": 0.5
  }
}
```