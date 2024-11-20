The Lootable API is designed to be short and sweet. Use it to roll loot, and to register your custom-designed lootable entries.

### Rolling Loot
There are two basic methods for rolling loot with Lootables
* `LootablesApi.supplyLootRandomly`
* `LootablesApi.supplyLootWithChoices`

Both methods take more or less the same inputs, described in detail in the source javadocs. That's really about all there is to rolling loot in Lootables. Whenever loot should be rolled, call one of these methods depending on how you want the loot provided.

### Registering Custom Entries
Lootables has a system for creating code-based Lootable Entries that might not otherwise be possible via a data-driven system. The article [[Custom Entry]] covers the basics of creating such an entry. Once your entry pieces are ready simply call
* `LootablesApi.registerCustomEntry`

in order to tell Lootables about it, so it can be linked into tables.