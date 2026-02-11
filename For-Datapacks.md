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

### `id`
This is the id of the node that's used for many things. 