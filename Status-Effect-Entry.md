Grants the player a status effect.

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
"lootables:status"
```

</td>
<td></td>
</tr>

<tr>
<td><code>"status"</code></td>
<td>Object</td>
<td>

See Status Definition

</td>
<td>
Required<br><br>
Lootable Number defines the amount the player is healed.
</td>
</tr>
</table>

### Status Definition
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
"minecraft:strength"
```

</td>
<td>Registered ID of the status effect.</td>
</tr>

<tr>
<td><code>"amplifier"</code></td>
<td>Integer</td>
<td>

```json
3
```

</td>
<td>
Optional, default 0<br><br>
The amplification of the status. Amplification is (level - 1). Value must be between 0-255.
</td>
</tr>

<tr>
<td><code>"duration"</code></td>
<td>Integer</td>
<td>

```json
200
```

</td>
<td>
Optional, default 0<br><br>
The duration of the status in ticks. 20 ticks is one second. Value should be greater than 0.
</td>
</tr>

<tr>
<td><code>"ambient"</code></td>
<td>Boolean</td>
<td>

```json
true
```

</td>
<td>
Optional, default false<br><br>
Whether Minecraft considers the effect "ambient", like a beacon effect.
</td>
</tr>

<tr>
<td><code>"show_particles"</code></td>
<td>Boolean</td>
<td>

```json
false
```

</td>
<td>
Optional, default true<br><br>
Whether potion particles will appear while the effect is active.
</td>
</tr>

<tr>
<td><code>"show_icon"</code></td>
<td>Boolean</td>
<td>

```json
false
```

</td>
<td>
Optional, defaults to the value of <code>show_particles</code><br><br>
Whether a status effect icon appears in the players HUD.
</td>
</tr>

<tr>
<td><code>"hidden_effect"</code></td>
<td>Boolean</td>
<td>

Status Definition

</td>
<td>
Optional, no default<br><br>
Recursive hidden effect that is applied when this one runs out. This is itself a status effect, just like built by this definition, nested inside its parent.<br><br>
This hidden effect can have its own hidden effect, and so on. Probably don't go too crazy with it though.
</td>
</tr>
</table>

### Examples
15 minutes of water breathing! Heck yeah.
```json
{
  "type": "lootables:status",
  "status": {
    "id": "minecraft:water_breathing",
    "duration": 18000,
    "ambient": true
  }
}
```