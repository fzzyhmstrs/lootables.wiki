Grants the player a temporary (until next relog, dimension change, or death) or permanent stat boost.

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
"lootables:attribute"
```

</td>
<td></td>
</tr>

<tr>
<td><code>"attribute"</code></td>
<td>String</td>
<td>

```json
"minecraft:generic.armor"         
```

</td>
<td>
</td>
</tr>

<tr>
<td><code>"value"</code></td>
<td>Number</td>
<td>

```json
1.0
```

</td>
<td>The numerical adder to apply per the formulas in the Minecraft wiki.<br><br>
[Attribute Modifiers Explanation](https://minecraft.fandom.com/wiki/Attribute#Modifiers)
</td>
</tr>

<tr>
<td><code>"operation"</code></td>
<td>String or Number</td>
<td>

```json
"add_value"
"add_mutliplied_base",
"add_multiplied_total"
```

```json
0
1
2
```

</td>
<td>
Optional, default "add_value" / 0<br><br>
The numerical adder to apply per the formulas in the Minecraft wiki.<br><br>
<a href="https://minecraft.fandom.com/wiki/Attribute#Modifiers">Attribute Modifiers Explanation</a>
</td>
</tr>

<tr>
<td><code>"persistent"</code></td>
<td>Boolean</td>
<td>

```json
true
```

</td>
<td>
Optional, default false<br><br>
Whether the attribute will "fall off" after leaving the game, dying, or switching dimensions (default), or will be a permanent buff.
</td>
</tr>
</table>

### Examples
A typical attribute entry, with persistence
```json
{
  "type": "lootables:attribute",
  "attribute": "minecraft:generic.attack_damage",
  "value": 1.0,
  "operation": "add_value",
  "persistent": true
}
```

If you are using add_value and don't want persistence, those can be left off.
```json
{
  "type": "lootables:attribute",
  "attribute": "minecraft:generic.attack_damage",
  "value": 1.0
}
```