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
          "nbtType": "ALL_NBT",
          "item": "minecraft:potion",
          "nbt": "{Potion:\"minecraft:long_leaping\"}"
        },
        {
          "nbtType": "PARTIAL_NBT",
          "item": "minecraft:stone_axe",
          "nbt": "{Enchantments:[{id:\"minecraft:unbreaking\",\"lvl:3\"}]}"
        }
      ]
    }
## This file is broken down into multiple parts:
1. `type`: This denotes the data this file will hold. For chest data, this field should be `unstable:chest_data`.
2. `location`: This denotes what chest these items will pertain to. This field can be `NORTH`, `SOUTH`, `EAST`, or `WEST`.
3. `contents`: This is a JSON array denoting what items belong in this chest.*
    
    a. `item`: JSON array of JSON objects containing the registry names of the items desired.**
   
    b. [OPTIONAL] `nbtType`:

        i. Use `ALL_NBT` if you want all nbt on an item to match.
        
        ii. Use `PARTIAL_NBT` if you want a specific part of the item nbt to match.

    c. [OPTIONAL] `nbt`: Only required if using `PARTIAL_NBT` as the nbt type.***

\* The maximum number of items allowed in this array is 27.

\** Can be swappped for `tag` if using an item tag.

\*** This can be retrieved by running `/data get entity @p SelectedItem` while holding the item.
    

># Entity Data
