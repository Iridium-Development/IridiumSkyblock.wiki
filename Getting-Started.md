This wiki page will go into detail regarding all the configurations this plugin has. Please note the `islandmanager.json` is not a config and you should not edit any part of it

This plugin is highly configurable, however this may make some of the configs a bit daunting, Although I try to make the config's as easy to understand as possible, the JSON syntax doesn't allow for use of comments, so This page will serve as a help guide explaining what each config value does.

The JSON syntax is a very sensitive one meaning that a removed command will corrupt the file. It is recommended that you put your edited config through a [JSON Tester](https://jsonchecker.com/) before saving the file. If you are editing a list, then you will need to put a comma `,` before the next item gets added.

If a json variable starts with `[` it means that it is a list and can be added to

When editing a list in json, you need to be careful of commas. if there is a comma after an entry in the list, it is telling json that there is another entry after that. this means that if you wanted to add another entry you need to add a comma after the last entry. An Example of this is shown below as taken from the missions.json
```json
    {
      "missions": [
        {
          "crystalReward": 15,
          "vaultReward": 10000,
          "amount": 1000,
          "type": "EXPERIENCE",
          "name": "Treasure Hunter",
          "conditions": []
        }
      ]
    }
```
Becomes
```json
    {
      "missions": [
        {
          "crystalReward": 15,
          "vaultReward": 10000,
          "amount": 1000,
          "type": "EXPERIENCE",
          "name": "Treasure Hunter",
          "conditions": []
        },
        {
          "crystalReward": 15,
          "vaultReward": 10000,
          "amount": 1000,
          "type": "EXPERIENCE",
          "name": "Treasure Hunter",
          "conditions": [
            "CONDITION HERE",
            "CONDITION HERE"
          ]
        }
      ]
    }
```