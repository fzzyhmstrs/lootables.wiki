Applies an entry from a list of children entries randomly. This is an "OR" entry.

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
"lootables:random"
```

</td>
<td></td>
</tr>

<tr>
<td><code>"children"</code></td>
<td>Array of Objects</td>
<td>

```json
[
  child_entry_1,
  child_entry_2,
  child_entry_n
]
```

</td>
<td>
Required<br><br>
The sub-entries that are chosen from when this entry is applied. One child from this list will be applied.<br><br>
An empty list is not allowed. The pool/table will fail to parse.
</td>
</tr>
</table>

### Examples
Slaps a [[Heal Entry]] and [[Experience Entry]] together
```json
{
  "type": "lootables:multi",
  "children": [
    {
      "type": "lootables:heal",
      "amount": {
        "n": 6,
        "p": 0.5
      }
    },
    {
      "type": "lootables:xp",
      "xp": {
        "min": 3.0,
        "max": 5.0
      },
      "levels": true
    }
  ]
}
```