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
  "display_name" // OPTIONAL - Replaces "(Amount)x of (item)" with translation key or anything else you want (components)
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
Makes the player have to visit a dimension (or a list of dimensions) to mark as passed. \
Id: `researchtree:dimension` \
Structure:
```json5
{
  "id": "researchtree:dimension",
  // A list of dimensions (modded ones also supported) that the player has to visit.
  "dimensions": ["minecraft:the_nether", "minecraft:the_end"]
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

**to be done**