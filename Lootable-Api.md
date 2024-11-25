The Lootable API is designed to be short and sweet. Use it to roll loot, and to register your custom-designed lootable entries.

### Rolling Loot
There are two basic methods for rolling loot with Lootables
* `LootablesApi.supplyLootRandomly`
* `LootablesApi.supplyLootWithChoices`

Both methods take more or less the same inputs, described in detail in the source javadocs. That's really about all there is to rolling loot in Lootables. Whenever loot should be rolled, call one of these methods depending on how you want the loot provided.

### Lootables Command
If you are making a map, testing a table, or otherwise don't want to or can't use the API directly, there is a command for rolling loot.

#### `/lootables random [target(s)] [table_id] [rolls]`
Random mode, will supply directly to the inventory of the target(s)
* `target(s)` - Requitred, a standard player selector
* `table_id` - Required, the resource location of the table to roll. This will have suggestions/autocomplete based on the loaded set of tables.
* `rolls` - Optional, the number of pools rolled. Default 1.

#### `/lootables choose [target(s)] [table_id] [rolls] [choices]`
Choice mode. Will open the choice tile GUI for the target(s) to make their loot choices
* `target(s)` - Requitred, a standard player selector
* `table_id` - Required, the resource location of the table to roll. This will have suggestions/autocomplete based on the loaded set of tables.
* `rolls` - Optional, the number of pools rolled for tile display. Default 3. If left off, choices can't be picked so the loot will be supplied 3 rolls / 1 choice.
* `choices` - Optional, the number of choices the target can make. Default 1.

### Registering Custom Entries
Lootables has a system for creating code-based Lootable Entries that might not otherwise be possible via a data-driven system. The article [[Custom Entry]] covers the basics of creating such an entry. Once your entry pieces are ready simply call
* `LootablesApi.registerCustomEntry`

in order to tell Lootables about it, so it can be linked into tables.