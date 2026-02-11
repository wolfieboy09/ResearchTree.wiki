> [!WARNING]
> Datapack support only supports creating research nodes and categories. You can not delete nodes, categories, requirements, or rewards. This will soon change with further development.

> [!IMPORTANT]
> This will all be inside the `data` directory. \
> All **categories** go inside `researchtree/categories`. \
> All **research nodes** go inside `researchtree/research`.

# Creating Research Nodes
> [!IMPORTANT]
> The file name must be unique. Research node id's get generated from the namespace to the file name. \
Example: If you name the file `my_node.json` and a datapack namespace of `some_datapack`, the node will get constructed with the id of `some_datapack:my_node`. This can be overridden if necessary. 

## File Structure

```json5
{
  // This defines the ID of the research node. This part is not necessary (read the important statement above)
  "id": "namespace:path"
  
  // OPTIONAL (defaults to air) - This defines the item (or block) icon to render. This may change in a future update to allow any 16x16 or 32x32 texture that is not an item.
  "icon": {
    "id": "minecraft:dirt" // Example: render dirt
  }

  "title"
}
```