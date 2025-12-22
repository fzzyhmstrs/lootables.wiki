Runs a command (or a function, using the `/function` command).

**Note:** For this entry type it is a very good idea to fill in the `desc` field of the Lootable Pool you are making. If you don't the player won't have any idea what the command will do if picked!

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
"lootables:command"
```

</td>
<td></td>
</tr>

<tr>
<td><code>"command"</code></td>
<td>String</td>
<td>

```json
"/function custom:example/test"              
```

</td>
<td>
Valid minecraft command.
</td>
</tr>
</table>

### Examples
Fills a 7x3x7 area directly underneath the player with water. Why would you want this to be a reward? ¯\_(ツ)_/¯
```json
{
  "type": "lootables:command",
  "command": "/fill ~-3 ~-3 ~-3 ~3 ~-1 ~3 water"
}
```

A description is strongly recommended. A basic Lootable Pool with a command descripton like above.
```json
{
  "id": "mod_id:wurter",
  "desc": "Fills a 7x3x7 area directly underneath you with water",
  "entry": {
    "type": "lootables:command",
    "command": "/fill ~-3 ~-3 ~-3 ~3 ~-1 ~3 water"
  }
}
```