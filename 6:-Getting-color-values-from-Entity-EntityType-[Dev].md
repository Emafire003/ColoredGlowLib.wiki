## **Where** to get the color values of Entities/EntityTypes
Sometimes, you may need to check if something is glowing a certain color. To do this you need to use the "get methods" provided by this lib. But there's two types of them: the ones from the main class, `ColoredGlowLib` which refer to the values stored on **server side** and the ones from the `ColoredGlowLibClient` class, which are the ones stored on **client side and actually rendered**. Now, depending on the environment you may want to use one or the other. Generally, there is not much difference since every 0.5 seconds they get updated to be the same, but still. If your mod is running on server side you have to use the one from the **ColoredGlowLib** class, on the other end if it's client side you will use only the ones from **ColoredGlowLibClient**.

## How to get these values
(Clarification: I will use the ColoredGlowLibClient class as example since it's probably the one that's going to be used the most but it's valid for the other too)

They are exactly the same as the set methods, but with a get in its place.

To get the color assigned to an Entity call:
```java
ColoredGlowLibClient.getEntityColor(Entity entity);
```
EntityType:
```java
ColoredGlowLibClient.getEntityTypeColor(EntityType type);
```
General Color:
```java
ColoredGlowLibClient.getColor();
```
All of these return a `Color` object, and you can see yourself what to do with it.

To check if an Entity is glowing rainbow use:
```java
ColoredGlowLibClient.getEntityRainbowColor(Entity entity);
```
EntityType:
```java
ColoredGlowLibClient.getEntityTypeRainbowColor(EntityType type);
```
General Color:
```java
ColoredGlowLibClient.getRainbowChangingColor();
```
These instead return a boolean value, true if they are glowing rainbow, false if they aren't.

You can also check for other stuff such as:
| Method | What it does |
|----|---------------|
| #getPerEntityTypeColor(boolean b) | If false, disables checking for a Color specific to an EntityType | 
| #getPerEntityColor(boolean b) | If false, disables checking for a Color specific to an Entity |
| #getOverrideTeamColors(boolean b) |Set this to true to override the default minecraft team colors even if the entity is in a team(deafult false) |