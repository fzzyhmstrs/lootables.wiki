The Lootable API is designed to be short and sweet. Use it to roll loot, reset `IdKeys`, and to register your custom-designed lootable entries.

### Rolling Loot
There are two basic methods for rolling loot with Lootables
* `LootablesApi.supplyLootRandomly`
* `LootablesApi.supplyLootWithChoices`

Both methods take more or less the same inputs, described in detail in the source javadocs. That's really about all there is to rolling loot in Lootables. Whenever loot should be rolled, call one of these methods depending on how you want the loot provided.

To supply loot from a single Lootable Pool without rolling an entire table, use
* `LootablesApi.supplySinglePool`

### Reset an `IdKey`
Reset an `IdKey` for either a specific player or for all players using
* `LootablesApi.resetKey`

### Lootables Command
If you are making a map, testing a table, or otherwise don't want to or can't use the API directly, there is a command for rolling loot.

#### `/lootables random [target(s)] [table_id] [rolls]`
Random mode, will supply directly to the inventory of the target(s)
* `target(s)` - Required, a standard player selector
* `table_id` - Required, the resource location of the table to roll. This will have suggestions/autocomplete based on the loaded set of tables.
* `rolls` - Optional, the number of pools rolled. Default 1.

#### `/lootables random [target(s)] [table_id] keyed <max_uses> [id_key] [rolls]`
Random mode, will supply directly to the inventory of the target(s). This table will be keyed to the `IdKey` set after `keyed`. Players will only be able to roll this table N times (default 1), based on the unique key.
* `target(s)` - Required, a standard player selector
* `table_id` - Required, the resource location of the table to roll. This will have suggestions/autocomplete based on the loaded set of tables.
* `max_uses` - Optional, the number of times a certain player can roll a table keyed with this. Default 1.
* `id_key` = Required, the unique key id for this keyed roll. Identifier in the form `blah` or `bloop:doop`
* `rolls` - Optional, the number of pools rolled. Default 1.

#### `/lootables choose [target(s)] [table_id] [rolls] [choices]`
Choice mode. Will open the choice tile GUI for the target(s) to make their loot choices
* `target(s)` - Required, a standard player selector
* `table_id` - Required, the resource location of the table to roll. This will have suggestions/autocomplete based on the loaded set of tables.
* `rolls` - Optional, the number of pools rolled for tile display. Default 3. If left off, choices can't be picked so the loot will be supplied 3 rolls / 1 choice.
* `choices` - Optional, the number of choices the target can make. Default 1.

#### `/lootables choose [target(s)] [table_id] keyed <max_uses> [id_key] [rolls] [choices]`
Choice mode. Will open the choice tile GUI for the target(s) to make their loot choices. This table will be keyed to the `IdKey` set after `keyed`. Players will only be able to roll this table N times (default 1), based on the unique key.
* `target(s)` - Required, a standard player selector
* `table_id` - Required, the resource location of the table to roll. This will have suggestions/autocomplete based on the loaded set of tables.
* `max_uses` - Optional, the number of times a certain player can roll a table keyed with this. Default 1.
* `id_key` = Required, the unique key id for this keyed roll. Identifier in the form `blah` or `bloop:doop`
* `rolls` - Optional, the number of pools rolled for tile display. Default 3. If left off, choices can't be picked so the loot will be supplied 3 rolls / 1 choice.
* `choices` - Optional, the number of choices the target can make. Default 1.

#### `/lootables reset_key <max_uses> [id_key] [targets]`
Resets an `IdKey`, for all players or for certain targets, allowing them to roll tables with that key again in the future. Make sure to exactly match the key as entered in the `random` or `choose` command. `3 blah:bloo` is a different `IdKey` than `5 blah:bloo`.
* `max_uses` - Optional, the number of times a certain player can roll a table keyed with this. Default 1.
* `id_key` = Required, the unique key id for this keyed roll. Identifier in the form `blah` or `bloop:doop`
* `target(s)` - Optional, a standard player selector. By default every players keys will be reset.

### Registering Custom Entries
Lootables has a system for creating code-based Lootable Entries that might not otherwise be possible via a data-driven system. The article [[Custom Entry]] covers the basics of creating such an entry. Once your entry pieces are ready simply call
* `LootablesApi.registerCustomEntry`

in order to tell Lootables about it, so it can be linked into tables.