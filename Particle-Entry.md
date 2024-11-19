Spawns particles around the loot drop location (generally the players position, or the location of the loot box perhaps)

This is a cosmetic entry; it does not add any standard descriptions or tiles, simply adding a splash of particles to rolling the pool.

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
"lootables:particle"
```

</td>
<td></td>
</tr>

<tr>
<td><code>"count"</code></td>
<td>Integer or Object</td>
<td>

[[Lootable Number]]

</td>
<td>
Optional, default 100<br><br>
The number of particles to spawn. You probably need more than you think.
</td>
</tr>

<tr>
<td><code>"radius"</code></td>
<td>Integer or Object</td>
<td>

[[Lootable Number]]

or

See Radius Definition below

</td>
<td>
Optional, default 1 block radius sphere<br><br>
The shape of the particle splash. Can either be a single Lootable Number, or a complex Radius (see below)
</td>
</tr>

<tr>
<td><code>"speed"</code></td>
<td>Float or Object</td>
<td>

[[Lootable Number]]

</td>
<td>
Optional, default 0.0<br><br>
The velocity that the particles "explode" out from the center of the splash.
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

### Radius Definition
<table>
<tr>
<th>Key</th>
<th>Type</th>
<th>Value Example</th>
<th>Note</th>
</tr>

<tr>
<td><code>"x"</code></td>
<td>String</td>
<td>

```json
4.5
```

</td>
<td>The X radius of the particle cloud</td>
</tr>

<tr>
<td><code>"y"</code></td>
<td>String</td>
<td>

```json
2.5
```

</td>
<td>The Y (vertical) radius of the particle cloud</td>
</tr>

<tr>
<td><code>"z"</code></td>
<td>String</td>
<td>

```json
4.5
```

</td>
<td>The Z radius of the particle cloud</td>
</tr>
</table>

### Examples
Spawns a clouds of hearts as well as healing the player.
```json
{
  "type": "lootables:particle",
  "particle": "minecraft:heart",
  "count": 80,
  "radius": {
    "x": 3.5,
    "y": 2.0,
    "z": 3.5
  },
  "speed": 0.5,
  "child": {
    "type": "lootables:heal",
    "amount": {
      "n": 6,
      "p": 0.5
    }
  }
}
```