## Configuration.yml

This is the main config file of IridiumSkyblock, where you can enable, disable or change certain features of the plugin. If you have any questions, please feel free to ask on our [discord server.](https://discord.gg/6mdyZbuSDk)

  
| Config Option | Description |  Possible Values |
|--|--|--|
| prefix | The prefix of all of the messages sent by the plugin. | Any string value |
| worldName | The name of the world that the plugin will generate. This is where all of the islands will be created. | Any string value |
| islandCreateTitle | The title that will be shown to players when they create an island. | Any string value |
| islandCreateSubtitle | The subtitle of "islandCreateTitle". | Any string value |
| dateTimeFormat | The date time format that the plugin will use | `EEEE` - day of the week, `MMMM` - month, `dd` day, `HH` - hour, `mm` - minute, `ss` - second. For more information, please read [this tutorial.](http://tutorials.jenkov.com/java-internationalization/simpledateformat.html)|
| placeholderDefaultValue | The text that will show up if a placeholder does not have any value (null). | Any string value | 
| clearInventoryOnRegen | This will dictate whether players' inventory will be cleared upon island deletion, or island regen or not. | `true` or `false` | 
| clearEnderChestOnRegen | This will dictate whether players' ender chest will be cleared upon island deletion or island regen. | `true` or `false` | 
| defaultIslandPublic | This will dictate whether the player's island is public or private upon island creation. Public islands can be visited by other players, as opposed to private islands. | `true` or `false` | 
| voidTeleport | This will dictate whether the players will get automatically teleported to their island home when they fall to the void or not.| `true` or `false` | 
| netherIslands | This will dictate whether nether islands are enabled or not. Players must go through a nether portal in order to go to their nether island. | `true` or `false` | 
| endIslands | This will dictate whether end islands are enabled or not. Players must go through an end portal in order to go to their end island. | `true` or `false` | 
| respawnOnIsland | This will dictate whether the players will respawn on their island upon death or not. | `true` or `false` | 
| distance | This will dictate how far adjacent islands are from each other's island center. | Any positive integer value | 
| schematicPastingDelay | This will dictate how fast (in ticks) the schematic will paste. Setting this to 0 would paste the schematic instantly. | Any positive integer value | 
| islandRecalculateInterval | This will dictate how often (in seconds) the plugin will recalculate island values. | Any positive integer value | 
| maxIslandName | This will dictate the maximum amount of characters allowed for island names. | Any positive integer value higher than `minIslandName` |
| minIslandName | This will dictate the minimum amount of characters allowed for island names. | Any positive integer value lower than `maxIslandName` |
| teleportDelay | This will dictate how long (in seconds) the player has to wait before teleporting. | Any positive integer value |
| islandLevelUpSound | The sound that will play once a player's island levels up | Please refer to [this page.](https://github.com/CryptoMorin/XSeries/blob/master/src/main/java/com/cryptomorin/xseries/XSound.java#L63) |
| numberFormatter | In this section, you will be able to configure how the abbreviated values would look like (values will change from 1000 - > 1k or 1,200 -> 1.2k). | None |
| numberAbbreviationDecimalPlaces | The number of decimal places in the abbreviated value. | Any positive integer value |
| thousandAbbreviation | The suffix of values in the thousands. | Any string value |
| millionAbbreviation | The suffix of values in the millions. | Any string value |
| billionAbbreviation | The suffix of values in the billions. | Any string value |
| displayNumberAbbreviations | This will dictate whether numbers should be abbreviated or not. | Any string value |
| generatorSettings | In this section, you will be able to configure what type of island will generate. | None |
| generatorType | This will dictate whether the plugin will generate a skyblock or an ocean island. | `SKYBLOCK` or `OCEAN` |
| waterHeight | This will determine how high the water will be. This config option will be ignored if `SKYBLOCK` is your `generatorType`.  | 0 - 256 
| minOceanFloorLevel | This will determine the minimum y level of the ocean floor. This config option will be ignored if `SKYBLOCK` is your `generatorType`.  | 0 - 256 (This value must be lower than `maxOceanFloorLevel`) |
| maxOceanFloorLevel | This will determine the maximum y level of the ocean floor. This config option will be ignored if `SKYBLOCK` is your `generatorType`.  | 0 - 256 (This value must be higher than `minOceanFloorLevel`) |
| oceanFloorBottomMaterial | This will determine the block that will be placed at the "bottom" of the ocean floor.  This config option will be ignored if `SKYBLOCK` is your `generatorType`.  | Blocks (Please refer to [this page](https://toolkit.savagelabs.net/tools/xmaterial)) |
| oceanFloorTopMaterial | This will determine the block that will be placed at the "top" of the ocean floor.  This config option will be ignored if `SKYBLOCK` is your `generatorType`.  | Blocks( Please refer to [this page](https://toolkit.savagelabs.net/tools/xmaterial)) |