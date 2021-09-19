### Why do I keep on getting errors in the console telling me IridiumSkyblock is disabled?
- **You don't have [Vault](https://www.spigotmc.org/resources/vault.34315/) installed**

[Vault](https://www.spigotmc.org/resources/vault.34315/) is one of the plugins' dependencies and it's required in ordfor the plugin to start.

- **You are using CraftBukkit**

This plugin requires Spigot or one of Spigot's forks to run, we recommend using [Paper](https://papermc.io/) or [Purpur](https://purpur.pl3x.net/).

- **YAML Syntax Error**

If one of your configs is invalid, the plugin will disable itself. We recommend using a [YAML Checker](https://yamlchecker.com/) to check whether your config file is valid or not.



### How do I edit the Cobblestone Generator?
- **You can edit it in `upgrades.yml`**

Inside `upgrades.yml`, under `oresUpgrade`, you will be able to see the cobblestone generator's ore chance and the price for upgrades among other things.

Please note that level 1 of the upgrade is the "default" level. This also applies to all of the other upgrades.