# Setting a custom color for an EntityType
If you want a certain type of entities, such as Foxes or Cows, to have a custom color all you have to is simply call

```java
coloredGlowLibInstance.setColorToEntityType(EntityType type, Color color);
```

The `type` argument is **EntityType** such as **`EntityType.FOX`** or **`EntityType.COW`**, and the color is the usual `Color` object provided by this lib.

(UPDATE: Remember that you now have to get an instance of the ColoredGlowLib class, by doing 
`
ColoredGlowLib coloredGlowLibInstance = ColoredGlowLibMod.getLib();
`
)

## Setting an EntityType 's color to rainbow
If you instead want a piglin to dance in rainbow, simply call:

```java
coloredGlowLibInstance.setRainbowColorToEntityType(EntityType type, boolean enabled);
```
The `type` argument is the same as before (in this case, **`EntityType.PIGLIN`**) and the `enabled` bit needs to be set to true. (If you want to disable it instead set it to false. Strange huh? Doctor strange.)

###### Do i need to check if the mod is ready? Nop.
In this case _(not only the rainbow bit)_ you don't need to check if the mod is ready to accept values or not, since they get stored in the HasMaps & Lists at the start, and if they contain anything, the stuff loaded from the file is simply going to be added to the map. (and now that i think about it i can probably optimize it a bit). 

Although if you want to send & save the data right away, you have to check if the mod is ready (`ColoredGlowLib.isReady()`) (or if the server has finished loading, it's the same thing). Since you know, it's kinda of hard for the server to send a packet to the clients if the server itself is not fully up yet.

# Setting a custom color for an Entity
It's exactly the same as with an EntityType, but you remove the "Type". 
To get an entity to glow a specific color, you just have to call 

```java
coloredGlowLibInstance.setColorToEntity(Entity entity, Color color);
```

The `entity` argument is an Entity that you will need to provide. For example, you spawned a chicken and you have the variable 
```java
ChickenEntity chick;
```
Ok, that's the thing to put inside the method. Any entity will do, even if it can't technicly glow. The `color` is the usual `Color` object provided by this lib.

## Setting an Entity 's color to rainbow
If you instead want a single piglin to dance in rainbow, simply call:

```java
coloredGlowLibInstance.setRainbowColorToEntity(Entity entity, boolean enabled);
```
The `entity` argument is the same as before (in this case, a piglin) and the `enabled` bit needs to be set to true. (If you want to disable it instead set it to false. Strange huh? Doctor strange.)

###### Do i need to check if the mod is ready? Nop.
As seen before, no need to check if the mod is ready unless you have to update the data right away.

## Removing a color from an Entity/EntityType
This is as simple as it can get, just use:
```java
coloredGlowLibInstance.removeColor(Entity entity);
or
coloredGlowLibInstance.removeColor(EntityType type);
```
Just supply the method with the entity/entitytype you want to be back to default color (aka, white) and that's it. This will remove both the "normal" color and the rainbow one. If you want to remove only the "normal" color:
```java
coloredGlowLibInstance.removeColorFromEntity(Entity entity);
or
coloredGlowLibInstance.removeColorFromEntityType(EntityType type);
```
To remove the rainbow color, just set it to false as seen before.
