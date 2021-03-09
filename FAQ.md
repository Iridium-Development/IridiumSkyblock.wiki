## [](#cobblestone-generator)Cobblestone Generator

Q: How do I edit the Cobblestone Generator?

A: If you look in your Upgrades.json you will see the configuration for all upgrades found in /is upgrade. Under "ores" you will see:
```JSON
    "oresUpgrade": {
        "enabled": true,
        "slot": 16,
        "upgrades": {
          "1": {
            "crystalsCost": 15,
            "vaultCost": 0,
            "size": 0,
            "ores": [
              "COBBLESTONE:30",
              "IRON_ORE:30",
              "COAL_ORE:30",
              "DIAMOND_ORE:10"
            ],
            "netherores": [
              "COBBLESTONE:30",
              "IRON_ORE:30",
              "COAL_ORE:30",
              "DIAMOND_ORE:10"
            ]
          },
          "2": {
            "crystalsCost": 15,
            "vaultCost": 0,
            "size": 0,
            "ores": [
              "COBBLESTONE:15",
              "IRON_ORE:40",
              "COAL_ORE:40",
              "DIAMOND_ORE:20"
            ],
            "netherores": [
              "COBBLESTONE:15",
              "IRON_ORE:40",
              "COAL_ORE:40",
              "DIAMOND_ORE:20"
            ]
          },
          "3": {
            "crystalsCost": 15,
            "vaultCost": 0,
            "size": 0,
            "ores": [
              "COBBLESTONE:5",
              "IRON_ORE:50",
              "COAL_ORE:50",
              "DIAMOND_ORE:30"
            ],
            "netherores": [
              "COBBLESTONE:5",
              "IRON_ORE:50",
              "COAL_ORE:50",
              "DIAMOND_ORE:30"
            ]
          }
        }
      }
```
The "1" "2" "3" represent the Level of the upgrade where "1" is the default upgrade. You then have cost which is the cost of Crystals it takes to upgrade them. To edit the ores which are generated and there chance you need to look under "ores" which contains a Material followed by a number. This number must be a whole number and cannot contain a decimal place. The numbers do not have to add up to 100\. "ores" represents the ores that generate on your normal island. "netherores" represent the ores that generate in the nether

* * *

## [](#island-size)Island Size

Q: How do I edit the default Island Size

