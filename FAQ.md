## Why do I keep on getting errors in the console telling me IridiumSkyblock is disabled?
- You don't have [Vault](https://www.spigotmc.org/resources/vault.34315/) installed
  - [Vault](https://www.spigotmc.org/resources/vault.34315/) is one of the plugins' dependencies and it's required in ordfor the plugin to start.
- You are using CraftBukkit
  - This plugin requires Spigot or one of Spigot's forks to run.
  - We recommend using [Paper](https://papermc.io/) or [Purpur](https://purpur.pl3x.net/).
- YAML Syntax Error
  - If one of your configs is invalid, the plugin will disable itself.
  - We recommend using a [YAML Checker](https://yamlchecker.com/) to check whether your config file is valid or not.

## How do I edit the Cobblestone Generator?
- You can edit it in `upgrades.yml`
  - Inside `upgrades.yml`, under `oresUpgrade`, you will be able to see the cobblestone generator's ore chance and the price for upgrades among other things.
  - Please note that level 1 of the upgrade is the "default" level. This also applies to all of the other upgrades.

## How do I edit the default Island Size?
- You can edit it in `upgrades.yml`
  - Inside `upgrades.yml`, under `sizeUpgrade.upgrades`, you will be able to see how big your island will be, wherein "1" is the default island size.

## How do I edit the items in the chest?
- You have to edit the chest in the schematic file
  - Move the `island.schematic` to your `WorldEdit/schematics` folder.
  - Load and paste the schematic.
  - Edit the chest items.
  - Copy the island and save the schematic
  - Move the schematic back to `IridiumSkyblock/schematics`
- If the above steps didn't work:
  - Please make sure you are using the latest version of WorldEdit. FAWE causes issues with IridiumSkyblock, we don't recommend using it.

## How do I import WorldEdit schematics?
- Steps for importing WorldEdit schematics:
  - Load and Paste your WorldEdit schematic somewhere in your world.
  - "Select" your schematic by doing `/is pos 1` and `/is pos 2`.
  - Save the schematic by doing `/is saveschematic <schematic name>`. The file will be saved in `/plugins/IridiumSkyblock/schematics/`
  - Edit `plugins/IridiumSkyblock/schematics.yml` and add your schematic there.
  - Reload the plugin using `/is reload`