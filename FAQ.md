# Table of Contents
- [Why do I keep on getting errors in the console telling me IridiumSkyblock is disabled?](https://github.com/Iridium-Development/IridiumSkyblock/wiki/FAQ#why-do-i-keep-on-getting-errors-in-the-console-telling-me-iridiumskyblock-is-disabled)
- [How do I edit the Cobblestone Generator?](https://github.com/Iridium-Development/IridiumSkyblock/wiki/FAQ#how-do-i-edit-the-cobblestone-generator)
- [How do I edit the default Island Size?](https://github.com/Iridium-Development/IridiumSkyblock/wiki/FAQ#how-do-i-edit-the-default-island-size)
- [How do I edit the items in the chest?](https://github.com/Iridium-Development/IridiumSkyblock/wiki/FAQ#how-do-i-edit-the-items-in-the-chest)
- [How do I import WorldEdit schematics?](https://github.com/Iridium-Development/IridiumSkyblock/wiki/FAQ#how-do-i-import-worldedit-schematics)
- [How do I edit the distance between islands?](https://github.com/Iridium-Development/IridiumSkyblock/wiki/FAQ#how-do-i-edit-the-distance-between-islands)
- [How do I reset all player data?](https://github.com/Iridium-Development/IridiumSkyblock/wiki/FAQ#how-do-i-reset-all-player-data)
- [How can I limit certain blocks such as hoppers on people's islands?](https://github.com/Iridium-Development/IridiumSkyblock/wiki/FAQ#how-can-i-limit-certain-blocks-such-as-hoppers-on-peoples-islands)
- [How can I remove the block limits upgrade?](https://github.com/Iridium-Development/IridiumSkyblock/wiki/FAQ#how-can-i-remove-the-block-limits-upgrade)

_If your question is not here, please ask in the [Discord](https://discord.gg/6HJ73mWE7P)._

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
  - **Note:** Level 1 of the upgrade is the "default" level. This also applies to all of the other upgrades.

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
- **Note:** Some tile blocks or new blocks might not appear on your island. There are still no known fixes for this as of the time of writing this (26-08-21). However, there are plans to switch from using `.iridiumschem` to `.schem`, but we can't give any ETAs

## How do I edit the distance between islands?
- Inside `config.yml`, you can change `distance: 151`, to something you want.
- **Note:** This must be higher than the default island size. Pre-existing islands will not be affected.

## How do I reset all player data?
- Manual Reset:
  - Stop the server.
  - Delete IridiumSkyblock's world folders.
  - Delete `iridiumskyblock.db`.
- Using a command:
  - Use the command `/is clearalldata`.
  - A confirmation gui will appear and if accepted, all player data will be reset.
  - This will only clear player data and will not reset the world unless manually deleted.
-  **Note:** This will reset all data and unless a backup has been made, it cannot be recovered, please proceed with caution.

## How can I limit certain blocks such as hoppers on people's islands?
- You can change it in `upgrades.yml`
  - Inside `upgrades.yml`, under `blockLimitUpgrade.upgrades`, you will be able to change certain block limits, wherein "1" is the default block limits.

## How can I remove the block limits upgrade?
1. Under `blockLimitUpgrade`, change `enabled: true` to `enabled: false`.
```yml
blockLimitUpgrade:
  enabled: false
```
2. Remove all the blocks `blockLimitUpgrade.upgrades.limits` and replace it with `{}`.
```yml
  upgrades:
    1:
      money: 1000
      crystals: 15
      limits: {}
```

_FAQ taken from the Discord server, uploaded by [@srnyx](https://github.com/srnyx) with love <3_