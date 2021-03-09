* * *

Config.json

`prefix` This is the String value that will appear infront of every message that this plugin sends. in messages.json the placeholder `%prefix%` Will be replaced with this

`worldName` This is the String value of the world names that the plugin will use. The nether world will be worldName_nether

`chatRankPlaceholder` This is the String value that the Chat will replace with your current island rank. This is used for chat plugins such as essentialsChat

`chatValuePlaceholder` This is the String value that the Chat will replace with your current island value. This is used for chat plugins such as essentialsChat

`chatNAMEPlaceholder` This is the String value that the Chat will replace with your current island name. This is used for chat plugins such as essentialsChat

`doIslandBackup` This is the Boolean value that will dictate whether the plugin will backup your `islandmanager.json` In the future this may also backup your island worlds

`islandShop` This is the Boolean value that will dictate whether the plugin will use the island shop (/is shop) If disabled the command will no longer work.

`automaticUpdate` This is the Boolean value that will dictate whether the plugin will automatically update to the latest spigot version

`defaultIslandPublic` This is the Boolean value that will dictate whether new islands will be public or private (This dictates whether people can visit the islands as players wanting to join islands will always need an invite)

`netherIslands` This is the Boolean value that will dictate whether the plugin will allow players to visit their nether Islands, If set to false NetherPortals will be disabled

`islandMenu` This is the Boolean value that will dictate whether the plugin will show players their islandMenu when the command `/is` is issued, if this is set to false, the command will teleport the player to their island home, or if they dont have an island, create one for them

`voidTeleport` This is the Boolean value that will dictate whether the plugin will teleport players to the island home if they fall into the void.

`notifyAvailableUpdate` This is the Boolean value that will dictate whether the plugin will notify `opped` players when the plugin has an available update. this message will not appear to regular players

`disableExplosions` This is the Boolean value that will dictate whether the plugin will disable use of tnt on players islands (This was added as somone built a tnt cannon on my old server which was used to grief another island)

`clearInventories` This is the Boolean value that will dictate whether the plugin will clear player inventories when the island gets deleted/regenerated.

`debugSchematics` This is the Boolean value that will dictate whether the plugin will log debug messages for your current schematic. This is only to be used If you are having trouble with your schematic and someone asks for this. (If enabled this will output alot of data to your console every time somone creates/regenerates their island)

`restartUpgradesOnRegen` This is the Boolean value that will dictate whether the plugin will reset island upgrades on `/is regen`

`allowWaterInNether` This is the Boolean value that will dictate whether the plugin will allow players to place water in the nether to create generators in their nether islands. (The nether generators are different to the overworld one as dictated in upgrades.json)

`deleteBackupsAfterDays` This is the Integer value which will dictate after how many days the island backups will be deleted. This is to reduce disk space

`distance` This is the Integer value which will dictate how far apart islands are. This value will need to be higher than the max size distance in upgrades.json (however since 2.2.1 This will automatically update if it is lower than the max distance in upgrades.json)

`backupIntervalMinutes` This is the Integer value which will dictate after often the island backup will occur if enabled.

`valuePerLevel` This is the Double value which will dictate how much island value is per level. This was added by request as a way to compress the island value. If a player has 199 value and this is set to 100, the player will have 1 level. If they have 200 value. They will have 2 levels.

`blocksPerTick` This is the Integer value which will dictate how many blocks the plugin scans per second. If you are experiencing lag it is recommended to decrease this value. The higher this value is the quicker new blocks added by world edit will be calculated. Blocks that are manually placed/moved will automatically be added.

`islandsUpdateInterval` This is the Integer value which will dictate how often the island value will be calculated. This is measured in ticks. There are 20 ticks every second, so with the default value `5`, a new island will be calculated every 0.25 seconds. (This uses a queue system so if you have more islands it may take longer to calculate. If you have 10 islands then to calculate all islands it will take 2.5 seconds. If you have 100 islands it will take 25 seconds ect)

`dailyMoneyInterest` This is the Integer Percent value which will dictate how much interest the islands will get at the end of every day. 0.5 means you get an extra 0.5% of money at the end of the day. meaning if you Have $1000 this will be multiplied by 1.005 to get $1005

`dailyCrystalsInterest` This is the Integer Percent value which will dictate how much interest the islands will get at the end of every day. 5 means you get an extra 5% of crystals at the end of the day. meaning if you Have 1000 crystals this will be multiplied by 1.05 to get 1050

`dailyExpInterest` This is the Integer Percent value which will dictate how much interest the islands will get at the end of every day. 0.01 means you get an extra 0.01% of experiance at the end of the day. meaning if you Have 1000 this will be multiplied by 1.01 to get 1000.1 experiance, however this gets rounded to 1000

`defaultBiome` This is the Biome which will be used by default to create the islands. A full list of biomes can be found at [https://hub.spigotmc.org/javadocs/spigot/org/bukkit/block/Biome.html](http://web.archive.org/web/20200916100908/https://hub.spigotmc.org/javadocs/spigot/org/bukkit/block/Biome.html) (This will depend on your spigot version)

`netherBiome` This is the Biome which will be used by default to create the nether islands. A full list of biomes can be found at [https://hub.spigotmc.org/javadocs/spigot/org/bukkit/block/Biome.html](http://web.archive.org/web/20200916100908/https://hub.spigotmc.org/javadocs/spigot/org/bukkit/block/Biome.html) (This will depend on your spigot version)

`missionRestart` This is the value that will dictate when your missions will be reset. Possible values are `Never`, `Daily`, `Weekly` or `Instantly`

`defaultPermissions` are The list of booleans which will dictate what the default permissions are for each role in your island. This can be changed individually by each island by using /is permissions

`islandTopSlots` The are the list of island ranks which will be shown in /is top along with what slot they will be in.

* * *