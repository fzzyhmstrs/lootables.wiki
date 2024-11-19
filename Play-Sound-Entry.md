Plays the specified sound and then applies its child entry. 

This is a cosmetic entry; it does not add any standard descriptions or tiles, simply adding a sound to rolling the pool.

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
"lootables:play_sound"
```

</td>
<td></td>
</tr>

<tr>
<td><code>"sound"</code></td>
<td>String</td>
<td>

```json
"minecraft:entity.allay.item_given"
```

</td>
<td>
Required<br><br>
The ID of the sound event to play.
</td>
</tr>

<tr>
<td><code>"volume"</code></td>
<td>Float or Object</td>
<td>

[[Lootable Number]]

</td>
<td>
Optional, default volume 1.0<br><br>
The volume of the sound. Should generally be in the range 0.0-2.0. Volumes >1 do not increase actual volume, it increases the range the sound can be heard from.
</td>
</tr>

<tr>
<td><code>"pitch"</code></td>
<td>Float or Object</td>
<td>

[[Lootable Number]]

</td>
<td>
Optional, default pitch 1.0<br><br>
The volume of the sound. Should generally be in the range 0.5-1.5.
</td>
</tr>

<tr>
<td><code>"child"</code></td>
<td>Object</td>
<td>

Lootable Entry Goes Here

</td>
<td>
Required<br><br>
The nested entry that will <i>actually</i> be applied after the cosmetic effect goes off.
</td>
</tr>
</table>

### Examples
Plays the XP orb pickup sound when the experience entry is chosen.
```json
{
  "type": "lootables:play_sound",
  "sound": "minecraft:entity.experience_orb.pickup",
  "child": {
    "type": "lootables:xp",
    "xp": {
      "min": 25.0,
      "max": 50.0
    },
    "levels": false
  }
}
```