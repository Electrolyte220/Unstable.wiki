># Transmutation
## Example File
    {
      "type": "unstable:transmutation",
      "input": {
        "item": "minecraft:cobblestone"
      },
      "output": "minecraft:diamond_block"
    }
## File Breakdown:
1. `type`: This denotes the data this file will hold. For transmutations, this field should be `unstable:transmutation`.
2. `input`: JSON Array containing the registry of the block to be transmuted.

    a. `item`: Registry name of the block to be transformed.* **

3. `output`: Registry name that the transformed block will turn into.*

    
># Property Regression
## Example File 
    {
      "type": "unstable:property_regression",
      "block": "minecraft:beetroots",
      "property": "age"
    }
***
## File Breakdown:
1. `type`: This denotes the data this file will hold. For property regression, this field should be `unstable:property_regression`.
2. `block`: Registry name of the block to perform property regression on.
3. `property`: Name of the property to alter. ***

***
## Disabling Recipes
To disable certain recipes, make sure the name of the file matches the recipe you want to disable, and put this as the contents of the file:
`{"type": "forge:false"}`
***

\* The naming of this property is intentional, even though it only accepts blocks.

\** Can be swappped for `tag` if using a block tag.

\*** This MUST be an IntegerProperty. For more info visit the [minecraft wiki](https://minecraft.fandom.com/wiki/Java_Edition_data_values#Block_states).