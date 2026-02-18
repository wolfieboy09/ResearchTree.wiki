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
  implementation "dev.wolfieboy09.mods:researchtree:${researchtree_version}"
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

# Step Two - Registration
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

## Creating Research Nodes
to be done

## Creating Categories
to be done