> [!WARNING]
> Datapack support only supports creating research nodes and categories. You can not delete nodes or categories, nor can you create custom requirements or rewards. Modification of categories and nodes is not yet supported via datapacks. This will soon change with further development. All the things said are possible with KubeJS

> [!IMPORTANT]
> This will all be inside the `data` directory. \
> All **categories** go inside `researchtree/categories`. \
> All **research nodes** go inside `researchtree/research`. \
> `data/<namespace>/researchtree/<rest of stuff here>`

# Creating Research Nodes
> [!IMPORTANT]
> The file name must be unique. Research node id's get generated from the namespace to the file name. \
Example: If you name the file `my_node.json` and the datapack namespace `some_datapack`, the node will be constructed with the id `some_datapack:my_node`. This can be overridden if necessary. 

## File Structure
This structure will have all optional values listed as well, for clarity on what basic things look like.

**For a list of all built-in requirements and rewards, please see the following page [General Knowledge](https://github.com/wolfieboy09/ResearchTree/wiki/General-Knowledge)**

```json5
{
  // This defines the ID of the research node. This part is not necessary (read the important statement above) to add to your JSON.
  "id": "namespace:path",

  // REQUIRED - The grid position of where this node should be placed in
  "pos": {
    "x": 0,
    "y": 0
  }
  
  // OPTIONAL (defaults to air) - This defines the item (or block) icon to render. This may change in a future update to allow any 16x16 or 32x32 texture that is not an item.
  "icon": {
    "id": "minecraft:dirt" // Example: render dirt
  },

  // OPTIONAL (defaults to "node.namespace.node_id.title" - The title of the node. Uses Component Serialization.
  "title": {
    "translate": "my.better.translation.key"
  },

  // OPTIONAL (defaults to null/blank) - The description of the node. Uses Component Serialization
  "description": {
    "text": "My non-translating description"
  },

  // OPTIONAL (defaults to no parent nodes being needed before this is unlocked) - A list of all previous nodes that must be completed before this node can be unlocked
  "prerequisites": [
    // Examples:
    "researchrockets:fuel", // Require the fuel research to be unlocked
    "something_else:dirty_research" // Also require this research to be completed; so this node can be done
  ],

  // OPTIONAL (defaults to no requirements) - A list of ResearchRequirements that need to all be fulfilled. Custom requirements are also supported in their JSON format. For this example, let's use these three requirements:
  "requirements": [
    // The research table needs 16 diamonds inputted into it
    {
      "type": "researchtree:item",
      "item": "minecraft:diamond",
      "count": 16
    },
    
    // Requires 50kFE to be inserted
    {
      "type": "researchtree:energy",
      "amount": 50000
    }

    // Require 5000 mB (5 buckets) of water to be inserted
    {
      "type": "researchtree:fluid",
      "fluid": {
        "id": "minecraft:water",
        "amount": 5000
      }
    }
  ],
 
  // OPTIONAL (defaults to no rewards granted) - A list of rewards that are granted to the player. 
  "rewards": [

   // Items can be granted with their components. For this example, an enchanted book with efficiency 5 is given.
    {
      "type": "researchtree:item",
      "item": {
        "id": "minecraft:enchanted_book",
        "count": 1, // OPTIONAL - defaults to 1
        "components": {
          "minecraft:stored_enchantments": {
            "levels": {
              "minecraft:efficiency": 5
            }
          }
        }
      }
    },

    // 500 experience points are granted
    {
      "type": "researchtree:experience",
      "amount": 500,
      "is_levels": false // OPTIONAL - defaults to false
    },

    // Grants the player back 5 diamonds
    {
      "type": "researchtree:command",
      "command": "give @s minecraft:diamond 5",
      "display_name": {
        "text": "Bonus Diamonds",
        "color": "aqua"
      }
    }
  ],

  // OPTIONAL (defaults to being "uncategorized," which is the main screen) - The category to put this node inside of
  "category": "epic_datapack:awesome_category",
  
  // OPTIONAL (defaults to false) - If this node should remain hidden UNTIL all parent nodes are completed
  "hidden": true,

  // OPTIONAL (defaults to 100 tpp) - How many ticks it will take for each 1% of progress. "TPP" is short for "Ticks Per Percent."
  "progress_data": {
    "tpp": 30
  }
}
```

# Creating Categories
to be done