A: Go into Upgrades.json and locate size. It should look like this
```json
      "sizeUpgrade": {
        "enabled": true,
        "slot": 10,
        "upgrades": {
          "1": {
            "crystalsCost": 15,
            "vaultCost": 0,
            "size": 50
          },
          "2": {
            "crystalsCost": 15,
            "vaultCost": 0,
            "size": 100
          },
          "3": {
            "crystalsCost": 15,
            "vaultCost": 0,
            "size": 150
          }
        }
      },
```
the "1" is the default island size and the rest ("2" and "3") are available upgrades in /is upgrades. You can add more upgrades if you want to, just make sure to follow the json rules. If you add a "4", there will need to be a , after 3\. If you are unsure about the syntax, paste you Upgrades.json into a [JSON Tester](http://web.archive.org/web/20200916100907/https://jsonchecker.com/)

* * *

## [](#chest-items)Chest Items

Q: How do I edit the items in the chest?

A: You have to edit the chest in the schematic file. Move the island.schematic to your WorldEdit/schematics folder. Load and paste. Then edit the chest items. Now copy the island and save the schematic then move it back to IridiumSkyblock/schematics folder and your done. For a little more in depth explanation of loading and using schematics read below.

* * *

## [](#add-schematics)Add Schematics

Q: How do I add an Island Schematic ?

A: Build the island you want to use as a schematic in the sky "TIP: /up 1 to place your first block" . Using World Edit make a selection of the island . Then //copy . Then //schem save island_name . There are two options to using your new schematic . The first option allows you to keep the default island and use your custom island also. A gui to choose is presented in this option. The second option there is no gui because there is only one schematic .

Option 1:

Open the folder that your World Edit saves the schematics too and either drag and drop into Iridium Skyblock schematics folder or copy and paste. Edit the schematics.json to add the new schematic. Below is the json with a new island added . Make sure the formatting is correct , if you are unsure , run it through a json checker .
```json
    {
      "schematics": [
        {
          "name": "island.schematic",
          "x": 0.0,
          "y": 0.0,
          "z": 0.0,
          "netherisland": "nether.schematic",
          "permission": "",
          "item": "LEGACY_GRASS",
          "displayname": "&b&lDefault Island",
          "lore": [
            "&7The default island"
          ]
        },
        {
          "name": "your_island_name.schematic",
          "x": 0.0,
          "y": 0.0,
          "z": 0.0,
          "netherisland": "nether.schematic",
          "permission": "",
          "item": "LEGACY_APPLE",
          "displayname": "your_island_name",
          "lore": [
            "&7The default island"
          ]
        }
      ]
    }
```
Option 2:

If you just want to replace the current island, then name your new schematic : island and make sure the extension says schematic and not just schem , it has to be named exactly like the original for it to work. With this option you do not have to edit the schematics.json .

It is best if you can restart your server , but you can reload also . That should be it . Below are a few links to help you .

[JSON Checker](http://web.archive.org/web/20200916100907/https://jsonchecker.com/)

[Making a selection](http://web.archive.org/web/20200916100907/https://worldedit.enginehub.org/en/latest/usage/regions/selections/#selecting-cuboids) and the rest of the WE commands are covered there as well .

* * *

## [](#island-distance)Island Distance

Q: How do I edit the distance between islands?

A: You can change this in the config.json file `"distance": 151,` please note this MUST be higher than the default island size, and any preexisting islands wont be affected

* * *

## [](#mission-rewards)Mission Rewards

Q: Why don't I receive rewards when I complete an island mission?

A: Island vault rewards are automatically deposited into the /is bank you can retrieve them from there

* * *

## [](#limit-blocks)Limit Blocks

Q: How can I limit certain blocks such as hoppers for peoples island

A: You can do this in the config.json by editing the "limitedBlocks" section
```json
      "limitedBlocks": {
        "HOPPER": 50,
        "SPAWNER": 10
      },
```
Simply add the block you want to limit along with the max value

* * *

## [](#cant-build-on-island)Cant Build on Island

Q: Why cant I build on my island?

A: There are many reasons for this, so ill list the most common ones below:

*   Made sure your spawn-protection is set to 0 in your server.properties
*   Make sure no other plugin such as world guard is blocking you from placing blocks
*   Make sure you have the correct permissions to build in your /is permissions

* * *

## [](#plugin-disabled)Plugin Disabled

Q: I keep getting errors in console telling me IridiumSkyblock is disabled.

A: There are many reasons for this, so ill list the most common ones below:

*   You dont have Vault installed - Vault is one of the plugins dependencies and it requires it for the plugin to start
*   You are running CraftBukkit - This plugin requires Spigot or one of Spigots forks to run, I recommend [PaperSpigot](http://web.archive.org/web/20200916100907/https://papermc.io/downloads)
*   You are running 1.8 - Although 1.8 versions are support, 1.8 doesn't have the necessary api's to display island borders amongst other things, instead please use 1.8.8 or another 1.8 version
*   Invalid configuration If one of your configurations is invalid, the plugin will disable

If none of these reasons are true, or you want to see which plugin is invalid, please scroll up to the top of the console and it will give a reason why the plugin is disabled, if you want to check what is wrong with your config, please use [JSON Checker](http://web.archive.org/web/20200916100907/https://jsonchecker.com/)

* * *

## [](#holographic-displays)Holographic Displays

Q: How do I set up Holographic Displays?

A: If on your server you wish to have a hologram displaying the Island Top leader board, or how long until the challenges reset then this is a simple tutorial to showcase how.

Firstly, the plugin you will need first is [Holographic Displays](http://web.archive.org/web/20200916100907/https://dev.bukkit.org/projects/holographic-displays). Once this is installed you will also need to install [ProtocolLib](http://web.archive.org/web/20200916100907/https://www.spigotmc.org/resources/protocollib.1997/), [PlaceholderAPI](http://web.archive.org/web/20200916100907/https://www.spigotmc.org/resources/placeholderapi.6245/) to enable the use of Placeholders and [HolographicExtensions](http://web.archive.org/web/20200916100907/https://www.spigotmc.org/resources/holographicextension.18461/) which is an extensions of HolographicDisplays which, among other things, enables the use of Placeholders from PlaceholderAPI in Holograms.

Once all four plugins are installed, simply follow the normal steps you would use to generate a hologram, using the placeholders for IridiumSkyblock which can be found [here](http://web.archive.org/web/20200916100907/https://github.com/IridiumLLC/IridiumSkyblock/wiki/Placeholders).

_Tip: If you want to include multiple placeholders, but cannot fit them in a chat message, HolographicDisplays allows you to edit a hologram in it's database.yml file. Simply edit the text as you would in game, save the file, and reload HolographicDisplays_

Here is an example of creating a Leaderboard:

Step 1: Create a hologram ![/hd create islandtop3 &6Top 3 Islands](https://camo.githubusercontent.com/18be0be15936e6be194b86005894551c790f926b/68747470733a2f2f692e696d6775722e636f6d2f695553443464512e706e67)

Step 2: Add the lines, using the placeholders ![](https://camo.githubusercontent.com/6e80f7da7e1182588d3fa4910f7437f7ac6414b1/68747470733a2f2f692e696d6775722e636f6d2f4331734d4f51542e706e67) ![](https://camo.githubusercontent.com/872d62123a8091af7100e4708d3842be92eb23ee/68747470733a2f2f692e696d6775722e636f6d2f3355504c3062782e706e67) ![](https://camo.githubusercontent.com/52226f7e81b8997407b5bbc22f102f9fc9632219/68747470733a2f2f692e696d6775722e636f6d2f32717a6e78476d2e706e67)

Step 3: If you want to use multiple placeholders, open the database.yml file in the HolographicDisplays folder inside your plugins directory, find the name of your hologram and edit each line ![](https://camo.githubusercontent.com/a9f0ebc09a2c7b0abdd8d4e9ddb0fae9370f6db0/68747470733a2f2f692e696d6775722e636f6d2f487242446e4e4a2e706e67)

Step 4: Your hologram is finished

![](https://camo.githubusercontent.com/bc468714b113726f8ed131f0c8982f4125fc3008/68747470733a2f2f692e696d6775722e636f6d2f5356534d66616b2e706e67)