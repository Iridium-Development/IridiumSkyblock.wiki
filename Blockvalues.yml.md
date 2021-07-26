## Blockvalues.yml
In this config file, you can define which blocks will give an island value, while also customizing the block values GUI. If you have any questions, please feel free to ask on our [discord server.](https://discord.gg/6mdyZbuSDk)

---
### blockValues and spawnerValues
Blocks under `blockValues` will give the island an island value when placed; while spawners under `spawnerValues` will give the island an island value when placed. This is pretty straightforward, but examples will still be given to make things easier to understand. Here's one:
```yaml
blockValues:
  IRON_BLOCK:
    value: 3.0
    name: "&b&lIron Block"
    slot: 10
spawnerValues:
  PIG:
    value: 100.0
    name: "&b&lIron Block"
    slot: 10
```
---

Let's start with `IRON_BLOCK` and `PIG`. You may use Material names from [this site](https://toolkit.savagelabs.net/tools/xmaterial) as long as it's a block. Similarly, you may also use Mob names from [this site](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html) as long as that entity exists in your server version. 

Under it are `value`, `name`, and `slot`. Here's a brief breakdown of what each of them does:
* `value` determines how much island value will be given to the island once the said block is placed.
* `name` determines the name of the item in the GUI.
* `slot` determines where the item will be placed in the GUI. Possible values are in [this image.](http://i.imgur.com/gK9plGo.png)
