# Built-in Requirements
This is a list of all the built-in requirements Research Tree provides for everyone.

## Item Requirement
A requirement for items to be inserted. \
Id: `researchtree:item` \
Structure: 
```json5
{
  "type": "researchtree:item",
  "item": "minecraft:cobblestone", // Item tags are also supported
  "count": 200, // OPTIONAL (defaults to 1)

  // OPTIONAL - Replaces "(Amount)x of (item)" with translation key or anything else you want (components)
  "display_name": {"text": "muahaha not a translation key!!"}
  // "components": {...} //LATER FEATURE - This feature is currently not yet implemented.
}
```

## Fluid Requirement
Requires an amount of a given fluid to be inserted. You will need a mod that adds fluid pipes (Create, Mekanism, etc.). \
Id: `researchtree:fluid` \
Structure:
```json5
{
  "type": "researchtree:fluid"
  // This is your standard fluid stack stuff. Also with data components as well
  "fluid": {
    "id": "minecraft:water",
    "amount": 1000
  }
}
```

## Time Requirement
Makes the player wait a certain number of time in ticks before having this requirement marked as passed. \
Id: `researchtree:time` \
Structure: 
```json5
{
  "id": "researchtree:time",
  "ticks": 500 // Make the player wait 500 ticks
}
```

## Dimension Requirement
Makes the player have to visit a dimension (or a list of dimensions) to mark it as passed. \
Id: `researchtree:dimension` \
Structure:
```json5
{
  "id": "researchtree:dimension",
  // A list of dimensions (modded ones also supported) that the player has to visit.
  "dimensions": ["minecraft:the_nether", "minecraft:the_end"]
}
```

## Timed Dimension Requirement
Same thing as [Dimension Requirement](https://github.com/wolfieboy09/ResearchTree/wiki/General-Knowledge#dimension-requirement), but with one extra argument, making the player have to be in a dimension for a certain amount of time \
Id: `researchtree:timed_dimension` \
Structure: 
```json5
{
  "id": "researchtree:timed_dimension",
  "dimensions": ["spacemod:moon", "spacemod:mars"],

  // Now with duration! This makes the player have to be in each dimension for the duration.
  "duration": 840 // This is in the number of ticks the player has to wait for
}
```

## Advancement Requirement
Requires the player to have unlocked/completed advancements. \
Id: `researchtree:advancement` \
Structure: 
```json5
{
  "id": "researchtree:advancement",
  // A list of advancements the player needs to complete/have completed.
  "advancements": ["somemod:awesome_advancement", "anothermod:secret"]
}
```

# Built-in Rewards
This is a list of all the built-in rewards Research Tree provides for everyone.

## Item Reward
This gives the player an item \
Id: `researchtree:item` \
Structure:
```json5
{
  "type": "researchtree:item",
  // Everything inside of this is what a normal item stuff would have. Data components, amount of said item, etc.
  "item": {
    "id": "minecraft:stone",
    // 500 stone for no reason at all
    "count": 500
  }
}
```

## Command Reward
> [!IMPORTANT]
> This will execute a command with permission level `2`, and it will be like the player ran it, ignoring player's permission level. \
> To target the player, you can do `@s` or `@p` for the player who has been rewarded. \
> Commands are not required to have a `/` at the start (eg. `/kill @p` will do the same as `kill @p`)

Id: `researchtree:command` \
Structure:
```json5
{
  "id": "researchtree:command",

  // Think of this like a command block. Any command can get inserted here.
  "command": "kill @s",

  // OPTIONAL (defaults to whatever the command is) - Modifies the displayed text
  "display_name": {
    "text": "Free Diamonds!!!" 
  }
}
```

## Experience Reward
Grants the player a given amount of experience or levels \
Id: `researchtree:experience` \
Structure:
```json5
{
  "id": "researchtree:experience",

  // For this, let's grant 500 experience (not levels)
  "amount": 500,

  // OPTIONAL (defaults to false) - If this is true, it would take the amount from experience directly to levels. (500 experience -> 500 levels)
  "is_levels": false
}
```

## Status Effect Reward
Gives the player a status effect \
Id: `researchtree:effect` \
Structure: 
```json5
{
  "id": "researchtree:effect",
  "effect": {
    "id": "minecraft:weakness", // the status effect 

    // The following stuff is all optional just like the command "effect give <an entity> ..."
    "amplifier": 3,
    "duration": 60
  }
}
```

## Attribute Modifier Reward
> [!WARNING]
> Any attributes changed to the player (e.g., max health) are permanent changes. \
> The modifier id must also be unique. This will be changed to support more attributes, changing the `amount` field.
Modifies a player's attributes

> [!NOTE]
> For the attribute `operation` field, the current values Vanilla Minecraft has: \
> `ADD_VALUE`, `ADD_MULTIPLIED_BASE`, and `ADD_MULTIPLIED_TOTAL`

Id: `researchtree:attribute_modifier` \
Structure: 
```json5
{
  "id": "researchtree:attribute_modifier",
  
  // The attribute to target
  "attribute": "minecraft:max_health",

  // This must be defined for modification. 
  // This will later be changed to automatically take the research node id and have this be optional to not break legacy nodes
  "modifier_id": "namespace:modifier_thingy",

  // The amount to change it by. Supports floating-point numbers.
  "amount": -5,
  
  // OPTIONAL (defaults to "ADD_VALUE") - The attribute operation to do.
  "operation": "ADD_MULTIPLIED_BASE"
}
```

## Recipe Unlock Reward
Unlocks recipes for a player. \
Id: `researchtree:recipe_unlock` \
Structure:
```json5
{
  "id": "researchtree:recipe_unlock",

  // A list of recipes to give to the player
  "recipes": ["somemod:epic_recipe", "dirtymod:dirt_creation"]
}
```

## Loot Table Reward
Grants the player a loot table. Luck will be applied with the player's luck level. \
Id: `researchtree:loot_table` \
Structure: 
```json5
{
  "id": "researchtree:loot_table",
  
  // The loot table to grant to the player
  "loot_table": "epicmod:poor_mans_loot"
}
```