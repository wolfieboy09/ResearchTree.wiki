# Depending on ResearchTree
Want to add support for RT or make an addon? Just the right place for you!
Inside `build.gradle`, add the following:
> [!NOTE]
> This may look different depending on whether you are using `build.gradle` or `build.gradle.kts` (Kotlin).

```groovy
repositories {
    // Add this to your repositories block
    maven {
        name = "Wolfieboy09's Maven"
        url = "https://maven.cloudsmith.io/wofieboy09/research-tree/"
    }
}

dependences {
  // For RT addons, you would do this
  api("dev.wolfieboy09.researchtree:ResearchTree:${minecraft_version}-${researchtree_version}")

  // For adding compatibility for RT, you would do something this
  // Compile against the mod
  compileOnly("dev.wolfieboy09.researchtree:ResearchTree:${minecraft_version}-${researchtree_version}")

  // Have it not be a required dependency and run locally at runtime
  localRuntime("dev.wolfieboy09.researchtree:ResearchTree:${minecraft_version}-${researchtree_version}")

}

```

Now that it is set up, inside `gradle.properties`, add the following:
```properties
researchtree_version=0.0.1 // Change this to your desired Research Tree version.
```

# Creating Custom Requirements
## Step One - Creating the class
> [!NOTE]
> For real-world examples of what requirements look like, see [here](https://github.com/wolfieboy09/ResearchTree/tree/master/src/main/java/dev/wolfieboy09/researchtree/requirements)

Step one for creating a requirement is making the class for it. For this example, a `record` will be used. For more advanced requirements, a `class` would be used.

When implementing `ResearchRequirement`, the type is required.
For this example, we will require the player to be at a minimum Y-level.

```java
public record CertainYLevelRequirement(
  int yLevel
) implements ResearchRequirement<Integer> {

    // A codec is super important for the registration of this requirement.
    // The codec will define how the structure of the JSON.
    // Refer to https://github.com/wolfieboy09/ResearchTree/wiki/General-Knowledge for how structures look built-in. 
    // It will change depending on how you made this codec.

    // For this example, we will use 
    public static final MapCodec<EnergyRequirement> CODEC = RecordCodecBuilder.mapCodec(instance ->
            instance.group(
                    Codec.INT.fieldOf("level").forGetter(CertainYLevelRequirement::yLevel)
            ).apply(instance, CertainYLevelRequirement::new)
    );

    // Normally, this would be to validate if something could be accepted into the requirement. Due to this just being an int, nothing needs to be done.
    // Example: Refer to ItemRequirement.java lines 70 to 75.
    @Override
    public boolean accepts(Integer energy) {
        return false;
    }


    // Due to this requirement, not consuming anything, just return 0
    @Override
    public Integer consume(Player player, Integer resource) {
        return 0;
    }

    // This is where we would check if the player meets this requirement. 
    @Override
    public boolean isMet(Player player) {
        // Check if the player is equal to or above the stated Y-level.
        return player.position().y >= this.yLevel;
    }

    // Here is where we would get the component for this requirement.
    // The translation JSON would have "requirement.my_mod.y_level": "Be equal or above y {}"
    @Override
    public @NotNull Component getDisplayText() {
        return Component.translatable("requirement.my_mod.y_level", this.yLevel);
    }

    // Here is where we point to the requirement type
    @Override
    public @NotNull ResearchRequirementType<?> getType() {
        return MyModRequirements.Y_LEVEL.get();
    }


    // OPTIONAL FUNCTIONS
    // This would simulate the consumption of a resource. 
    // The default behavior is to just return the resource.
    @Override
    public Integer simulateConsume(Player player, Integer resource) {
        return number;
    }

    // This is where we get the progress for the requirement.
    // For this example, it's really just 1 or 0, so check the player's y-level and return on that.
    // By default, this will do "return isMet(player) ? 1 : 0", but for examples, this is displayed.
    @Override
    public float getProgress(Player player) {
        return player.position().y >= this.yLevel ? 1 : 0;
    }
}
```

## Step Two - Registration
Yipee! Now you get to *register* this requirement to fully exist.
This would be the same as (mostly) any other registry.
```java
public class MyRequirementTypes {
  // Create the registry to register to
  public static final DeferredRegister<ResearchRequirementType<?>> REQUIREMENT_TYPES =
            DeferredRegister.create(RTRequirementTypes.REQUIREMENT_TYPE_REGISTRY_KEY, "mod_id");

  // Create the requirement type
  public static final DeferredHolder<ResearchRequirementType<?>, ResearchRequirementType<CertainYLevelRequirement>> Y_LEVEL =
            REQUIREMENT_TYPES.register("y_level", () -> new ResearchRequirementType<>(CertainYLevelRequirement.CODEC));
}
```

Don't forget to register the `REQUIREMENT_TYPES` with your mod event bus (`IEventBus`), and you're done!
Now you can use this requirement just like this:
```json
{
  "id": "mod_id:y_level",
  "level": 100
}
```
That will require the player to be at y-level 100 or higher.


# Creating Custom Rewards
## Step One - Creating the class
> [!NOTE]
> For real-world examples of what requirements look like, see [here](https://github.com/wolfieboy09/ResearchTree/tree/master/src/main/java/dev/wolfieboy09/researchtree/rewards)

Step one for creating a reward is making the `record` class that implements `ResearchReward`. For this example, the reward will be dislaying a title on the player's screen.

```java
public record TitleReward( 
  Component message
) implements ResearchReward {
   // The codec defines how the JSON structure looks for this reward.
    public static final MapCodec<TitleReward> CODEC = RecordCodecBuilder.mapCodec(instance ->
            instance.group(
                    ComponentSerialization.CODEC.fieldOf("message").forGetter(TitleReward::message)
            ).apply(instance, TitleReward::new)
    );

    // This is where we grant the reward to the player.
    @Override
    public void grant(Player player, Level level) {
        if (player instanceof ServerPlayer serverPlayer) {
            serverPlayer.connection.send(new ClientboundSetTitlesTextPacket(message));
        }
    }

    // This is the text that will be displayed in the research details panel.
    @Override
    public Component getDisplayText() {
        return Component.translatable("reward.my_mod.title", this.message);
    }

    // Here is where we point to the reward type.
    @Override
    public ResearchRewardType<?> getType() {
        return MyRewardTypes.TITLE.get();
    }
}
```

## Step Two - Registration
Now, for the reward to exist, it needs to be registered.
```java
public class MyRewardTypes {
    public static final DeferredRegister<ResearchRewardType<?>> REWARD_TYPES =
            DeferredRegister.create(RTRewardTypes.REWARD_TYPE_REGISTRY_KEY, "mod_id");

    public static final DeferredHolder<ResearchRewardType<?>, ResearchRewardType<TitleReward>> TITLE =
            REWARD_TYPES.register("title", () -> new ResearchRewardType<>(TitleReward.CODEC));
}
```
Don't forget to register with the mod event bus (as per any registry), and it can be used!

Now you can use the reward created like this:
```json
{
  "id": "mod_id:title",
  "message": "Research Complete!"
}
```

# Datagen
Lazyness empire, but also really useful and not time-consuming.

> [!NOTE]
> Generations for nodes and categories are automatically registered for writing. \
> Unlike recipe datagen, where you need `.save()` on everything, `generate` is called first, then registered for your convenience. \
> (This is also a massive nit-pick for me when it comes to doing things easier.)

## Creating Research Nodes
```java
// You need to extend the provider
public class MyResearchNodeDataGen extends ResearchNodeProvider {
  public MyResearchNodeDataGen(PackOutput output) {
    // You will need to provide the mod id here and the pack output
    super("mod_id", output);
  }

   // This will be used to generate all the nodes
   @Override
   protected void generate() {
      // This will create mod_id:epic_node
      node("epic_node")
          // By default, this will be air.
          // This will use the dirt block for the icon
          .icon(Items.DIRT) 
          
          // Setting the pos for the node is super important.
          // By default, this will be "0, 0". You should 200% set the pos.
          .pos(1, 2) 
 
           // By default, this will be a lang key of researchnode.mod_id.epic_node
          .title(Component.literal("epic node"))
     
           // By default, there will be no description.
           .description(Component.literal("some super cool description"))

           // By default, no previous research nodes (prerequisites) would be required.
           // You can also do a list of resource locations for ease.
           .prerequisite(ResourceLocation.fromNamespaceAndPath("some_mod", "needed_node"))

           // By default, no requirements would be needed.
           // For this example, make 500 dirt blocks to be required
           .requires(new ItemRequirement(Items.DIRT, 500))

           // By default, no rewards would be granted.
           // For this example, we grant one diamond.
           .reward(new ItemReward(Items.DIAMOND, 1)

           // By default, the main uncategorized category will be used.
           // For this example, we will assign this node to another category.
           .category(ResourceLocation.fromNamespaceAndPath("mod_id", "epic_research"))

           // By default, the node will be shown.
           // When the node is marked hidden, it will not be shown until all parent nodes are completed.
           .hidden()

           // By default, research will take 100 ticks per percent.
           // For this example, each percent of progress takes 200 ticks.
           // You can also use .tpp(<ticks>) for shorthand.
           .ticksPerPercent(200);
   }
}
```

## Creating Categories
> [!IMPORTANT]
> How **sort order** works is from **lowest value** to the **highest value**. \
> Zero will appear at the top of the list, while higher numbers appear lower on the list. \
> If two categories have the same sort order, it will be sorted alphabetically.
 
```java
//Category generation is all under "ResearchCategoryProvider"
public class MyCategoryProviderThingy extends ResearchCategoryProvider {
  public MyCategoryProviderThingy(PackOutput output) {
     // Mod id and PackOutput are required
     super("mod_id", output);
  }

  protected void generate() {
    // Automatically gets constructed as mod_id:epic_category
    category("epic_category")
        // By default, the name would get constructed as "category.mod_id.epic_category" (the mod id + category id)
        .name(Component.literal("Epic place!!"))

        // By default, no description would be shown
        // You may also do ".description()" and it will default to using "category.mod_id.category_id.description"
        .description(Component.literal("my cool category"))

        // The icon for this category.
        // By default, the icon would be nothing (air).
        // You can also use anything that implements ItemLike
        .icon(Items.DIAMOND)
        
        // Defines what research node(s) need to be completed in order to unlock this category.
        // By default, this category will be unlocked at all times.
        // For a list of nodes to be unlocked, a List can be provided.
        .unlockRequirement(ResourceLocation.fromNamespaceAndPath("mod_id", "some_node"))

       // Default sort order is 0.
       // For info on sort order, please see the above block explaining how sort order works 
       .sortOrder(2);
  }
}
```