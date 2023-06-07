># Chest Data
## Example File
    { 
      "type": "unstable:chest_data",
      "location": "NORTH",
      "contents": [
        {
          "item": "minecraft:diamond"
        },
        {
          "tag": "minecraft:dirt"
        },
        {
          "item": "minecraft:potion",
          "nbt": "{Potion:\"minecraft:long_leaping\"}"
        },
        {
          "item": "minecraft:stone_axe",
          "nbt": "{Enchantments:[{id:\"minecraft:unbreaking\",lvl:3}]}"
        }
      ]
    }
## This file is broken down into multiple parts:
1. `type`: This denotes the data this file will hold. For chest data, this field should be `unstable:chest_data`.
2. `location`: This denotes what chest these items will pertain to. This field can be `NORTH`, `SOUTH`, `EAST`, or `WEST`.
3. `contents`: This is a JSON array denoting what items belong in this chest.*
    
    a. `item`: JSON array of JSON objects containing the registry names of the items desired.**

    b. [OPTIONAL] `nbt`: Only required if you want an item with nbt (like enchantments or durability)***

\* The maximum number of items allowed in this array is 27.

\** Can be swappped for `tag` if using an item tag.

\*** This can be retrieved by running `/data get entity @p SelectedItem` while holding the item.
    

># Entity Data
