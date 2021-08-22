


# Please install [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) or [MVdWPlaceholderAPI](https://www.spigotmc.org/resources/mvdwplaceholderapi.11182/) to use these placeholders.  

**Important Note:** There are no ecloud extensions for IridiumSkyblock in PlaceholderAPI. This simply means that you *don't* have to do `/papi ecloud download <extension>`. The placeholders will simply work. Doing the command might has a chance of breaking these placeholders.

---
### Placeholder prefix
There are currently three prefixes for all of IridiumSkyblock's placeholders, these are `iridiumskyblock_island_`, `iridiumskyblock_current_`, and `iridiumskyblock_island_top_#_`. This is to tell the plugin how the placeholder will be parsed. 

`iridiumskyblock_island_` will show the placeholder result for the player's own island.
`iridiumskyblock_current_` will show the placeholder result for the island that the player is currently on.
`iridiumskyblock_island_top_#_` will show the placeholder result for the island top `#`.

**Important things to consider:**

* If you have **PlaceholderAPI** installed, you need to wrap the placeholder with percentage signs, here's an example: `%iridiumskyblock_island_value%`.

* If you are using **MVdWPlaceholderAPI,** you need to wrap the placeholder with a curly bracket, here's an example: `{iridiumskyblock_island_value}`. 

* Placeholders with `#` should be replaced with the island's ranking on the island top, here's an example: `%iridiumskyblock_island_top_1_name%`.

* Placeholders with `upgradeType` should be replaced with the type of upgrade. Currently, you can replace it with `blocklimit`, `member`, `size`, `warp`, and `generator`.

The main takeaway from this is that the "format" of the placeholders look like "`prefix_placeholder`", or to give an example: "`iridiumskyblock_island_value`".

---

### List of Placeholders

|   Placeholder   |   Description   | 
| --------------- | --------------- |
|name|This will return the island's name.
|owner|This will return the island owner's name.
|rank|This will return the island's rank in the island top.
|level|This will return the island's total level.
|value|This will return the island's total value.
|members|This will return the number of members on the island.
|experience|This will return the amount of experience the island currently has.
|experience_required|This will return how much experience is required for the next level.
|experience_remaining|This will return how much remaining experience is needed to level up.
|overworld_biome|This will return the island's selected biome in the overworld.|
|nether_biome|This will return the island's selected biome in the nether.|
|end_biome|This will return the island's selected biome in the end.|
|bank_experience|This will return the island's total experience in the bank.
|bank_crystals|This will return the island's total amount of crystals in the bank.
|bank_money|This will return the island's total amount of money in the bank.
|upgrade_`upgradeType`_level|This will return the island's upgrade level of the specified upgradeType. 
|upgrade_member_amount|This will return the max amount of island members that the island can get.
|upgrade_warp_amount|This will return the max amount of island warps that the island can get.
|upgrade_size_dimensions|This will return the island's size dimensions. 